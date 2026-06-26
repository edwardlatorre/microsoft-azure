13. Domain 3: Describe Monitoring Tools

**13.1 Learning objectives**
* Monitoring your Azure deployments proactively helps prevent availability issues.
* Azure Advisor provides recommendations to fix problems before they impact your resources.
* Azure Monitor offers extensive tools for real-time and historical analysis of virtual machines and web apps, helping you stay informed about the health and performance of your Azure resources.

**13.2 Describe Azure Advisor**
* **Azure Advisor** helps ensure high availability and efficiency of your Azure resources by identifying and recommending fixes for potential problems.
* Some issues can be fixed automatically with a "fix it" button, while others require manual remediation steps provided by Azure Advisor.
* You can track your advisor score over time to see how well your resources are configured and identify areas for improvement, especially in security.

**13.3 Describe Azure Service Health**
* **Azure Service Health** provides real-time information about Azure service incidents and planned maintenance that could impact your resources, scoped to the regions where your resources are deployed.
    - Information on Azure service incidents
    - Information is scoped to where you have resources
    - Provides info on planned maintenance events that may impact you
* It offers detailed incident summaries, affected regions, and root cause analyses that are updated as investigations progress.
* You can share incident details via links or track issues on mobile devices, helping you stay informed and communicate effectively about service impacts.

**13.4 Describe Azure Monitor**
* **Azure Monitor** enables real-time and historical monitoring of Azure resources such as virtual machines and web apps, helping you proactively maintain resource health.
    - Metrics for VMs and web apps
* **Application Insights**, an extension of Azure Monitor, provides automatic instrumentation for web apps and virtual machines, including on-premises workloads.
* **Log Analytics** offers powerful data analysis using Kusto Query Language (KQL) to build detailed performance views.
* You can **customize metric views**, visualize data in various chart types, and save these views to dashboards for easy ongoing monitoring.


**13.5 Thought experiment: Three ps; pricing, performance, and protection**
* Use the Azure Pricing Calculator to estimate and share expected costs of Azure services before deployment.
* Apply 'Do Not Delete' locks on resources to prevent accidental deletion, which works independently of role-based access control.
* Deploy applications consistently across multiple regions using Azure Resource Manager (ARM) templates.
* Monitor application performance and health with Azure Monitor and Application Insights, setting up alerts to notify the right people if issues arise.