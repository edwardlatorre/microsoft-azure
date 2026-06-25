# 6. Domain 2: Describe Azure Compute and Networking Services

**6.1 Learning Objectives**
* Azure offers various compute options, including virtual machines, to run applications using CPU, memory, and storage resources.
* There are multiple hosting options for applications, such as Azure App Service and containers, providing flexibility in deployment.
* Virtual networking in Azure enables secure and efficient communication between resources.
* Public and private endpoints define how resources are accessed within and outside the Azure network.

**6.2 Compare compute types**
* Compute in Azure refers to cloud services that use CPU and memory resources to run applications.
* Containers are lightweight, isolated virtual environments created from images that package everything an application needs, enabling quick and reliable deployment.
* **Azure Virtual Machines (VMs)** provide Infrastructure as a Service (IaaS), allowing you to run Windows or Linux VMs with customizable sizes and configurations.
**Azure Container Instances (ACI)** let you run containers directly without managing VMs, charging only for the compute resources used.
**Azure Functions** are event-driven microservices that run code in response to triggers, also billed based on compute consumption.

<image>

**6.3 Describe VM options**
* Azure VMs run Windows or Linux as guests on physical servers in Azure datacenters, and you are billed only when the VM is running.
* **Availability sets** use fault domains **(physical server racks)** and update domains **(reboot groups)** to ensure high availability and fault tolerance.
* **Virtual Machine Scale Sets (VMSS)** allow you to deploy and auto-scale identical VMs with built-in fault tolerance.
* **Azure Virtual Desktop** enables desktop virtualization, letting users run applications remotely with control over security and configuration.

**6.4 Describe resources required for virtual machines**
* When you create a virtual machine in Azure, several related resources are automatically created, including a virtual network, public IP address, network security group, virtual network interface, SSH key (for Linux), and the OS disk.
* All these resources are grouped into a single resource group, which simplifies management and allows you to delete all related resources in one step.
* This setup ensures the VM can connect to other resources and be accessed securely over the internet.

**6.5 Describe application hosting options**
* Azure App Service is a **PaaS** solution that simplifies creating and hosting web apps with built-in scaling and authentication features, reducing your management responsibilities.
* You can easily scale apps up (more powerful VMs) or out (more VM instances), including setting up automatic scaling based on metrics to handle changing demand.
* While App Service offers convenience and turnkey features, virtual machines provide the most flexibility but require you to manage installation, configuration, and security yourself.
* For containerized apps, Azure Kubernetes Service (AKS) offers powerful orchestration and scaling, making it suitable for complex container deployments.

**6.6 Describe virtual networking**
* Azure virtual networks let you configure cloud networking similarly to on-premises setups, using subnets to segment application tiers and control traffic flow for security.
* Virtual network peering connects multiple Azure virtual networks over Microsoft's private backbone, enabling secure, low-latency communication without internet exposure.
* **Azure DNS** simplifies managing domain name records for both public internet-facing zones and private virtual network zones.
* **Azure VPN Gateway** provides secure, encrypted connections between Azure networks and other networks or devices, with different types for various scenarios.
    -Secure connection connection between Azure VNets and other networks
    -Uses gateway subnet that run two or more VMs
    -Three Types:
        -VNet-to-VNet
        -Site-to-site
        -Point-to-site
* **Azure Express Route** offers high-speed, dedicated private connections to Azure, bypassing the internet for enhanced performance and security.
    - Connect Azure resources to on-premises networks
    - Up to 10 Gbps
    - Uses dedicated fiber
    - Connect directly using Microsoft Edge (MSEE) router
    - Usually connect via a third-party service provider

**6.7 Define public and private endpoints**
* **A Public Endpoint** is an IP address of a resource that can be accessed over the internet.
* **A private Endpoint** is an IP address accessible only within a private network.
* **A resource, such as a virtual machine,** can have both public and private endpoints simultaneously, allowing controlled access depending on the network context.