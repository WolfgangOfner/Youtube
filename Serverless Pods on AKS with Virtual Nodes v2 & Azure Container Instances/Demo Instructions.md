## Define Variables
```powershell
$Location="CanadaCentral"
$ResourceGroupName="aks-virtualnodes-v2-rg"
$AksName="aks-virtualnodes-v2-aks"
$AcrName="aksvirtualnodesv2acr$(Get-Random -Minimum 10000 -Maximum 99999)"
$ExtensionName="virtualnodes"
$WhoamiImage="whoami"
$DemoNamespace="virtualnodes-v2-demo"
```

## Register Providers and Install the k8s-extension CLI Extension
Virtual Nodes v2 is delivered as an AKS cluster extension and runs on Azure Container Instances (ACI).
```bash
az extension add --name k8s-extension --upgrade

# --wait blocks until the registration is finished
az provider register --namespace Microsoft.ContainerInstance
az provider register --namespace Microsoft.KubernetesConfiguration
az provider register --namespace Microsoft.ContainerService

# All three must show "Registered"
az provider show --namespace Microsoft.ContainerInstance --query registrationState -o tsv
az provider show --namespace Microsoft.KubernetesConfiguration --query registrationState -o tsv
az provider show --namespace Microsoft.ContainerService --query registrationState -o tsv
```

## Create the Resource Group and Azure Container Registry
```bash
az group create `
  --name $ResourceGroupName `
  --location $Location

az acr create `
  --resource-group $ResourceGroupName `
  --name $AcrName `
  --sku Basic
```

## Import the traefik/whoami Image into ACR
```bash
az acr import `
  --name $AcrName `
  --source docker.io/traefik/whoami `
  --image $WhoamiImage

az acr repository show-tags `
  --name $AcrName `
  --repository $WhoamiImage `
  -o table
```

## Create the AKS Cluster with the Virtual Nodes v2 Prerequisites
Prerequisites: Azure CNI in node-subnet mode (no overlay, no BYO VNet), network policy Calico or none, workload identity enabled and at least one node with 4+ vCPUs and 16+ GiB memory.

Each virtual node reserves about 3 vCPUs and 12 GiB on an AKS node, on top of the system pods. A 4 vCPU node (D4ds_v5) is too small in practice: the `virtualnodes-0` pod stays Pending with `Insufficient cpu` and the extension install times out. Use at least 2x4 vCPU nodes.
```bash
az aks create `
  --resource-group $ResourceGroupName `
  --name $AksName `
  --node-count 2 `
  --node-vm-size Standard_D4ds_v5 `
  --network-plugin azure `
  --enable-oidc-issuer `
  --enable-workload-identity `
  --attach-acr $AcrName

az aks get-credentials `
  --resource-group $ResourceGroupName `
  --name $AksName `
  --overwrite-existing

kubectl get nodes -o wide
```

## Enable Virtual Nodes v2
```bash
az k8s-extension create `
  --name $ExtensionName `
  --extension-type Microsoft.virtualnodes `
  --cluster-name $AksName `
  --resource-group $ResourceGroupName `
  --cluster-type managedClusters `
  --configuration-settings replicaCount=1

# provisioningState can stay Pending for a few minutes, wait for Succeeded
az k8s-extension show `
  --name $ExtensionName `
  --cluster-name $AksName `
  --resource-group $ResourceGroupName `
  --cluster-type managedClusters `
  --query "{state:provisioningState, version:currentVersion}" -o table

kubectl get pods --namespace vn-system
```

## Verify the Virtual Node
```bash
kubectl get nodes -L virtualization
kubectl describe node -l virtualization=virtualnode2 | Select-String "Taints", "virtualization", "Capacity" -Context 0,3
```

## Allow the Virtual Node to Pull from ACR
Grant the extension managed identity the AcrPull role, so pods on the virtual node can pull from the private registry without a pull secret.
```bash
$ExtensionPrincipalId = az k8s-extension show `
  --name $ExtensionName `
  --cluster-name $AksName `
  --resource-group $ResourceGroupName `
  --cluster-type managedClusters `
  --query aksAssignedIdentity.principalId -o tsv

$AcrId = az acr show `
  --name $AcrName `
  --resource-group $ResourceGroupName `
  --query id `
  -o tsv

az role assignment create `
  --assignee-object-id $ExtensionPrincipalId `
  --assignee-principal-type ServicePrincipal `
  --role AcrPull `
  --scope $AcrId

# The role assignment can take several minutes to propagate
```

