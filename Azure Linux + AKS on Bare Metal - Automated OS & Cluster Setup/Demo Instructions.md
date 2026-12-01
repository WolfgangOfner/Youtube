## Prepare Susbcription
```powershell
$SubscriptionId=$(az account show --query id --output tsv)

az feature register `
  --subscription $SubscriptionId `
  --namespace Microsoft.HybridContainerService `
  --name hiddenPreviewAccess

az feature register `
  --subscription $SubscriptionId `
  --namespace Microsoft.HybridConnectivity `
  --name hiddenPreviewAccess

az provider register --namespace Microsoft.HybridCompute
az provider register --namespace Microsoft.HybridContainerService
az provider register --namespace Microsoft.Kubernetes
az provider register --namespace Microsoft.ExtendedLocation

az provider show --namespace Microsoft.HybridCompute --query registrationState -o tsv
az provider show --namespace Microsoft.HybridContainerService --query registrationState -o tsv
az provider show --namespace Microsoft.Kubernetes --query registrationState -o tsv
az provider show --namespace Microsoft.ExtendedLocation --query registrationState -o tsv
```

## Create Hyper-V VM
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
.\set-network.ps1
```

Download OS from Azure Portal --> Azure Arc --> Machine provisioning --> Download and install
This downloads the image and app configurator

Create the Hyper-V virtual machine
- Specify Generation: Select Generation 2.
- Assign Memory: Set the startup memory to 16000 MB.
- Configure Networking: Select the virtual network switch created earlier. By default, the provided script names this switch HV-Internal-NAT.
- Create a New Virtual Hard Disk: Create a new virtual hard disk with 256 GB of storage.
- Installation Options: Select Install an operating system from a bootable CD/DVD-ROM and choose the ROE image file downloaded in Prepare the ROE Image.

Update the VM settings
- In Hyper-V Manager, right-click the VM, then select Settings.
- Under Security, clear Enable Secure Boot and select Enable Trusted Platform Module.
- Under Processor, set the virtual processor count to at least 4.

Start the VM and wait until login screen. This should show connection status = Online

If connection status = Offline --> ncpa.cpl --> Ethernet --> sharing. Either enable or disable and re-enable sharing. 

network sharing
Get-NetIPAddress -InterfaceAlias 'vEthernet (HV-Internal-NAT)' -AddressFamily IPv4 
--> IP should be something like 192.168.137.1 and not 169.254.224.251


## Deploy AKS
Use app configurator and enter IP
edgeuser
Password1

Download Voucher

Upload Voucher on Azure

Site --> Configure --> Create Azure Arc Gateway

Azure Arc | Machine provisioning --> Deploy --> AKS Arc for Azure Local on Linux

az extension add --name connectedk8s
az connectedk8s proxy --name on-prem-aks --resource-group name on-prem-aks

if you use DHCP and restart the VM, you might receive a new IP, breaking the connection

ssh -i .\XXX-keyPair.pem clouduser@XXX