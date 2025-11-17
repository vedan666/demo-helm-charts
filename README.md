**Project Overview**

- **Purpose**: A simple Helm chart for deploying an NGINX-based application.
- **Location**: The Helm chart files live in the `nginx-helm-chart/` directory.

**Repository Layout**
- `nginx-helm-chart/`: top-level chart directory
	- `Chart.yaml`: chart metadata
	- `DevValues.yaml`, `QaValues.yaml`, `ProdValues.yaml`: environment-specific values files
	- `templates/`: Kubernetes manifest templates
		- `deployment.yaml`
		- `service.yaml`
		- `ingress.yaml`

**Prerequisites**
- **Helm**: Helm v3.x installed and on `PATH`.
- **kubectl**: `kubectl` configured with access to the target cluster and correct context.
- **Cluster**: A Kubernetes cluster where you can install resources (minikube, kind, cloud provider).

**How the Chart Works (high level)**
- The chart uses standard Helm template files in `templates/` to create a Deployment, Service, and optionally an Ingress.
- Environment-specific settings (replicas, image tag, resource requests/limits, ingress host) are provided via the `*Values.yaml` files.
- You can install the chart by supplying one of the provided values files with the `-f` flag, or override individual values via `--set`.

**Common Files Explained**
- `Chart.yaml`: Chart metadata such as name, version, and appVersion.
- `DevValues.yaml`, `QaValues.yaml`, `ProdValues.yaml`: Example values tuned for each environment. Use these as starting points.
- `templates/deployment.yaml`: Defines the Deployment (image, replicas, env, liveness/readiness probes if present).
- `templates/service.yaml`: Defines the Service to expose the pods.
- `templates/ingress.yaml`: Defines Ingress rules (only applied when enabled in values).

**Quick Start — Install to a Cluster**
1. Choose the values file for the target environment: `DevValues.yaml`, `QaValues.yaml`, or `ProdValues.yaml`.
2. Install the chart using Helm:

```powershell
# From the repository root (where `nginx-helm-chart` is located)
helm install my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/DevValues.yaml
```

- To install for QA or Prod, replace the `-f` file with `QaValues.yaml` or `ProdValues.yaml`.

**Upgrade (redeploy) with new values or image**
```powershell
# Use helm upgrade to change values or update the image tag
helm upgrade my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/ProdValues.yaml

# Or override a single value on the command line (example: update image tag)
helm upgrade my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/ProdValues.yaml --set image.tag=1.2.3
```

**Uninstall / Cleanup**
```powershell
helm uninstall my-nginx
```

**Useful Helm Commands**
- Lint the chart for common issues:

```powershell
helm lint ./nginx-helm-chart
```

- Render templates locally to inspect generated manifests:

```powershell
helm template my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/DevValues.yaml
```

- Dry-run install (shows what would be applied):

```powershell
helm install my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/DevValues.yaml --dry-run --debug
```

**Example: Deploying to a Specific Kubernetes Context**
```powershell
# Set the kubectl context first, or pass the kubeconfig explicitly
kubectl config use-context my-cluster-context
helm upgrade --install my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/QaValues.yaml
```

**Customizing Values**
- You can edit `DevValues.yaml`/`QaValues.yaml`/`ProdValues.yaml` before installing.
- Alternatively, override single values at install time with `--set`, for example:

```powershell
helm install my-nginx ./nginx-helm-chart -f ./nginx-helm-chart/DevValues.yaml --set replicaCount=3 --set image.tag=stable
```

**Ingress Notes**
- If `ingress` is enabled in your chosen values file, ensure your cluster has an ingress controller (e.g., NGINX Ingress Controller).
- Configure DNS or `/etc/hosts` to point the hostname in the values to the cluster IP if testing locally.

**Validation & Troubleshooting**
- Check Helm release status:

```powershell
helm status my-nginx
```

- Inspect Kubernetes resources created by the chart:

```powershell
kubectl get all -l app.kubernetes.io/name=nginx -n default
kubectl describe deployment my-nginx
kubectl logs deployment/my-nginx
```

- If pods are not starting, describe the pod and check events:

```powershell
kubectl describe pod <pod-name>
kubectl logs <pod-name> -c <container-name>
```

**Tips**
- Use `helm template` to debug templating logic without talking to the cluster.
- Keep environment-specific secrets out of these values files; use sealed secrets or external secret stores for production.
- Use CI pipelines to lint and `helm template` charts before deployment.

**Next Steps / Recommendations**
- Add a `values.schema.json` to enable validation and editor autocompletion for values.
- Add a `tests/` folder with simple smoke-test manifests (Helm chart tests) to validate deployments.

**Contact / Maintainers**
- If you need help, open an issue or contact the repo maintainer.


---
Generated on: November 17, 2025