## Deploy whoami to the Virtual Node
The `virtualization: virtualnode2` node selector and the `virtual-kubelet.io/provider` toleration schedule the pods onto ACI.
```bash
kubectl create namespace $DemoNamespace

$WhoamiVirtualNode = @"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami-virtualnode
  namespace: $DemoNamespace
spec:
  replicas: 3
  selector:
    matchLabels:
      app: whoami-virtualnode
  template:
    metadata:
      labels:
        app: whoami-virtualnode
    spec:
      containers:
        - name: whoami
          image: $AcrName.azurecr.io/$WhoamiImage
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: "1"
              memory: 1Gi
      nodeSelector:
        virtualization: virtualnode2
        kubernetes.io/os: linux
      tolerations:
        - key: virtual-kubelet.io/provider
          operator: Exists
          effect: NoSchedule
---
apiVersion: v1
kind: Service
metadata:
  name: whoami-virtualnode
  namespace: $DemoNamespace
spec:
  type: LoadBalancer
  selector:
    app: whoami-virtualnode
  ports:
    - port: 80
      targetPort: 80
"@

$WhoamiVirtualNode | kubectl apply -f -

kubectl rollout status deployment/whoami-virtualnode -n $DemoNamespace --timeout=300s
```

## Verify the Pods Run on the Virtual Node
The NODE column shows the virtual node, not a VM node.
```bash
kubectl get pods -n $DemoNamespace -o wide
```

## Deploy a Regular Pod for Comparison
Same image without the node selector, so it lands on a normal VM node.
```bash
kubectl create deployment whoami-vm `
  --image=$AcrName.azurecr.io/$WhoamiImage `
  --replicas=1 `
  -n $DemoNamespace

kubectl rollout status deployment/whoami-vm -n $DemoNamespace --timeout=120s
kubectl get pods -n $DemoNamespace -o wide
```

## Call whoami on the Virtual Node
Port forwarding isn't supported on virtual nodes, so use the load balancer IP.
```powershell
kubectl get svc whoami-virtualnode -n $DemoNamespace 

$WhoamiIp = kubectl get svc whoami-virtualnode -n $DemoNamespace -o jsonpath="{.status.loadBalancer.ingress[0].ip}"
Write-Host "http://$WhoamiIp"

# Hostname and pod IP change between calls as the load balancer spreads requests over the pods running in ACI
# -DisableKeepAlive opens a new connection per call, otherwise Windows bash can reuse one connection and keep hitting the same pod
1..6 | ForEach-Object { (Invoke-WebRequest http://$WhoamiIp -UseBasicParsing -DisableKeepAlive).Content -split "`n" | Select-String "^Hostname|^IP: (?!127\.|::1|fe80)" }
```

## Burst to ACI
Scale out. New pods start on serverless compute in seconds, without waiting for new VM nodes.
```bash
kubectl scale deployment whoami-virtualnode -n $DemoNamespace --replicas=20
kubectl get pods -n $DemoNamespace -l app=whoami-virtualnode -w   # Ctrl+C when all are Running

kubectl get pods -n $DemoNamespace -l app=whoami-virtualnode -o wide
kubectl get nodes
```

## Show the Backing Azure Container Instances
Every pod on the virtual node is a container group in the AKS node resource group (`MC_...`).
```powershell
$NodeResourceGroup = az aks show --resource-group $ResourceGroupName --name $AksName --query nodeResourceGroup -o tsv

az container list --resource-group $NodeResourceGroup `
  --query '[].{Pod:tags.\"virtualnode.pods.name\", Namespace:tags.\"virtualnode.pods.namespace\", State:provisioningState, IP:ipAddress.ip}' -o table
```

## Run a Command in a Pod on the Virtual Node
`kubectl exec` with arguments is supported. The whoami image has no shell, so run its binary directly.
```bash
$Pod = kubectl get pods -n $DemoNamespace -l app=whoami-virtualnode -o jsonpath="{.items[0].metadata.name}"
kubectl exec -n $DemoNamespace $Pod -- /whoami -help
```

## Clean Up
Delete the workloads first, otherwise orphaned container groups keep running and incurring charges.
```bash
kubectl delete namespace $DemoNamespace

az k8s-extension delete `
  --name $ExtensionName `
  --cluster-name $AksName `
  --resource-group $ResourceGroupName `
  --cluster-type managedClusters `
  --yes

kubectl delete node -l virtualization=virtualnode2

az group delete --name $ResourceGroupName --yes --no-wait
```