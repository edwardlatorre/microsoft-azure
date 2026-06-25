# 5. Domain 2: Describe the Core Architectural Components of Azure

**5.1 Learning Objectives**
* Azure's architecture includes regions, region pairs, and sovereign regions, which help ensure high availability and compliance.
* Availability zones provide additional resilience by distributing resources across separate physical locations within a region.
* Azure data centers host the infrastructure, and within Azure, resources are organized into resource groups for management.
* Management groups offer a higher level of organization beyond resource groups, helping to manage multiple subscriptions and resources efficiently.

**5.2 Define Azure regions, region pairs, and sovereign regions**
* Azure is organized into geographies, regions, and region pairs to ensure compliance with regulations and provide disaster recovery through automatic failover between paired regions.
* Sovereign regions like Azure Government, Azure Germany, and Azure China have specialized compliance and data residency controls to meet specific regulatory requirements.
* Region pairs are geographically separated to enhance resilience, and updates to Azure services are rolled out to one region at a time within a pair to maintain availability.

**5.3 Explain availability zones**
* **Availability Zones** are separate physical locations within an Azure region **designed to protect applications from data center failures.**
* To benefit from Availability Zones, resources must be deployed across **multiple zones**; this deployment differs for zonal services (like virtual machines) and zone redundant services (like Azure storage).
* Availability Zones enhance fault tolerance **within a region** but are not a substitute for disaster recovery, which requires replication across different regions.

**5.4 Describe Azure datacenters**
* An Azure datacenter is a physical building within a region, **containing hardware like servers and network equipment.**
* Each datacenter is isolated with its own **power supply, network infrastructure, and climate control** to ensure fault tolerance.
* This isolation means **datacenters do not rely on each other for power or network,** supporting Azure's reliability and predictability.

**5.5 Describe Azure resources and resource groups**
* An **Azure resource** is any entity you create in Azure, like a **web app, virtual machine, or database.**
* Resources are organized into resource groups, which **act as logical containers to help manage and control costs.**
* Resource groups make it easy to delete multiple resources at once and **improve billing clarity through tagging.**
* They also **support redeployment of resources using ARM templates,** simplifying management and scalability.

**5.6 Describe management groups**
* Management groups allow you to organize multiple Azure subscriptions, providing a higher-level structure beyond resource groups.
* Only Azure subscriptions or other management groups can be placed inside a management group.
* This hierarchical organization helps manage resources efficiently across departments or teams, as shown in the example with sales, IT, and training groups.

<image>
