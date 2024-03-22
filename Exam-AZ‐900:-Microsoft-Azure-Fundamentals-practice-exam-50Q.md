Azure pay as u go


adv of Azure service
- reduce boot time
- reduce device crashes

Ans: 
- M$ managed Desktop for deployment of workstation & servers

XaaS difference

Ans: 

- IaaS: VM+storage+network+OS from cloud provider

- PaaS: app is built and deployed on an Infra without care/install

- SaaS: Software ready and host on cloud base and customer configure their needs

- FaaS: Function aaS. run RPC/serverless computing


Billing details
- Multiple subscriptions within a tenant
- reg Azure Stack, required to re-REGISTERED after adding a subscipriton to an AD tenant
- Existing key vaults are inaccessible when a subscription added to an AD tenant

Ans:
- when you add a subscription to M$ Entra ID(Azure AD)
- user with RBAC roles lose access
- Admin lose access
- Existing key vaults are inaccessible until key vault tenant ID changed
- Managed identities for resources VM/Logic Apps must be re-enabled/recreated
- registered Azure Stack must be registered
- Credit entitlements cannot be moved to another subscription
- Resources can be moved 
- Azure paid by major currencies


Azure Reservation ( it is about SQL database runtimes!)
Ans:
- Azure Res discount not applicable if runtimes of two different SQL DB overlap; E.g. 1pm - 3pm is reservation. 1 DB runs 1pm -2pm, 2nd DB 2pm -3pm. Discount covers both
- util percentages of Azure Res on Azure portal
- Size of Cosmos DB reservation depends on compute

collect log
Ans:
- Azure Log Analytics: collect log data from Azure and on-prem
- Azure Security Centre: monitoring threats within on-prem and Azure workloads/fix discovered vulnerabilities
- Azure Service Health: track maintenance schedules/health alert
- Azure Network Watcher: monitor network traffice, identify latency, routing topology, view logs, diagnose routing issues or endpoint unreachable

App ready and migrate to cloud. Azure Container Service
Ans:
- Azure Container Service is PaaS. Portable.

Azure Blueprints. Understand different artifacts
Ans:
- Role assignment/RBAC/Role base access control, assign users to a group or a built in role.  Azure Blueprints focus on orchestrating 
resource deployments and configurations, while RBAC roles control access and permissions to Azure resources. See, **--role "Contributor" **
```
az role assignment create --assignee "user@example.com" --role "Contributor" --scope "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}"

```

- ARM templates: JSON file, part of Azure Blueprint, some overlap, Blue Print is an overarching concept to a subscription
- Policy assignment: allows enforcement of rules and effects
- resources groups: limit the scope of resources 

Azure TCO Calculator
Ans:
- focus calculations on compute,storage, network

Policy mgmt/Initiative definition
Ans:
- Initiative definition is a collective of policy definition. 
- Subscription, mgmt group
- reducing redundancy. e.g. allowedLocations/allowedSingleLocation
- tenant limit = 1000


increase Security/login
Ans:
- MFA
- Azure key vault: an encrypted sol for storing secrets such as passowrd and encryption keys
- Credential mgr: Control Panel on Windows (totally irrelevant)


Azure Pricing model. Saving concept
Ans:
- Economy of scale

report of profitability of product by cost. Statement about cost of ingress & egress
And:
- Ingress to Azure from on prem is not charged
- Metered plans: charged for outbound data transfer based on Azure datacentre regions, inbound is free
- Unlimited plan: pay a flat fee on selected port speed, both inbound, outbound are free

Compare Cloud pricing model 
And:
- scenarios where consumption is high, consumption based pricing model is less efficient for gauging baseline costs


Enhance security, M$ Entra ID Smart Lockout (Azure AD) feature
Ans:
- Azure AD lockout is tracked at the level of a data centre. Track independently
- who can unlock? AD admin but need to wait until lockout duration to expire (1min and LONGER)


DNS resiliency
Ans:
- Host DNZ zones in Azure DNS

Azure Monitor, root cause of intermittent error
Ans:
- Azure Log Analytics
- Azure Advisor is not. As analyzes resource config and provides recommendation

Azure Functions

Azure CLI

insights for matter affect Azure cost

pricing concern by geographies for Azure


onprem to serverless, resources
- Azure Func/Logic Apps/Event Grid

recomendation for reliability, perf, operational excellence

cloud feature for on demand provisions in minutes

solution for dev and DevOps
- detect perf/analysis/track web app/web app perf and stability

serverless/save cost/write less code

Azure App service/granular insight of perf monitoring

SaaS/IaaS/PaaS/NaaS/DSaaS

US citizen access to system used to develop cloud sol

Cost saving over years/TCO calculator

SSO/ Active Directory

Azure AD/M$ Entra ID/ Access rules/ MFA

At least 1 Node/Serverless/Stateless/Stateless or Stateful - matching compute services

Azure Data Box/ Windows virtual file server/ TB volume of data to import 

Azure Archive Storage/blob
- rehydration

Azure Trust Centre/ Azure Sentinel

Design MFA, secure with 2nd method of authentication
- phone call as 2nd MFA

Azure architect define Azure resources/adhere compliance

Analyzing Azure cost/reduce cost managing apps
- budget alert/Credit alert, enterprise agreement?

Azure spot VM to reduce cost

public cloud characteristic

persist data in container/bind mount?

Identity mgmt/Azure AD B2C, reset password option

Azure VM storage replication/ DR

Subscription/Mgmt Grp/Resources Group/Resources

Azure Data Box Edge service/ preprocessed removing Personally Identifiable Information (PII)









