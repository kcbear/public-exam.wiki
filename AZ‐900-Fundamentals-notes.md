Introduction
1. Azure portal - one stop shop managing resources
2. Azure CLI - manage resources
3. Azure PowerShell - with modules and 'cmdlets' to fit in workflow
4. Azure Cloud Shell - works from anywhere: browser/mobile. 
5. Azure mobile Apps
6. ARM templates - automate infra setup/idempotent

[Microsoft Azure Fundamentals: Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/)

Cloud concept
1. compute/network/storage
2. low cost/easy adoption/unlimited resources
3. Terms: 
* HA, Reliability [resilience] 
* Scalability
* Predictability, Security
* Gov, Manageability

Cloud service models
* IaaS - VM, VNET, Storage - bare metal/provisioning servers/no ownership of hardware/complete control over infra
* PaaS - App Services, Azure CDN, Cosmos DB - Super set of IaaS = server+network+middleware, web app life cycle/avoid license hell/  
* SaaS - Microsoft 365 - managed rental software/client pay access fee
* Serverless - run on someone's server. e.g. Azure Functions.  - a single function of code can be hosted, deployed, run, managed but no maintain of full application

[Describe Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)

Compute
1. scale set/HA/Auto scaling. Baseline VM is what to be copied to make the scale set VMs
2. PaaS, app services, Server+Network+Storaged managed by Azure
3. container: self-contained/dependencies inside container/deploy anywhere
4. App Service: Web Apps, web app container and API Apps (backend)
5. Azure Container Registry: track image/manager files and artifacts for containers/feed image to ACI and AKS/ use Azure identity and security
6. Azure function - no traffic/resources usage = no cost
7. 