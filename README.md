# AKS Secure Private Ingress with Azure Monitor

A hands-on project deploying a hardened Azure Kubernetes Service (AKS) cluster with a private NGINX ingress controller, no public IP exposure, and full observability via Container Insights and Log Analytics alerting.

> **Skill level:** Intermediate  
> **Time to complete:** 2–3 hours  
> **Cost estimate:** ~$0.50–$1.00 on Azure free tier (delete resources when done)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                        Azure VNet                        │
│                                                          │
│   ┌─────────────────────────────────────────────────┐   │
│   │                  AKS Cluster                    │   │
│   │                                                 │   │
│   │   ┌─────────────┐      ┌────────────────────┐  │   │
│   │   │ azure-vote  │      │  NGINX Ingress      │  │   │
│   │   │   front     │◄─────│  Controller         │  │   │
│   │   └─────────────┘      └────────────────────┘  │   │
│   │   ┌─────────────┐               ▲              │   │
│   │   │ azure-vote  │               │              │   │
│   │   │   back      │               │              │   │
│   │   │  (Redis)    │        Internal LB           │   │
│   └───┴─────────────┴──────── 10.224.0.x ──────────┘   │
│                                    ▲                     │
│              VNet-internal traffic only                  │
│              (no public internet access)                 │
└─────────────────────────────────────────────────────────┘
                          │
              ┌───────────▼────────────┐
              │   Log Analytics        │
              │   Workspace            │
              │   (Container Insights  │
              │    + Alert Rules)      │
              └────────────────────────┘
```

---

## What This Project Covers

- AKS cluster provisioning with Azure CNI and RBAC
- NGINX Ingress Controller deployed with an internal Azure Load Balancer (private VNet IP only)
- Sample workload (azure-vote app) exposed through the private ingress
- Container Insights wired up via Log Analytics for pod and node level observability
- KQL based alert rule that fires to email when pod restarts exceed a threshold
- Traffic verification from inside the cluster using a temporary jump pod

---

## Prerequisites

- Azure subscription (free tier works)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- [Helm](https://helm.sh/docs/intro/install/) installed
- PowerShell (Windows) or bash (Linux/macOS)

---

## Project Structure

```
.
├── manifests/
│   ├── azure-vote.yaml        # Deployment, Services, and Ingress for the sample app
│   └── crash-loop-test.yaml   # Pod for testing alert rules
├── screenshots/
│   ├── 01-cluster-nodes.png
│   ├── 02-private-lb-ip.png
│   ├── 03-ingress-curl-response.png
│   ├── 04-container-insights-cluster.png
│   ├── 05-container-insights-containers.png
│   ├── 06-log-analytics-query.png
│   └── 07-alert-fired.png
└── README.md
```

---

## Step 1 — Provision the AKS Cluster

Register required Azure providers if this is a fresh subscription:

```powershell
az provider register --namespace Microsoft.ContainerService
az provider register --namespace Microsoft.OperationalInsights
az provider register --namespace Microsoft.OperationsManagement
```

Create a resource group and Log Analytics workspace:

```powershell
az group create `
  --name aks-lab `
  --location eastus

az monitor log-analytics workspace create `
  --resource-group aks-lab `
  --workspace-name log-aks-lab `
  --location eastus
```

Capture the workspace resource ID:

```powershell
$WORKSPACE_ID = az monitor log-analytics workspace show `
  --resource-group aks-lab `
  --workspace-name log-aks-lab `
  --query id -o tsv
```

Create the cluster:

```powershell
az aks create `
  --resource-group aks-lab `
  --name aks-lab-cluster `
  --location eastus `
  --node-count 2 `
  --node-vm-size Standard_B2s `
  --network-plugin azure `
  --enable-rbac `
  --enable-addons monitoring `
  --workspace-resource-id $WORKSPACE_ID `
  --generate-ssh-keys `
  --tier free
```

Pull kubeconfig and verify:

```powershell
az aks get-credentials `
  --resource-group aks-lab `
  --name aks-lab-cluster

kubectl get nodes
```

> Both nodes should show `Ready` status.


> ![Cluster nodes ready](screenshots/01-cluster-nodes.png)

---

## Step 2 — Install NGINX Ingress with Internal Load Balancer

```powershell
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

kubectl create namespace ingress-nginx

helm install ingress-nginx ingress-nginx/ingress-nginx `
  --namespace ingress-nginx `
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-internal"=true `
  --set controller.service.externalTrafficPolicy=Local
```

Verify the ingress controller received a private IP:

```powershell
kubectl get service ingress-nginx-controller -n ingress-nginx
```

The `EXTERNAL-IP` column should show a private address in the `10.x.x.x` range, not a public IP.


> ![Private LB IP confirmed](screenshots/02-private-lb-ip.png)

> **Why internal?** An internal Azure Load Balancer is only reachable from within the VNet. No public IP is assigned, so the workload is completely unreachable from the internet while remaining accessible to any resource inside the VNet or connected via VPN/ExpressRoute.

---

## Step 3 — Deploy the Sample App

Apply the manifest:

```powershell
kubectl apply -f manifests/azure-vote.yaml
```

Watch pods come up:

```powershell
kubectl get pods -w
```

Wait until both pods show `Running`, then confirm the ingress has an address:

```powershell
kubectl get ingress
```

The `ADDRESS` column should match the private IP from step 2.

---

## Step 4 — Verify Traffic from Inside the Cluster

Since there is no public IP, traffic must come from within the VNet. Use a temporary jump pod:

```powershell
kubectl run curl-load `
  --image=curlimages/curl `
  --rm -it `
  --restart=Never `
  -- sh -c 'for i in $(seq 1 20); do curl -s http://<your-private-ip>/ > /dev/null; done; echo done'
