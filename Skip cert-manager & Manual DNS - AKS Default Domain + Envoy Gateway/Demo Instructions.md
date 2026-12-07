## Define Variables
```powershell
$AksName="defaultdomain-envoy-aks"
$Location="CanadaCentral"
$ResourceGroupName="defaultdomain-envoy-rg"
# Decides the Gateway API version AKS installs: 1.36 gets v1.5.1, 1.37 gets v1.6.1
$KubernetesVersion="1.37"

$EnvoyGatewayVersion="v1.10.0"
$GatewayNamespace="envoy-gateway"
$GatewayName="gateway"
$GatewayClassName="envoy"
$CertificateSecretName="default-domain-cert"

$DemoAppNamespace="demo-ns"
$DemoAppName="demo"
$PreviewAppNamespace="preview-ns"
$PreviewAppName="pr-42"
```

## Install the aks-preview Extension and Register the Preview Feature
Needs Azure CLI 2.86.0 or later and the `aks-preview` extension 19.0.0b26 or later. The feature registration is only needed once per subscription.
```powershell
az extension add --name aks-preview --allow-preview true --upgrade

az feature register --namespace Microsoft.ContainerService --name DefaultDomainPreview

# Must show "Registered", this can take a few minutes
az feature show --namespace Microsoft.ContainerService --name DefaultDomainPreview --query properties.state -o tsv

az provider register --namespace Microsoft.ContainerService
```

## Create AKS
No `--enable-app-routing-istio`, Envoy takes its place. The application routing add-on stays, because the default domain runs in it. `--enable-gateway-api` stays as well, AKS installs and owns the Gateway API CRDs.
```powershell
az group create `
  --name $ResourceGroupName `
  --location $Location

az aks create `
  --name $AksName `
  --resource-group $ResourceGroupName `
  --location $Location `
  --kubernetes-version $KubernetesVersion `
  --node-count 2 `
  --enable-managed-identity `
  --enable-app-routing `
  --app-routing-default-nginx-controller None `
  --enable-gateway-api `
  --enable-default-domain `
  --generate-ssh-keys

az aks get-credentials `
  --resource-group $ResourceGroupName `
  --name $AksName `
  --overwrite-existing
```

## Check What AKS Manages
The Gateway API CRDs are managed by AKS and come from the standard channel. There is no GatewayClass yet.
```powershell
kubectl get crd gateways.gateway.networking.k8s.io -o jsonpath="{.metadata.annotations}"

kubectl get gatewayclass
```

The managed `external-dns` must watch Gateway API routes, otherwise no DNS record is published for Envoy. The arguments must contain `--source=gateway-httproute`.
```powershell
kubectl get pods -n app-routing-system

kubectl get deployment default-domain-dns-external-dns -n app-routing-system -o jsonpath="{.spec.template.spec.containers[0].args}"
```

## Deploy Envoy
The Envoy chart normally installs its own Gateway API CRDs from the experimental channel. AKS already owns these CRDs and only allows the standard channel, so install only the Envoy CRDs and then the chart with `crds.enabled=false`.
```powershell
# Helm 4 writes "Pulled:" and "Digest:" lines into the output, the filter keeps them away from kubectl
helm template envoy-crds oci://docker.io/envoyproxy/gateway-crds-helm `
  --version $EnvoyGatewayVersion `
  --set crds.gatewayAPI.enabled=false `
  --set crds.envoyGateway.enabled=true | Where-Object { $_ -notmatch "^(Pulled|Digest): " } | kubectl apply --server-side -f -

kubectl get crd | Select-String "gateway.envoyproxy.io"

helm install envoy oci://docker.io/envoyproxy/gateway-helm `
  --version $EnvoyGatewayVersion `
  --namespace $GatewayNamespace `
  --create-namespace `
  --set crds.enabled=false

kubectl wait --for=condition=Available deployment/envoy-gateway -n $GatewayNamespace --timeout=5m

kubectl get pods -n $GatewayNamespace
```

## Get the Assigned Domain
```powershell
$Domain = az aks approuting defaultdomain show `
  --resource-group $ResourceGroupName `
  --name $AksName `
  --query domainName -o tsv

# The wildcard certificate covers exactly one label in front of the domain
$DemoUrl = "demo.$Domain"
$PreviewUrl = "pr-42.$Domain"

$Domain
```

## Request the Managed Certificate
The certificate goes into the namespace of the Gateway, so the Gateway can reference the Secret without a `ReferenceGrant`. No cert-manager and no ClusterIssuer.
```powershell
$Certificate = @"
apiVersion: approuting.kubernetes.azure.com/v1alpha1
kind: DefaultDomainCertificate
metadata:
  name: $CertificateSecretName
  namespace: $GatewayNamespace
spec:
  target:
    secret: $CertificateSecretName
"@

$Certificate | kubectl apply -f -

