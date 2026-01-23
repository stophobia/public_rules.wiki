## 1) Prepare cloudbuild.yaml

Cloud Build automatically builds → pushes → deploys the image to Cloud Run as defined in this file.

### cloudbuild.yaml

```bash
steps:
  # 1) Build the container image
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'build',
        '-t',
        '$LOCATION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$SERVICE_NAME:$SHORT_SHA',
        '.'
      ]

  # 2) Push the image to Artifact Registry
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'push',
        '$LOCATION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$SERVICE_NAME:$SHORT_SHA'
      ]

  # 3) Deploy to Cloud Run
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: gcloud
    args:
      [
        'run',
        'deploy',
        '$SERVICE_NAME',
        '--image',
        '$LOCATION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$SERVICE_NAME:$SHORT_SHA',
        '--region',
        '$REGION',
        '--platform=managed',
        '--allow-unauthenticated'
      ]

# This tells Cloud Build which images to make visible in build results
images:
  - '$LOCATION-docker.pkg.dev/$PROJECT_ID/$REPOSITORY/$SERVICE_NAME:$SHORT_SHA'
```

### Important variables

- `$LOCATION` : Artifact Registry region (Ex: asia-northeast1)
- `$REPOSITORY` : name of Artifact Registry Repository
- `$SERVICE_NAME` : name of Cloud Run Service
- `$REGION` : Cloud Run region

## 2) Generate / Execute trigger via gcloud command

Cloud Build is executable on terminal.

### Setting Project

```bash
gcloud config set project YOUR_PROJECT_ID
```

### Grant IAM permissions (Cloud Run Deploy permissions to the Cloud Build service account)

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member=serviceAccount:$(gcloud projects describe YOUR_PROJECT_ID \
  --format="value(projectNumber)")@cloudbuild.gserviceaccount.com \
  --role=roles/run.admin
```

Alternatively, grant roles/run.admin and roles/iam.serviceAccountUser permissions to the Cloud Build default service account.

### Cloud Build

```bash
gcloud builds submit --config cloudbuild.yaml --region asia-northeast1
```