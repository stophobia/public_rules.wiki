## Requirements

- Tag & Push after a successful Docker image build
- Pushing with the same tag overwrites existing tags
- Automatically triggers a Cloud Build trigger triggered by GitHub push events
- Automates Cloud Run deployments

→ The Cloud Build trigger can be configured to listen for **branch push** or **Git tag push** events. Pushing with the same tag automatically overwrites existing tags and deploys the latest build image.

### A) cloudbuild.yaml (build + tag + over-write + Cloud Run deploy)

```yaml
# cloudbuild-trigger.yaml
steps:
  # 1) Build image
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'build',
        '-t',
        '${_LOCATION}-docker.pkg.dev/${PROJECT_ID}/${_REPOSITORY}/${_SERVICE}:${_TAG}',
        '.'
      ]

  # 2) Push to Artifact Registry (Overwritten when re-pushing the same tag)
  - name: 'gcr.io/cloud-builders/docker'
    args:
      [
        'push',
        '${_LOCATION}-docker.pkg.dev/${PROJECT_ID}/${_REPOSITORY}/${_SERVICE}:${_TAG}'
      ]

  # 3) Cloud Run deploy
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: gcloud
    args:
      [
        'run',
        'deploy',
        '${_SERVICE}',
        '--image',
        '${_LOCATION}-docker.pkg.dev/${PROJECT_ID}/${_REPOSITORY}/${_SERVICE}:${_TAG}',
        '--region=${_REGION}',
        '--platform=managed',
        '--allow-unauthenticated',
        '--port=8080',
        '--memory=1Gi'
      ]

images:
  - '${_LOCATION}-docker.pkg.dev/${PROJECT_ID}/${_REPOSITORY}/${_SERVICE}:${_TAG}'

substitutions:
  _LOCATION: "asia-northeast1"      # Artifact Registry region
  _REPOSITORY: "stage-suite"        # Repo name
  _SERVICE: "stage-suite-server"    # Cloud Run service name
  _REGION: "asia-northeast1"        # Cloud Run deploy region
  _TAG: ""                          # determined by trigger or Git event

```

The above configuration allows you to pass a TAG in a Git event, so:

- Overwrites with the same tag
- Cloud Run deploys the latest revision
→ If the TAG is unset, configure the trigger to include the branch name/Git Tag value.

### B) Creating a GitHub Trigger (gcloud CLI)

Push Event-Based Trigger

```bash
gcloud builds triggers create github \
  --name="cloud-run-auto-deploy" \
  --repo-owner="GITHUB_OWNER" \
  --repo-name="GITHUB_REPO" \
  --branch-pattern="^main$" \
  --build-config="cloudbuild-trigger.yaml" \
  --substitutions=_TAG=main
```

This trigger fires whenever the `main` branch is pushed, and the same tag (`_TAG=main`) is pushed and overwritten to the Artifact Registry.

### C) Git Tag Push Event-Based Trigger (Optional)

If you want to automatically deploy when a Git Tag is created:

```bash
gcloud builds triggers create github \
  --name="cloud-run-on-tag" \
  --repo-owner="GITHUB_OWNER" \
  --repo-name="GITHUB_REPO" \
  --tag-pattern="^v[0-9]+.*$" \
  --build-config="cloudbuild-trigger.yaml"
```

If you specify a Git Tag regular expression with --tag-pattern, the pushed tag will become the trigger event.

In this case, you can configure the `${_TAG}` substitution value in the cloudbuild file to automatically bind to the Git Tag value, or use `--substitutions` to set `{TAG_NAME}` in the trigger configuration.

### D) Summary & Operation Flow (Summary)

| Event | Operation |
| --- | --- |
| GitHub Push to main | Cloud Build trigger → Image build → Same tag push → Cloud Run deploy |
| GitHub Tag push (v1.2.0) | Cloud Build trigger → Image build → Tag=v1.2.0 push → Cloud Run deploy |

- Re-pushing with the same tag overwrites the image (Cloud Build overwrites the image when pushing)
- Cloud Run always deploys with the latest image using the deploy command.

