# Sample Cloud Run + Skaffold

A minimal sample project demonstrating how to deploy a Node.js application to Google Cloud Run using Skaffold.

## Project Structure

```
sample-cloudrun/
├── index.ts                 # Simple Hono server
├── package.json
├── tsconfig.json
├── Dockerfile               # Multi-stage build
├── skaffold.yaml            # Skaffold configuration
└── deploy/
    └── environments/
        ├── local/
        │   └── service.yaml # Knative Service for local
        └── staging/
            └── service.yaml # Knative Service for staging
```

## Prerequisites

- Docker
- Skaffold (`brew install skaffold`)
- Google Cloud SDK (for Cloud Run deployment)
- Node.js 22+

## Local Development

```bash
# Install dependencies
npm install

# Run locally (without Docker)
npm run dev

# Build and run with Docker
docker build -t sample-cloudrun .
docker run -p 8080:8080 sample-cloudrun

# Build with Skaffold (local Docker)
skaffold build --file-output build-artifacts.json
```

## Deploy to Cloud Run

### 1. Setup GCP

```bash
# Authenticate
gcloud auth login

# Set project
gcloud config set project YOUR_PROJECT_ID

# Enable required APIs
gcloud services enable cloudbuild.googleapis.com
gcloud services enable run.googleapis.com
gcloud services enable artifactregistry.googleapis.com

# Create Artifact Registry repository (if not exists)
gcloud artifacts repositories create YOUR_REPO \
  --repository-format=docker \
  --location=asia-northeast1
```

### 2. Update Configuration

Replace `YOUR_PROJECT_ID` and `YOUR_REPO` in:
- `skaffold.yaml`
- `deploy/environments/staging/service.yaml`

### 3. Build & Deploy

```bash
# Build with Google Cloud Build and push to Artifact Registry
skaffold build -p staging --file-output build-artifacts.json

# Deploy to Cloud Run
skaffold deploy -p staging --build-artifacts build-artifacts.json
```

## Key Concepts

### skaffold.yaml

- **profiles**: Environment-specific configurations (local, staging, production)
- **build.artifacts**: Docker images to build
- **build.tagPolicy**: How to tag images (gitCommit uses SHA)
- **deploy.cloudrun**: Deploy to Cloud Run instead of Kubernetes
- **manifests.rawYaml**: Knative Service YAML files

### service.yaml (Knative Service)

Cloud Run uses Knative Serving API:

```yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: sample-cloudrun
spec:
  template:
    spec:
      containers:
        - image: <replaced-by-skaffold>
```

### Build & Deploy Flow

```
skaffold build -p staging
├── Google Cloud Build executes Dockerfile
├── Image pushed to Artifact Registry
└── build-artifacts.json created

skaffold deploy -p staging --build-artifacts build-artifacts.json
├── Reads build-artifacts.json
├── Replaces image tag in service.yaml
└── Deploys to Cloud Run via API
```

## Endpoints

- `GET /` - Returns JSON with message and timestamp
- `GET /health` - Health check endpoint

## License

MIT
