# 7. Domain 2: Describe Azure Storage Services

**7.1 Learning Objectives**
* Azure offers various storage options including blob storage, Azure Files, and Azure Disks, each suited for different data needs.
* Choosing the right storage tier helps manage costs effectively by aligning performance and access requirements.
* Storage redundancy options ensure your data remains highly available and protected against failures.
* Different types of storage accounts provide flexibility depending on your use case.
* There are multiple methods to move files into Azure storage, from command-line tools to drag-and-drop, plus options for migrating large data volumes.

**7.2 Compare Azure storage services**
* Azure provides different storage options like blob storage for unstructured files, Azure Disks for virtual machine disks, and Azure Files for SMB-based file shares.
    - Blob Storage
        - Unstructured blob
        - Stored in container
        - Types:
            - Block blobs
            - Append blobs
            - Page blobs
        - Azure Disks
            - Store disks used in Azure VMs
            - HDD or SSD
            - Persists storage for VMs
        - Azure Files
            - SMB-based file storage
            - Provides dusk space in the cloud
            - Sync locally with Azure file Sync
* Choosing the right storage tier helps manage costs by balancing performance and access needs.
* Storage redundancy options ensure your data stays available and protected against failures.
* There are various storage account types and multiple ways to move or migrate files into Azure storage.

**7.3 Describe storage tiers**
* Azure Blob Storage Tiers: 
    - Hot - Often used data 
    - Cool - Data stored for longer periods with a minimum 30-day retention
    - Archive - Long-term storage with a minimum 180-day retention
* Storage costs decrease from hot to archive, but access costs increase, so choosing the right tier helps balance cost and performance.
* To access data in the archive tier, you must first move (hydrate) it to the hot or cool tier, which can take up to 15 hours.

**7.4 Describe redundancy options**
* Azure offers several redundancy options to ensure high availability: 
    - Locally-Redundant Storage (LRS)
    - Zone-Redundant Storage (ZRS)
    - Geo-Redundant Storage (GRS)
    - Geo-Zone-Redundant Storage (GZRS).
* LRS stores three copies of data in the same data center, offering basic fault tolerance but limited durability.
* ZRS improves durability by storing copies across multiple availability zones within the same region.
* For disaster recovery, GRS and GZRS replicate data to a secondary region far from the primary, enhancing protection against large-scale failures.

**7.5 Describe storage account options**
* Azure storage objects are stored in storage accounts within your subscription, with several types available.
* **The standard general-purpose v2** storage account is recommended for most uses and supports blob, file, queue, and table storage with all redundancy options.
* **Premium** storage accounts include **block blobs, file shares, and page blobs,** offering higher performance using solid state drives (SSDs).
* Premium accounts support specific redundancy options like Locally-Redundant Storage (LRS) and Zone-Redundant Storage (ZRS) for durability.

**7.6 Identify options for moving files**
* **AzCopy** is a powerful command-line tool for copying files and blobs to and from Azure Storage, supporting scripting for automation.
    - Copy blobs and files to and from Azure Storage
    - Can copy entire directories
  **  - Can be scripted
* **Azure Storage Explorer** provides a user-friendly, cross-platform interface to manage storage accounts, create containers, upload files, change access tiers, and generate secure shared access signatures (SAS tokens) for controlled data access.
    - WIndows. macOS, Linux
    - Copy to and from containers
    - Generate SAS tokens
    - Change storage tiers
    - Create and manage containers
* **Azure File Sync** enables syncing Azure Files with on-premises servers to speed up access without transferring data over the internet.
    - Sync Azure Files to on-premises
    - Install in-premises
    - Speeds access to Azure Files data

**7.7 Describe migration options**
* **Azure Migrate** helps discover, assess, and automate migration of servers, databases, and web apps from on-premises or other clouds to Azure, using an appliance that collects performance data.
    - Migrates servers, databases, web apps, etc.
    - Can migrate from on-premises or another cloud provider
    - Steps to migrate:
        - Discover (takes about an hour or more)
        - Assess
        - Migrate
* For massive data transfers (hundreds of terabytes), **Azure Data Box** offers secure physical devices to copy data offline and ship it to Microsoft for import into Azure storage.
    - Migrate massive data
    - Three offerings:
        - Data Box Disk (up to 5 SSDs, ~7TB each)
        - Data Box (rugged appliance with 80TB)
        - Data Box Heavy (large device with up to 1PB capacity).
* All Data Box devices use strong encryption and tamper-resistant features to protect data during transfer.