# Issuing the certificate usually takes a few minutes
kubectl wait --for=condition=Available defaultdomaincertificate/$CertificateSecretName -n $GatewayNamespace --timeout=5m

kubectl get secret $CertificateSecretName -n $GatewayNamespace

$CertBase64 = kubectl get secret $CertificateSecretName -n $GatewayNamespace -o jsonpath="{.data.tls\.crt}"
$Cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2 -ArgumentList @(,[Convert]::FromBase64String($CertBase64))
$Cert | Format-List DnsNameList, Issuer, NotBefore, NotAfter
```

## Create the GatewayClass and the Gateway
One wildcard HTTPS listener for the whole domain, with the managed certificate. Every namespace can attach routes.

Routes must attach to the Gateway directly. The managed `external-dns` doesn't follow a `ListenerSet`, so a route behind a `ListenerSet` gets no DNS record.
```powershell
$GatewayClass = @"
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: $GatewayClassName
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
"@

$GatewayClass | kubectl apply -f -

$Gateway = @"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: $GatewayName
  namespace: $GatewayNamespace
spec:
  gatewayClassName: $GatewayClassName
  listeners:
  - name: https-listener
    hostname: "*.$Domain"
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - name: $CertificateSecretName
    allowedRoutes:
      namespaces:
        from: All
"@

$Gateway | kubectl apply -f -

kubectl wait --for=condition=Programmed gateway/$GatewayName -n $GatewayNamespace --timeout=5m

kubectl get gatewayclass
kubectl get gateway -n $GatewayNamespace
```

## Deploy Test App
The app team only needs an `HTTPRoute`. The hostname on the route is what the managed `external-dns` publishes.
```powershell
kubectl create ns $DemoAppNamespace

kubectl run $DemoAppName `
  --image=traefik/whoami `
  --expose `
  --port=80 `
  --namespace=$DemoAppNamespace

$HttpRouteDemo = @"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: ${DemoAppName}-http-route
  namespace: $DemoAppNamespace
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: $GatewayName
      namespace: $GatewayNamespace
  hostnames:
    - $DemoUrl
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: $DemoAppName
          port: 80
"@

$HttpRouteDemo | kubectl apply -f -

kubectl get all,httproute -n $DemoAppNamespace
```

## Verify the DNS Record
No manual "Update DNS" step. AKS created an A record that points to the address of the Envoy Gateway.
```powershell
$GatewayIp=$(kubectl get gateway $GatewayName -n $GatewayNamespace -o jsonpath='{.status.addresses[0].value}')
$GatewayIp

# If the name doesn't resolve yet, wait a minute for DNS to propagate and run it again
Resolve-DnsName $DemoUrl -Type A | Select-Object Name, IPAddress
```

## Call the App over HTTPS
The request only succeeds when the certificate is trusted. `X-Forwarded-Proto: https` and the `X-Envoy` header show that Envoy terminated TLS.
```powershell

# Open it in the browser and check the lock icon next to the URL
Start-Process "https://$DemoUrl"
```

## Add a Preview Environment
A second app in its own namespace, for example a preview of pull request 42. The Gateway and the certificate stay untouched, the app only brings an `HTTPRoute`.
```powershell
kubectl create ns $PreviewAppNamespace

kubectl run $PreviewAppName `
  --image=traefik/whoami `
  --expose `
  --port=80 `
  --namespace=$PreviewAppNamespace

$HttpRoutePreview = @"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: ${PreviewAppName}-http-route
  namespace: $PreviewAppNamespace
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: $GatewayName
      namespace: $GatewayNamespace
  hostnames:
    - $PreviewUrl
  rules:
    - backendRefs:
        - name: $PreviewAppName
          port: 80
"@

$HttpRoutePreview | kubectl apply -f -

kubectl get httproute -A
```

```powershell
# If the name doesn't resolve yet, wait a minute for DNS to propagate and run it again
Resolve-DnsName $PreviewUrl -Type A | Select-Object Name, IPAddress

Start-Process "https://$PreviewUrl"
```

### Troubleshooting: Gateway Not Programmed or Hostname Doesn't Resolve
Check the listener and the route. A listener with `InvalidCertificateRef` means the Secret with the certificate isn't there yet. The route must show `Accepted` and `ResolvedRefs` for the Gateway.
```powershell
kubectl describe gateway $GatewayName -n $GatewayNamespace
kubectl describe httproute -n $DemoAppNamespace
kubectl describe defaultdomaincertificate $CertificateSecretName -n $GatewayNamespace
```

Check the managed `external-dns`. `Desired change: CREATE` lines mean the record was published and only needs time to propagate. No record lines at all mean it found no hostname: the arguments in "Check What AKS Manages" don't contain `--source=gateway-httproute`, or the route is attached to a `ListenerSet` instead of the Gateway.
```powershell
kubectl logs -n app-routing-system deployment/default-domain-dns-external-dns --tail=30
```

## Clean Up
```powershell
az group delete --name $ResourceGroupName --yes --no-wait
```