```

Replace `<your-private-ip>` with the `EXTERNAL-IP` from step 2. A response of `done` with no errors confirms the ingress is routing traffic correctly through to the app.


> ![Curl response from jump pod](screenshots/03-ingress-curl-response.png)

> **Note:** Attempting to access the private IP from your local machine or browser will time out — that is the expected and correct behaviour.

---

## Step 5 — Verify Container Insights in the Portal

1. Go to **portal.azure.com → Kubernetes services → aks-lab-cluster**
2. Left sidebar → **Monitoring → Insights**
3. Navigate through the **Cluster**, **Nodes**, and **Containers** tabs

<!-- INSERT SCREENSHOT: screenshots/04-container-insights-cluster.png -->
> ![Container Insights cluster view](screenshots/04-container-insights-cluster.png)

<!-- INSERT SCREENSHOT: screenshots/05-container-insights-containers.png -->
> ![Container Insights container level metrics](screenshots/05-container-insights-containers.png)

Verify logs are flowing with this KQL query under **Monitoring → Logs**:

```kql
ContainerLogV2
| where ContainerName == "azure-vote-front"
| project TimeGenerated, LogMessage, PodName
| order by TimeGenerated desc
| take 50
```

<!-- INSERT SCREENSHOT: screenshots/06-log-analytics-query.png -->
> ![Log Analytics KQL query results](screenshots/06-log-analytics-query.png)

> **How to confirm you are querying the right workspace:** Navigate to Logs through the cluster blade — the portal automatically scopes the query to the attached workspace. Run a query returning container names; if your workload names appear, you are in the correct workspace.

---

## Step 6 — Create a Pod Restart Alert Rule

Deploy a crash loop pod to generate restart data:

```powershell
kubectl apply -f manifests/crash-loop-test.yaml
```

Watch restarts climb:

```powershell
kubectl get pod crash-loop-test -w
```

In the portal go to **Monitor → Alerts → Create → Alert rule**:

- **Scope:** Select your Log Analytics workspace (`log-aks-lab`)
- **Condition:** Custom log search, paste the query below
- **Threshold:** Greater than 0, evaluated every 5 minutes
- **Action group:** Email notification

Alert query:

```kql
KubePodInventory
| where Namespace == "default"
| where PodRestartCount > 3
| summarize AggregatedValue = max(PodRestartCount) by bin(TimeGenerated, 5m)
```

<!-- INSERT SCREENSHOT: screenshots/07-alert-fired.png -->
> ![Alert fired in Azure Monitor](screenshots/07-alert-fired.png)

Clean up the crash loop pod after confirming the alert fires:

```powershell
kubectl delete pod crash-loop-test
```

---

## Manifests

### `manifests/azure-vote.yaml`

<details>
<summary>Click to expand</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: azure-vote-back
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: azure-vote-back
  template:
    metadata:
      labels:
        app: azure-vote-back
    spec:
      containers:
      - name: azure-vote-back
        image: mcr.microsoft.com/oss/bitnami/redis:6.0.8
        env:
        - name: ALLOW_EMPTY_PASSWORD
          value: "yes"
        ports:
        - containerPort: 6379
---
apiVersion: v1
kind: Service
metadata:
  name: azure-vote-back
  namespace: default
spec:
  selector:
    app: azure-vote-back
  ports:
  - port: 6379
    targetPort: 6379
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: azure-vote-front
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: azure-vote-front
  template:
    metadata:
      labels:
        app: azure-vote-front
    spec:
      containers:
      - name: azure-vote-front
        image: mahmoudtimoumi/azure-vote-front:v1
        ports:
        - containerPort: 80
        env:
        - name: REDIS
          value: "azure-vote-back"
---
apiVersion: v1
kind: Service
metadata:
  name: azure-vote-front
  namespace: default
spec:
  selector:
    app: azure-vote-front
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: azure-vote-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: azure-vote-front
            port:
              number: 80
```

</details>

### `manifests/crash-loop-test.yaml`

<details>
<summary>Click to expand</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash-loop-test
  namespace: default
spec:
  containers:
  - name: crash-loop
    image: busybox
    command: ["sh", "-c", "exit 1"]
  restartPolicy: Always
```

</details>

---

## Key Concepts

**Internal Load Balancer vs ClusterIP**
ClusterIP is a virtual IP that exists only inside the Kubernetes cluster. An internal Azure Load Balancer gets a real private IP in the VNet, reachable by any resource in the VNet but not from the public internet.

**Ingress controller namespace vs Ingress resource namespace**
The ingress controller is a cluster-wide component that watches all namespaces. The Ingress resource lives in the same namespace as the app it routes to, because Service references are namespace-scoped.

**Free tier observability**
The managed Prometheus metrics pipeline is not available on Azure free tier. Container Insights via Log Analytics is the alternative and covers node metrics, pod metrics, and container logs.

---

## Cleanup

Delete all resources when done to avoid charges:

```powershell
az group delete --name aks-lab --yes --no-wait
```

This deletes the cluster, load balancer, Log Analytics workspace, and all associated resources.

---

## What's Next

- Add Workload Identity and pull secrets from Azure Key Vault with zero credentials in manifests
- Apply NetworkPolicy to restrict east-west traffic so only the ingress controller can reach app pods
- Set up Horizontal Pod Autoscaler and stress test with k6 to watch pods scale live