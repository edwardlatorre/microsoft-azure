# 11. Domain 3: Describe Features and Tools for Governance and Compliance

**11.1 Learning objectives**
* Azure Blueprints help ensure that deployments are predictable and comply with your company's policies.
* Policies can be enforced automatically in Azure, reducing manual effort and minimizing errors.
* You can protect Azure resources from being changed or deleted by using resource locks.

**11.2 Describe Azure blueprints**
* **Azure Blueprints** enable you to deploy resources consistently and reliably across multiple locations by reusing configurations, policies, and governance settings.
* Blueprints can include various **artifacts** such as resource groups, ARM templates, policy assignments, and role-based access control assignments.
    - Saved in subscription or management group
* The workflow involves creating a blueprint, publishing it to a subscription or management group, and then assigning it to deploy all included resources automatically.
    - Create, publish, assign

**11.3 Describe Azure policy**
* **Azure Policy** helps enforce governance by defining rules that control how Azure resources are created and managed.
    - Define and enforce rules for resource creation and management
* **Policies** can enforce requirements like resource size, location, or dependencies between resource types.
    - Use **policies** to define rules
* There are six policy effects: 
    - Append (adds properties)
    - Audit (logs warnings)
    - AuditIfNotExists (checks for required resources)
    - Deploy if not exists (automatically deploys required resources)
    - Deny (blocks operations)
    - Disabled (policy inactive)

**11.4 Describe resource locks**
* Resource locks prevent accidental deletion or modification of Azure resources by applying restrictions that affect all users.
* There are two types of locks: read-only (prevents any changes including deletion) and delete lock (prevents deletion but allows changes).
* Locks add an extra layer of protection beyond role-based access control (RBAC), as users with limited roles cannot remove locks.