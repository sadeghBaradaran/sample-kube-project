# sample-kube-project

Kubernetes sample project with autoscaling: a voting app with Postgres, Redis, a worker, and an ingress.

## Usage

1. Create a cluster (for example with Rancher).
2. Create the database password secret. Do not commit the real value:

   ```bash
   kubectl create secret generic db-password --from-literal=password='<your-password>'
   ```

   `postgres_secret.yaml` is an example of the same secret with a placeholder value.

3. Apply the manifests:

   ```bash
   kubectl apply -f .
   ```
