# GCP CI/CD Pipeline (Cloud Build and Cloud Run)

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Build-4285F4?logo=googlecloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-Serverless-4285F4?logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)

A keyless, least-privilege CI/CD pipeline on Google Cloud. A small Flask app is built into a container with **Cloud Build**, stored in **Artifact Registry**, and deployed to a private **Cloud Run** service, all from Cloud Shell using dedicated service accounts and no stored credentials.

It deploys into the `dev-workload` project created by my [gcp-landing-zone-terraform](https://github.com/<your-username>/gcp-landing-zone-terraform) repository.

---

## What this deploys

| Resource | Purpose |
|---|---|
| Artifact Registry repository (`apps`) | Stores Docker images tagged by commit hash |
| Cloud Storage bucket (`<project>-build-src`) | Holds the source uploaded for each build |
| Service account `cicd-builder` | Identity the pipeline runs as (build, push, deploy) |
| Service account `cr-runtime` | Identity the running app uses |
| Cloud Run service (`hello-app`) | Private, serverless container deployment |

## Pipeline flow

```
Source files ──> Cloud Build ──> Artifact Registry ──> Cloud Run
 (Cloud Shell)   1. build image   2. push image        3. deploy new revision
                 running as cicd-builder               running as cr-runtime
```

## Design decisions

- **Cloud Build instead of an external runner.** The pipeline stays inside Google Cloud, so no credentials cross a trust boundary and no service account keys exist. This is consistent with the landing zone, where key creation is blocked by org policy.
- **Two dedicated service accounts.** `cicd-builder` can build, push, and deploy. `cr-runtime` is what the app runs as and has no roles yet. This avoids the broadly privileged default Compute Engine service account.
- **Scoped impersonation.** The builder holds `iam.serviceAccountUser` on the runtime account only, not on every account in the project.
- **Private by default.** The service is deployed with `--no-allow-unauthenticated`, so callers need an identity token.
- **Immutable image tags.** Each image is tagged with the Git commit hash, tying every deployment to a commit and making rollbacks straightforward.
- **Rollback by traffic shift.** Cloud Run keeps old revisions, so a rollback takes seconds and needs no rebuild.
- **Cloud Run over GKE.** A stateless HTTP service does not justify cluster operations, and Cloud Run scales to zero so idle cost is near zero.

## Repository structure

```
.
├── README.md
├── cloudbuild.yaml        # Pipeline definition
├── teardown.sh            # Optional cleanup script
├── .gitignore
├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
└── docs/images/           # Screenshots
```

## Application files

**`app/main.py`**

```python
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return f"Hello from Cloud Run! Revision: {os.environ.get('K_REVISION', 'local')}\n"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

**`app/requirements.txt`**

```
flask==3.0.3
gunicorn==22.0.0
```

**`app/Dockerfile`**

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY main.py .
CMD exec gunicorn --bind :$PORT --workers 1 --threads 4 main:app
```

## Pipeline definition

**`cloudbuild.yaml`**

```yaml
steps:
  - id: build
    name: gcr.io/cloud-builders/docker
    args: ['build', '-t', '${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/${_SERVICE}:${_TAG}', 'app']

  - id: push
    name: gcr.io/cloud-builders/docker
    args: ['push', '${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/${_SERVICE}:${_TAG}']

  - id: deploy
    name: gcr.io/google.com/cloudsdktool/cloud-sdk:slim
    entrypoint: gcloud
    args:
      - run
      - deploy
      - ${_SERVICE}
      - --image=${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/${_SERVICE}:${_TAG}
      - --region=${_REGION}
      - --service-account=cr-runtime@$PROJECT_ID.iam.gserviceaccount.com
      - --no-allow-unauthenticated
      - --quiet

substitutions:
  _REGION: us-east1
  _REPO: apps
  _SERVICE: hello-app
  _TAG: manual

options:
  logging: CLOUD_LOGGING_ONLY
```

| Section | What it does |
|---|---|
| `build` | Builds the container image from the `app/` folder |
| `push` | Pushes the image to Artifact Registry, tagged with `_TAG` |
| `deploy` | Deploys a new Cloud Run revision running as the `cr-runtime` account, with public access disabled |
| `substitutions` | Parameters for region, repo, service name, and image tag. Manual builds have no `$SHORT_SHA`, so the tag is passed in |
| `options.logging` | Sends logs to Cloud Logging only, which is required when a build runs as a custom service account |

## Prerequisites

- A Google Cloud project to deploy into (this one uses `dev-workload` from the landing zone)
- Cloud Shell access
- Permission to create service accounts and grant IAM roles in the project

## Step-by-step deployment

### Step 1: Set and verify variables

Variable names are case-sensitive and must be typed exactly as shown.

```bash
export REGION="us-east1"
export REPO="apps"
export SERVICE="hello-app"
export ME=$(gcloud config get-value account)
export DEV_PROJECT=$(gcloud projects list --filter="name:dev-workload" --format="value(projectId)")
gcloud config set project $DEV_PROJECT

export BUILDER_SA="cicd-builder@${DEV_PROJECT}.iam.gserviceaccount.com"
export RUNTIME_SA="cr-runtime@${DEV_PROJECT}.iam.gserviceaccount.com"
export SRC_BUCKET="${DEV_PROJECT}-build-src"

echo $DEV_PROJECT $REGION $REPO $SERVICE $ME $SRC_BUCKET
```

Every value should print. If the project ID is blank, run `gcloud projects list` and set it by hand.

### Step 2: Enable the APIs

```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com \
  artifactregistry.googleapis.com iam.googleapis.com storage.googleapis.com \
  --project=$DEV_PROJECT
```

### Step 3: Create the Artifact Registry repository and source bucket

```bash
gcloud artifacts repositories create $REPO \
  --repository-format=docker --location=$REGION \
  --description="Container images for the CI/CD demo"

gcloud storage buckets create gs://$SRC_BUCKET \
  --location=$REGION --uniform-bucket-level-access
```

### Step 4: Create the service accounts

```bash
gcloud iam service-accounts create cicd-builder --display-name="Cloud Build pipeline identity"
gcloud iam service-accounts create cr-runtime  --display-name="Cloud Run runtime identity"
```

### Step 5: Grant least-privilege roles

```bash
# Builder: write logs, push images, deploy Cloud Run services
for ROLE in roles/logging.logWriter \
            roles/artifactregistry.writer \
            roles/run.developer; do
  gcloud projects add-iam-policy-binding $DEV_PROJECT \
    --member="serviceAccount:${BUILDER_SA}" --role="$ROLE" --condition=None --quiet
done

# Builder: read uploaded source, on that one bucket only
gcloud storage buckets add-iam-policy-binding gs://$SRC_BUCKET \
  --member="serviceAccount:${BUILDER_SA}" --role="roles/storage.objectViewer"

# Builder may only act as the runtime identity
gcloud iam service-accounts add-iam-policy-binding $RUNTIME_SA \
  --member="serviceAccount:${BUILDER_SA}" --role="roles/iam.serviceAccountUser"

# Deploying user: submit builds that run as the builder account
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member="user:${ME}" --role="roles/cloudbuild.builds.editor" --condition=None --quiet
gcloud iam service-accounts add-iam-policy-binding $BUILDER_SA \
  --member="user:${ME}" --role="roles/iam.serviceAccountUser"
```

### Step 6: Create the project files

```bash
mkdir -p ~/gcp-cicd-pipeline/app ~/gcp-cicd-pipeline/docs/images
cd ~/gcp-cicd-pipeline
git init -b main
```

Create `app/main.py`, `app/requirements.txt`, `app/Dockerfile`, and `cloudbuild.yaml` with the contents shown in the sections above, then add a `.gitignore` and make the first commit:

```bash
cat > .gitignore << 'EOF'
*.json
*.pem
*.key
.env
__pycache__/
.DS_Store
EOF

git config user.name "Your Name"
git config user.email "you@example.com"
git add . && git commit -m "Add app, Dockerfile, and Cloud Build pipeline"
```

### Step 7: Run the pipeline

```bash
gcloud builds submit . \
  --config=cloudbuild.yaml \
  --region=$REGION \
  --service-account="projects/${DEV_PROJECT}/serviceAccounts/${BUILDER_SA}" \
  --gcs-source-staging-dir="gs://${SRC_BUCKET}/source" \
  --substitutions=_TAG=$(git rev-parse --short HEAD)
```

A successful run ends with `STATUS: SUCCESS`. In the console, open **Cloud Build > History**, set the region to `us-east1`, and open the build to see the three green steps.

![Cloud Build history showing build, push, and deploy steps](https://github.com/user-attachments/assets/16470a89-e0b6-4c9d-bb19-99dd2b63b3fa)

### Step 8: Verify the deployment

The service is private, so grant yourself invoker rights and call it with an identity token:

```bash
gcloud run services add-iam-policy-binding $SERVICE \
  --region=$REGION --member="user:${ME}" --role="roles/run.invoker"

URL=$(gcloud run services describe $SERVICE --region=$REGION --format="value(status.url)")
curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" $URL
```

Expected output: `Hello from Cloud Run! Revision: hello-app-00001-xxx`

![First deployment response](https://github.com/user-attachments/assets/8635bfb1-f012-4d9a-ab36-95b1df9f348f)


### Step 9: Prove the pipeline works end to end

Change the greeting, commit, and run the pipeline again:

```bash
sed -i 's/Hello from Cloud Run!/Hello again from Cloud Run!/' app/main.py
git add . && git commit -m "Update greeting"

gcloud builds submit . \
  --config=cloudbuild.yaml \
  --region=$REGION \
  --service-account="projects/${DEV_PROJECT}/serviceAccounts/${BUILDER_SA}" \
  --gcs-source-staging-dir="gs://${SRC_BUCKET}/source" \
  --substitutions=_TAG=$(git rev-parse --short HEAD)

curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" $URL
```

The message and the revision name both change (for example, `hello-app-00002-xxx`), showing a new image was built and deployed from the new commit.

![Second deployment response](https://github.com/user-attachments/assets/07572171-91a5-47ea-accb-7ff5e9377fc5)


### Step 10: Roll back

```bash
gcloud run revisions list --service=$SERVICE --region=$REGION

gcloud run services update-traffic $SERVICE --region=$REGION \
  --to-revisions=hello-app-00001-xxx=100
```

Replace `hello-app-00001-xxx` with the older revision name from the list. Run the `curl` again to confirm the original greeting is back. No rebuild was needed.

![Revision list and rollback result](https://github.com/user-attachments/assets/28931d22-704d-4f9e-8353-b241412380cc)


## Troubleshooting (issues I hit and how I solved them)

| Problem | Cause | Fix |
|---|---|---|
| `echo` printed `$Dev-Project` instead of a project ID | Variable name was typed wrong. Names are case-sensitive and cannot contain hyphens | Used `DEV_PROJECT` exactly, set from `gcloud projects list` |
| `value for field [bucket] ... is required but was not provided` on `builds submit` | `$SRC_BUCKET` was blank after the Cloud Shell session reset, so the staging path was `gs:///source` | Re-exported all variables, verified the bucket with `gcloud storage buckets list`, and re-ran the build |
| Cloud Build History page was empty | The page defaulted to the `global` region, but the build ran in `us-east1` | Switched the region filter to `us-east1` and confirmed the project picker showed the dev project |
| Prompt to enable an API on a different project | `gcloud` used the Cloud Shell default project | Added `--project=$DEV_PROJECT` to the command |
| `curl` returns 403 | Invoker role missing, or the identity token expired | Re-ran the `run.invoker` binding and requested a fresh token |

## Security notes

- No service account keys are created or stored anywhere.
- The pipeline runs as a dedicated service account with only the roles it needs.
- Source storage access is scoped to a single bucket.
- The Cloud Run service is not publicly accessible.
- `.gitignore` excludes key files, `.env` files, and JSON credentials.

## Cost

Cloud Run scales to zero and Cloud Build's free tier covers a few builds, so this demo costs pennies at most. The remaining cost is image storage in Artifact Registry.

## Teardown

Delete the resources when finished. The `dev-workload` project is managed by the landing zone Terraform, so leave it in place.

```bash
gcloud run services delete $SERVICE --region=$REGION --project=$DEV_PROJECT --quiet
gcloud artifacts repositories delete $REPO --location=$REGION --project=$DEV_PROJECT --quiet
gcloud storage rm -r gs://$SRC_BUCKET

for ROLE in roles/logging.logWriter roles/artifactregistry.writer roles/run.developer; do
  gcloud projects remove-iam-policy-binding $DEV_PROJECT \
    --member="serviceAccount:${BUILDER_SA}" --role="$ROLE" --quiet >/dev/null
done

gcloud iam service-accounts delete $BUILDER_SA --project=$DEV_PROJECT --quiet
gcloud iam service-accounts delete $RUNTIME_SA --project=$DEV_PROJECT --quiet
```

Roles are removed before the accounts are deleted so no orphaned bindings remain in the project's IAM policy.



## License

Released under the [MIT License](LICENSE).
