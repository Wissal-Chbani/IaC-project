# Voting App – Kubernetes

This branch deploys the Voting App on Google Kubernetes Engine (GKE) using the Kubernetes manifests in `k8s/`.

## Architecture

![Kubernetes architecture](login-nuage-voting-k8s.drawio.svg)

- **Vote** (3 replicas): Python/Flask frontend that sends votes to Redis.
- **Redis**: temporarily stores vote submissions.
- **Worker**: processes votes and writes them to PostgreSQL.
- **PostgreSQL**: stores votes on a persistent 10 Gi volume (`standard-rwo`, `ReadWriteOnce`, mounted with `subPath: data`).
- **Result**: Node.js frontend displaying the results.
- **Seed**: a Job that sends 3,000 HTTP requests using ApacheBench, with a concurrency of 50.

Vote and Result are exposed through LoadBalancer Services. Redis and PostgreSQL use internal ClusterIP Services. HTTP liveness probes monitor Vote and Result. Redis and PostgreSQL run healthcheck scripts retrieved by init containers and shared through `emptyDir` volumes. Redis also has a readiness probe.

## 1. Prerequisites

- Google Cloud project with GKE and Artifact Registry available.
- Docker, Google Cloud CLI, `kubectl` and the GKE authentication plugin installed.
- Access to the Artifact Registry repository and a GKE cluster with the `standard-rwo` StorageClass.
- Cluster access to the container registries and the healthcheck GitLab repository.

## 2. Docker images

The manifests reference the project's custom images in:

`europe-west3-docker.pkg.dev/iac-project-512312/voting-image`

If the images are already available, skip this step. Otherwise, create the Docker repository `voting-image` in Artifact Registry (region `europe-west3`), then authenticate:

```bash
gcloud auth login
gcloud config set project iac-project-512312
gcloud auth configure-docker europe-west3-docker.pkg.dev
```

From the repository root, build and push the images:

```bash
docker build -t europe-west3-docker.pkg.dev/iac-project-512312/voting-image/vote:1.0 ./vote
docker build -t europe-west3-docker.pkg.dev/iac-project-512312/voting-image/result:1.0 ./result
docker build -t europe-west3-docker.pkg.dev/iac-project-512312/voting-image/worker:1.0 ./worker
docker build -t europe-west3-docker.pkg.dev/iac-project-512312/voting-image/seed:1.1 ./seed-data

docker push europe-west3-docker.pkg.dev/iac-project-512312/voting-image/vote:1.0
docker push europe-west3-docker.pkg.dev/iac-project-512312/voting-image/result:1.0
docker push europe-west3-docker.pkg.dev/iac-project-512312/voting-image/worker:1.0
docker push europe-west3-docker.pkg.dev/iac-project-512312/voting-image/seed:1.1
```

If using another GCP project or repository, update the image references in the corresponding Deployment and Job manifests. The GKE nodes must have permission to pull these images.

## 3. Connect to GKE

Create the GKE cluster `voting-cluster` if needed. Replace `CLUSTER_LOCATION` with its actual zone or region.

```bash
gcloud auth login
gcloud config set project iac-project-512312
gcloud container clusters get-credentials voting-cluster --location CLUSTER_LOCATION
kubectl config current-context
kubectl get nodes
kubectl get storageclass
```

Check that the context points to the intended GKE cluster and that `standard-rwo` is available.

## 4. Deploy the application

From the repository root:

```bash
kubectl apply -f k8s/ConfigMap.yaml -f k8s/db-configmap.yaml -f k8s/db-secrets.yaml -f k8s/db-pvc.yaml
kubectl apply -f k8s/db-service.yaml -f k8s/redis-service.yaml -f k8s/vote-service.yaml -f k8s/result-service.yaml
kubectl apply -f k8s/db-deployment.yaml -f k8s/redis-deployment.yaml -f k8s/vote-deployment.yaml -f k8s/result-deployment.yaml -f k8s/worker-deployment.yaml
kubectl get pods
kubectl get pvc
```

Wait until the seven application Pods are running and ready and the PVC `db-data` is bound. Verify that a manual vote is reflected in the results before running the benchmark.

The PostgreSQL ConfigMap and Secret provide the database settings. The supplied password is for the lab environment only.

## 5. Access the application

```bash
kubectl get services
```

Wait for the `EXTERNAL-IP` of both LoadBalancer Services to be assigned.

| Interface | URL |
|---|---|
| Vote | `http://<vote-service EXTERNAL-IP>/` |
| Result | `http://<result-service EXTERNAL-IP>:4000/` |

## 6. Run the seed Job

```bash
kubectl apply -f k8s/seed-job.yaml
kubectl get jobs
kubectl logs -f job/generate-votes-job
```

Seed uses `VOTE_URL=http://vote-service/` from `app-config`. Its init container waits for Vote to respond. The Job does not restart automatically on failure.

To rerun the benchmark:

```bash
kubectl delete job generate-votes-job
kubectl apply -f k8s/seed-job.yaml
```

This sends a new batch of 3,000 requests; it does not reset existing database votes.

## 7. Clean up

```bash
kubectl delete -f k8s/
```

This also deletes the PVC and may delete its underlying disk and stored votes. Delete the GKE cluster when no longer needed to avoid ongoing resource charges.

## Local testing

The current manifests target GKE. For Minikube, adapt the application image references and pull policies to locally loaded images, and use an available local StorageClass (e.g. `standard`). Use `minikube tunnel` to access LoadBalancer Services locally.
