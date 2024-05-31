
![image](https://github.com/kcbear/AZ-exam/assets/26342445/c85849a9-58a5-43d4-b86f-6750b2319941)

![image](https://github.com/kcbear/AZ-exam/assets/26342445/08211e8b-4cb2-4837-8b45-6a92a6b2edc3)

![image](https://github.com/kcbear/AZ-exam/assets/26342445/5e7e31d7-3f0d-40bc-97e7-0672189686b6)


Q: Azure pay as u go


Q: adv of Azure service
- reduce boot time
- reduce device crashes

Ans: 
- M$ managed Desktop for deployment of workstation & servers

Q: XaaS difference

Ans: 

- IaaS: VM+storage+network+OS from cloud provider

- PaaS: app is built and deployed on an Infra without care/install

- SaaS: Software ready and host on cloud base and customer configure their needs

- FaaS: Function aaS. run RPC/serverless computing


Q: Billing details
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

Q: Azure Reservation ( it is about SQL database runtimes!)
Ans:
- Azure Res discount not applicable if runtimes of two different SQL DB overlap; E.g. 1pm - 3pm is reservation. 1 DB runs 1pm -2pm, 2nd DB 2pm -3pm. Discount covers both
- util percentages of Azure Res on Azure portal
- Size of Cosmos DB reservation depends on compute

Q: collect log
Ans:
- Azure Log Analytics: collect log data from Azure and on-prem
- Azure Security Centre: monitoring threats within on-prem and Azure workloads/fix discovered vulnerabilities
- Azure Service Health: track maintenance schedules/health alert
- Azure Network Watcher: monitor network traffice, identify latency, routing topology, view logs, diagnose routing issues or endpoint unreachable

Q: App ready and migrate to cloud. Azure Container Service
Ans:
- Azure Container Service is PaaS. Portable.

Q: Azure Blueprints. Understand different artifacts
Ans:
- Role assignment/RBAC/Role base access control, assign users to a group or a built in role.  Azure Blueprints focus on orchestrating 
resource deployments and configurations, while RBAC roles control access and permissions to Azure resources. See, **--role "Contributor" **
```
az role assignment create --assignee "user@example.com" --role "Contributor" --scope "/subscriptions/{subscriptionId}/resourceGroups/{resourceGroupName}"

```
- ARM templates: JSON file, part of Azure Blueprint, some overlap, Blue Print is an overarching concept to a subscription
- Policy assignment: allows enforcement of rules and effects
- resources groups: limit the scope of resources 

Q: Azure TCO Calculator
Ans:
- focus calculations on compute,storage, network

Q: Policy mgmt/Initiative definition
Ans:
- Initiative definition is a collective of policy definition. 
- Subscription, mgmt group
- reducing redundancy. e.g. allowedLocations/allowedSingleLocation
- tenant limit = 1000

Q: increase Security/login
Ans:
- MFA
- Azure key vault: an encrypted sol for storing secrets such as passowrd and encryption keys
- Credential mgr: Control Panel on Windows (totally irrelevant)

Q: Azure Pricing model. Saving concept
Ans:
- Economy of scale

Q: Report of profitability of product by cost. Statement about cost of ingress & egress
And:
- Ingress to Azure from on prem is not charged
- Metered plans: charged for outbound data transfer based on Azure datacentre regions, inbound is free
- Unlimited plan: pay a flat fee on selected port speed, both inbound, outbound are free

Q: Compare Cloud pricing model 
And:
- scenarios where consumption is high, consumption based pricing model is less efficient for gauging baseline costs


Q: Enhance security, M$ Entra ID Smart Lockout (Azure AD) feature
Ans:
- Azure AD lockout is tracked at the level of a data centre. Track independently
- who can unlock? AD admin but need to wait until lockout duration to expire (1min and LONGER)


Q: DNS resiliency
Ans:
- Host DNZ zones in Azure DNS

Q: Azure Monitor, root cause of intermittent error
Ans:
- Azure Log Analytics
- Azure Advisor is not. As analyzes resource config and provides recommendation

Q: Azure Functions
Ans:
- Durable Function is an extension of Azure Function for stateful functions in serverless compute environment. Create entity functions manage state, checkpoints and restarts
- dynamic throttels enabled: scale function based on performance counters on various metrics like CPU, memory
- match Condition: one of options in proxies.json file for Azure Function Proxies to break a large API into multiple function apps
- Schedule: CRON
- binding: fetch data from external services

Q: Azure CLI
Ans:
- Azure Classic CLI is no longer updated or maintained.
- Service principals are used to securely log in to the Azure CLI.
- It is not true that the Azure CLI can be set to scope the commands to a specific command group, in both interactive and non-interactive mode. Scoping is only available in interactive mode.  For example, when you use az>> %%vm instead of az>> vm to set the scope of the commands to the vm,  sets the scope. When Azure CLI is scoped, all commands are interpreted in that scope. It is very efficient when a lot of commands are executed in a specific command group.

Q: insights for matter affect Azure cost

Ans:
<ul><li>Ingress data (from VPN)</li><li>Egress data</li><li>The location where the product/service is hosted geographically</li><li>Special services, such as ExpressRoute</li><li>The resource types required by Azure services</li></ul>

Q: pricing concern by geographies for Azure

Q: onprem to serverless, resources
- Azure Func/Logic Apps/Event Grid

Ans:
<div id="tabs_container1582007" class="tabs-container"><ul class="nav nav-tabs"><li class="active"><a href="#tabExplanation1582007" data-toggle="tab">Explanation</a></li></ul><div class="tab-content"><div class="tab-pane active" id="tabExplanation1582007"><p></p><p>Azure Functions is a serverless solution that allows you to execute code based on specified events. Azure Functions cut costs and enable you to write less code and maintain less infrastructure. You focus on the code you want to run, and Azure Functions handles the rest of the platform and infrastructure. Azure Functions scales automatically based on demand and is best used when demand is variable. Azure automatically allocates and deallocates the resources based on demand, and you will be charged only for the CPU time when your function runs. Functions are critical components of serverless computing. Azure Functions can be stateless or stateful and run locally or in the cloud. </p><p>Logic Apps are a serverless solution that configures workflows and choreographs processes. Logic Apps, like Azure Functions, trigger logic based on events. Azure Logic Apps are apps designed by a web-based designer, and it executes logic triggered by Azure services without writing any code. Logic Apps start with a trigger, which fires when a specific event happens or when newly available data meets particular criteria. Logic Apps are stateful and run only in the cloud.</p><p> Event Grid is a serverless solution that directs and orchestrates events that can spark code or logic execution. Azure Event Grid serves as a fully-managed event routing service. It can raise events from almost any source (such as an IoT hub) and route them anywhere (such as Azure Functions). It is intended for reactive programming to discrete events, such as status changes. An event is the smallest amount of information that describes something that happened. It has information that is only relevant to that type of event. Event Grid offers durable delivery, meaning that if the endpoint does not acknowledge an event, it will retry.</p><p></p><br><p><strong></div>

Q: Recommendation for reliability, perf, operational excellence
- ans:
<div class="tab-content"><div class="tab-pane active" id="tabExplanation1452924"><p></p><p>Azure Advisor Score is a sub-feature of Azure Advisor. Dreamsuites can use the Azure Advisor Score to assess how well they are following the best practices defined by the Azure Advisor. Any problem area can be selected to see individual recommendations.</p><p>Dreamsuites can meet their needs using Azure Advisor. Azure Advisor examines resource configuration and usage and provides recommended solutions. Recommendations for cost, security, reliability (formerly High Availability), operational excellence, and performance are combined in a single dashboard.</p><p>Azure Monitor collects telemetry data from applications and services to identify how applications are performing. While useful, it does not contain the workload recommendations that Dreamsuites needs.</p><p>An Investigation Priority Score does not meet the needs of the scenario. This score is given by Cloud App Security to help investigate "risky" users.</p><p>Azure Secure Score does not directly meet all of Dreamsuites' needs. It is part of Azure Security Center and is an assessment of security issues at a glance. However, security recommendations are included as part of Azure Advisor.</p><p></p><br><p><strong></div>

Q: cloud feature for on demand provisions in minutes
Ans:
- Agility. react quickly, no manual intervention. IN MINUTE!
- Not elasticity. elasticity is done automatically. 
- Not scalability as up/down resources assigned to a workload. it doesnt have to be done automatically

Q: solution for dev and DevOps
- detect perf/analysis/track web app/web app perf and stability
Ans:
Azure Application Insights

<ul><li>Detect performance anomalies automatically. </li><li>Diagnose issues by using powerful analytics tools.</li><li>See what users can do with web applications.</li><li>Help continuously improve web applications' performance and stability.</li></ul>

Q: serverless/save cost/write less code
ans:
- Azure Functions

Q: SaaS/IaaS/PaaS/NaaS/DSaaS
ans:
- Software aaS. ready to use for all 
- AWS beanstalk is PaaS. u deploy!

Q: Azure App service/granular insight of perf monitoring
ans:

<p>You should choose Platform as a service (PaaS). PaaS creates a development environment that includes the operating systems and application services. A company can use PaaS as a development environment for a given application without having to maintain the deployment platform. With Azure, you can use App Service to get tools such as Application Insights to get a granular insight of performance monitoring.</p>

Q: US citizen access to system used to develop cloud sol
Ans:

<p>You should develop a cloud solution from the US branch office using Azure Government. Azure Government datacenters are completely isolated from public datacenters. Employees working in Azure Government are screened and have to be US citizens, including the technical support personnel provided to Azure Government customers. Microsoft ensures that a customer or contractor represents a government agency before they are given an Azure Government subscription. Azure Government has the same features and services as the public cloud with small differences. </p>


Q: Cost saving over years/TCO calculator


Q: SSO/ Active Directory
Ans:
- AD federated services
- Microsft Entra ID (Azure AD)
- Active Directory Domain Services
<p>Although Microsoft Entra ID supports using the OAuth 2.0 authentication protocol, it is not a requirement to provide single sign-on.</p>

Q: Azure AD/M$ Entra ID/ Access rules/ MFA

Q: At least 1 Node/Serverless/Stateless/Stateless or Stateful - matching compute services
![image](https://github.com/kcbear/AZ-exam/assets/26342445/124ec018-8945-48eb-9a6f-d1aaec7e43c1)
<p>Azure App Service creates, deploys, and scales web apps. Without managing infrastructure, you can easily create or host web apps, background jobs, mobile backends, and RESTful APIs in any programming language you choose. App Service supports Windows and Linux operating systems. Azure App Service is the HTTP/HTTPS protocol service that hosts web applications, REST APIs, and mobile backends. Azure App Service requires at least one none and runs stateless.</p>

<p>Azure Kubernetes Service (AKS) is not a serverless solution. It requires at least 3 nodes and can run stateless or stateful. It is an orchestration service that allows you to write less code. It is more complex and for more enterprise solutions. Also, Azure Kubernetes Service (AKS) for burstable scaling uses scaling on Azure Container Instances (ACI) because it is faster to scale compared with AKS nodes.</p>
<p>Azure Container Apps run in containers. These apps do not require a server since they run in containers and are stateless or stateful.</p>
<p>Azure Batch is used to create and manage large pools of virtual machines. Therefore, it is not serverless. Azure Batch is stateful.</p>

Q: Azure Data Box/ Windows virtual file server/ TB volume of data to import 

Ans:
<li>Onetime Migration – when you want to move a large amount of on-premises data to Azure. For example, migrating offline tape media to create an online media library, migrating your SQL Servers, VMs, and applications, and moving historical data for in-depth analysis and reporting using HDInsight.</li>

<p>Disaster Recovery, security requirements, and migrating back to on-premises or to another cloud service provider are not the scenarios that use Data Box to import data to Azure. These are useful when using Data Box to export data from Azure.</p>

Q: Azure Archive Storage/blob
- rehydration

Ans:


In Azure, a "blob" refers to a type of storage object used within Azure Blob Storage. Blob storage is a service for storing large amounts of unstructured data such as images, videos, documents, log files, backups, and more. It's designed to handle massive amounts of data and provide scalable, durable, and highly available storage.

<ul><li>The process of making archived blob data online and reusable is known as rehydration.</li><li>Data in an Archive blob cannot be copied to another Archive blob.</li><li>Deleting or rehydrating an Archive blob before 180 days invites an early deletion fee from Microsoft.</li></ul>

<p>Early deletion fees DO NOT apply when archived blob is copied to an online blob. Blobs in the archive tier should be stored for a minimum of 180 days. Deleting or rehydrating archived blobs before 180 days will INCUR early deletion fees.</p>

Q: Azure Trust Centre/ Azure Sentinel

Ans:
- Azure is K-ISMS certified
- Customer not GDPR-compliant up to 4% fined


Q: <p>You use Multi-Factor Authentication (MFA) Server on-premises to design a multi-factor authentication (MFA) for your Azure deployment.</p>

Ans:

<p>You should not use Multi-Factor Authentication (MFA) Server on-premises to design a multi-factor authentication (MFA) for your Azure deployment. 
You should use Azure Multi-Factor Authentication in the cloud instead. 

You can determine which of these two choices would be best by determining what objects that you want to secure, where your users are located, and what features of MFA that you want.</p>


Q: Azure architect define Azure resources/adhere compliance
- Az blueprint

Q: Analyzing Azure cost/reduce cost managing apps
- budget alert/Credit alert, enterprise agreement?

Ans:

<ul><li>Azure costs can be filtered by the tags assigned to resources and services.</li><li>Invoice Manager is a role available for Cost Management for customers with a Microsoft Customer Agreement.</li><li>AWS Cost and Usage report can be integrated with Azure Cost Management to analyze AWS costs on the Azure portal.</li></ul>

<ul><li>Owner – manage billing settings and access, view all costs, and manage cost configuration.</li><li>Contributor – manage billing settings except for access, view all costs, and manage cost configuration.</li><li>Reader – view billing settings, cost data, and cost configuration.</li><li>Invoice Manager – view and pay invoices, and view cost data and configuration</li><li>Azure subscription creator – create Azure subscriptions, view costs, and manage cost configuration</li></ul>
![image](https://github.com/kcbear/AZ-exam/assets/26342445/cdb882d4-6d0c-4c9e-a9b6-7260835661e4)

Q: Azure spot VM to reduce cost

Ans:
- can be evicted based on capacity or max price. Eviction policy
- Not offer same SLA or HA as regular VM
- not on B series/low-cost VM
- Eviction, Spot VM is not deleted by default but storage is deleted. Delete is configured via eviction policy. 

Q: public cloud characteristic

ans:

<ul><li>Public cloud – Each organization shares the cloud service provider’s infrastructure with the other companies that have subscribed to the cloud.</li><li>Private cloud – The organization deploys its own cloud infrastructure, usually behind a firewall.</li><li>Hybrid cloud – The organization’s deployment is split between resources deployed on the cloud service provider’s infrastructure and resources deployed in its own cloud infrastructure.</li><li>Community cloud – A group of related organizations share infrastructure provided by the cloud service provider for software and development tools that are designed to meet community needs.</li><li>SaaS (software as a service) – The cloud service provider hosts the applications on the cloud servers.</li><li>IaaS (infrastructure as a service) – The cloud service provider maintains all the hardware required for the cloud.</li><li>PaaS (platform as a service) – The organization hosts the deployment platform, including the operating system and application services.</li><li>NaaS (network as a service) – The cloud service provider provides network services over the Internet.</li><li>DSaaS (data science as a service) – The cloud service provider hosts analytics resources for data-driven applications</li></ul>

Q: increase/decrease as needed. **automatically** meet future needs. **from the most advantageous geo location**
- Elascity (vs Scalability, not auto)


Q: <p>You have an application that needs to persist data in a container.&nbsp;&nbsp;The container needs to run on several VMs with access to the same files.</p>
ans: 
- NO

<p>A SMB mount or named volume can have the container run on several VMs with access to the same files.</p>

Q: Identity mgmt/Azure AD B2C, reset password option
<p>You should create a sign-up or sign-in policy and a password reset policy. The sign-up or sign-in policy controls the consumer sign-up and sign-in experiences with a single policy. The sign-up or sign-in policy allows users to choose the right path for either sign-up or sign-in with identity provider credentials, depending on the context. This policy also describes the contents of tokens used for sign-ups or sign-ins from the application.</p>


Q: <p>You need to ensure that applications running on servers in Azure stay up and running. You need to choose a technology that will ensure Azure can replicate resources such as VM storage across different locations to reduce the downtime from power outages or natural disasters and prevent outages from planned Azure updates.</p> 
- Azure VM storage replication/ DR

Ans: 
- Region pairs (AZ is not. As widespread natural disasters. AZ is different data centre within the same region) 

Q: Mgmt Grp/Subscription/Resources Group/Resources
Ans:

<ul><li>Management Groups – this will enable you manage access, policy, and compliance for multiple subscriptions. Subscriptions that are part of a management group will automatically inherit the conditions applied to the management group.</li><li>Subscriptions – this groups together user accounts and resources. Each subscription has a limit or quota on the number of resources you can create and use.</li><li>Resource groups – these are containers which have all the Azure resources, such as web apps, databases, and storage accounts.</li><li>Resources – these are instances of services that you will create, such as virtual machines, storage, or SQL databases.</li></ul>

![image](https://github.com/kcbear/AZ-exam/assets/26342445/2cd66ee4-02ce-462f-ae66-c524651cdb19)


Q: <p>You need to install an Azure Data Box Edge device from Microsoft to ensure that data is transferred securely to the cloud after it is preprocessed by removing Personally Identifiable Information (PII).</p> 
- Azure Data Box Edge service/ preprocessed removing Personally Identifiable Information (PII)

Ans:

<ol><li>Create and configure the Data Box Edge resource</li><li>Install Azure Data Box Edge</li><li>Assign the IP address of 192.168.100.5/24 on the computer connect to the Azure Data Box Edge device</li><li>Activate the Azure Data Box Edge device</li><li>Add and connect to shares on your Data Box Edge device</li><li>Create an IoT Hub resource</li><li>Configure a compute role on your Azure Data Box Edge device</li></ol>
