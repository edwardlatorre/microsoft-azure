# 8. Domain 2: Describe Azure Identity, Access and Security

**8.1 Learning Objectives**

**8.2  Describe directory services in Azure**
* **Azure Active Directory (Azure AD)** is a cloud-based identity service that handles authentication (verifying who is accessing) and authorization (what they can do).
    - Identity service in Azure
    - Authenticates and authorizes
    - Controls access
    - Service principle - AAD application
    - Managed identity - Azure resources

* Azure AD supports users, external collaborators, service principals (applications), and managed identities for Azure resources, enabling secure access across Azure, on-premises, and third-party services like AWS.
* You can centrally manage access permissions, making it easy to grant or revoke access across multiple services.
* Azure AD differs from Windows Active Directory; for legacy needs, **Azure AD Domain Services** provides cloud-based Windows AD functgitionality.
    - Cloud-based Windows Active Directory
    - Uses **managed domains and replica sets**
    - Why?
            - No support for modern auth methods
            - Integrate Azure resources with on-premises AD
            - Lift and shift apps that rely on Windows AD DS

**8.3 Describe authentication methods in Azure**
* **Single Sign-On (SSO):** Allows users to authenticate once using their OS login credentials and access Azure resources seamlessly. It uses password hash synchronization or pass-through authentication to verify users.
    - Authenticate using credentials used with OS
    - Azure AD Connect allows SSO to on-premises
    - Uses two methods:
        - Password hash synchronization
        - Pass through authentication
* **Multi-Factor Authentication (MFA):** Enhances security by requiring two factors—something you know (password) and something you have (like a mobile device). 
    - **Azure MFA** is available with Azure AD Premium plans.
    - Enabled in the All Users blade if your directory
    - Enabled per user
    - Can be configured for guests  using a conditional access policy
* **Passwordless Authentication:** Replaces passwords with secure methods like FIDO2 (Fast Identity Online 2) security keys, Microsoft Authenticator app, or biometrics (Windows Hello). This method improves security by eliminating password vulnerabilities.
    - FIDO2 security key
    - Microsoft Authenticator app
    - Text message authentication
    - Temporary Access Pass (TAP)
    - Windows Hello for Business

**8.4 Describe Azure AD Conditional Access**
* **Conditional Access Policies** use signals such as user identity, device type, location, and application to decide how to grant or restrict access to resources.
* These policies can enforce security measures like blocking access, requiring multi-factor authentication, or limiting access to specific devices or applications.
* Conditional Access adds an important security layer, especially in environments where employees use personal devices to access sensitive data, helping protect cloud resources effectively.

**8.5 Describe Azure Role-Based Access Control (RBAC)**
* **RBAC Components:** Authorizes users based on their role. Access is controlled using three elements:
    - Security principals (users, groups, apps, or managed identities)
    - Role (permissions grouped into roles)
    - Scope (where the RBAC role assignment applies).
* **Role Assignment and Scope:** Roles can be assigned at different levels like resource groups or individual resources, and RBAC rules are additive, meaning broader permissions override more restrictive ones at lower scopes.
* **Managing Access:** You can assign roles to users through the Azure portal to grant specific permissions, and you can also remove access when needed.

**Note:** RBAC can be managed through **Access Control (IAM)** in the Azure Portal.
1. Navigate to Access Control (IAM).
2. Click + Add and select Add role assignment.
3. Choose the appropriate role and click Next.
4. Select the member(s) to assign the role to and complete the assignment.

To remove access, go to **Role Assignments** and delete the relevant role assignment. This will revoke the assigned role from the user.

**8.6 Describe Zero-Trust and defense in depth**
* **Zero Trust** assumes every access or action could be a security breach, so it enforces strict access controls like multifactor authentication and conditional access policies, granting users only the minimum access they need.
    - Assumes breach
    - Network endpoints, data, apps, infrastructure, and network
    - Includes:
        - Use MFA
        - Use Conditional Access
* Defense in Depth is a layered security approach, like a medieval castle with walls, moats, and archers, providing multiple layers of protection to defend against attacks.
* Both concepts work together to strengthen security by minimizing risks and protecting resources at multiple levels, which is essential knowledge for anyone moving into cybersecurity.

**8.7 Describe Microsoft Defender for Cloud**
* It protects **Azure resources, on-premises systems, and other cloud** environments by continuously monitoring security posture and detecting vulnerabilities.
    - Security
    - Regulatory compliance
    - Workload protection
* Defender for Cloud helps with regulatory compliance, supporting standards like HIPAA and GDPR.
* Constantly monitors and assesses - It offers real-time alerts and proactive guidance to address security issues before they become serious problems, ensuring your environment stays secure.

**8.8 Thought experiment: Simple to complex: Considering multiple requirements**
* **Fault Tolerance with Availability Sets:** Deploying virtual machines in availability sets protects applications from hardware failures and ensures availability during maintenance by using fault domains and update domains.
* **Secure Storage and Access:** Azure Blob storage offers different tiers (hot and archive) to balance cost and access needs. For security, passwordless authentication with the Microsoft Authenticator app and biometrics enhances protection, especially for mobile users.
* **Disaster Recovery with Region Pairs:** Deploying applications across multiple Azure regions using region pairs safeguards against data center outages and natural disasters, ensuring high availability.