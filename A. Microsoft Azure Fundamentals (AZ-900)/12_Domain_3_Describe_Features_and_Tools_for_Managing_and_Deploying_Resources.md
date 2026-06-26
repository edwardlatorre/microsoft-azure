# 12. Domain 3: Describe Features and Tools for Managing and Deploying Resources

**12.1 Learning objectives**
* The Azure portal can be customized with dashboards to display only the information you want.
* Command-line tools allow you to create and manage Azure resources from any device, including smartphones and tablets.
* Azure management extends beyond the cloud to on-premises environments and other clouds.
* Azure Resource Manager (ARM) ensures consistent and predictable deployments using templates.

**12.2 Describe the Azure portal**
* **The Azure portal** is a customizable, web-based interface for managing Azure resources, allowing you to personalize views with favorites, themes, and menu settings.
* **Dashboards** let you create tailored views with real-time data and metrics, which are saved to your Azure subscription and accessible from any device.
* This customization helps you efficiently monitor and manage resources, making it easier to focus on what matters most in your cloud environment.

**12.3 Describe command-line tools**
* **Azure PowerShell and Azure CLI** are multi-platform command-line tools for managing Azure resources, with PowerShell favored by those familiar with it and CLI preferred by Linux/macOS users.
    - Command-line tools for creating and managing resources
    - Multi-platform:
        - Windows
        - Linux
        - macOS
* Both tools support scripting, enabling automation of complex deployments and management tasks.
* **Azure Cloud Shell** integrates these tools into the Azure portal and documentation, accessible from any device including mobile, and stores session data in Azure storage for consistent access.
    - Integrated into portal and documentation
    - Available on multiple platforms
    - Available in Azure mobile app

**12.4 Describe Azure arc**
* Azure Arc extends Azure management and governance capabilities to resources outside of Azure, including on-premises servers and other cloud providers.
    - Extend management and governance to resources outside of Azure
* It enables management of hybrid machines by installing the Azure connected machine agent, allowing these machines to be treated as Azure resources.
    - Arc enabled servers
* Azure Arc supports Kubernetes clusters and can run Azure data services and application services on-premises or in other clouds.
    - Arc enabled Kubernetes
        - Arc-enabled data services
        - Azure application services

**12.5 Describe Azure Resource Manager (ARM)**
* **Azure Resource Manager (ARM)** is a system for creating and managing Azure resources that ensures deployments are predictable and repeatable using a declarative approach.
    - System for creating and managing resources
    - Enables predictability and repeatanility
    - Declarative syntax
    - Uses ARM templates
* **ARM templates** are JSON files that define what resources to deploy and how, allowing automation and consistency in resource management.
* Templates include parameters to customize deployments, making them reusable for different scenarios.Y
* ou can view and export ARM templates from the Azure portal, but most users create custom templates tailored to their specific needs.