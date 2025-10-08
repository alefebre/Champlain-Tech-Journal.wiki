*[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/ITS-192%3A-Range-Ops-Internship]]*

# Hypervisor: 
### First and foremost, what is a hypervisor? 
A hypervisor is a software for hosting and managing Virtual Machines (VMs). They are also referred to as a Virtual Machine Monitor (VMM).
### What is Proxmox?
Proxmos is a server virtualization platform to manage virtual machines using a web-based interface.
### Why is it used? 
It is a web-based platform that allows for easy management of virtual environments.
### What are other options besides Proxmox? 
* Hyper-V
* XenServer
* VMware vSphere (ESXi)
### What do they all have in common?
They are all hypervisors that provide virtualization platforms, which allow you to operate VMs.

# Virtual Machines:
### What is a VM? 
Virtual machines are software that emulates physical computers.
### How are they created? 
Virtual machines are created using hypervisor software.
### What prerequisites are there to creating a VM?
To create a virtual machine, you need a host computer that has hardware that can support virtualization, a hypervisor software, an installation image for the OS you want, and enough RAM to run the VM.

# Virtualized networking: 
### How can we recreate physical networking within a hypervisor? 
Create an external virtual switch and bind it to a physical network adapter on the host machine, which allows VMs to join the physical network.
### What is a Linux bridge? 
A Software-based network switch designed to connect multiple network interfaces on a Linux system.
### What is a software-defined network in Proxmox? 
A method to create and manage virtual networks across the entire datacenter instead of configuring servers individually.
### What layers do each of these technologies operate at in the OSI model?
Layer 2, the data link layer.

# Datastores: 
### Why are datastores important for a hypervisor? 
They are the storage location for all virtual machine files, allowing the hypervisor to manage multiple VMs efficiently.
### What is LVM storage? 
Logical Volume Management: A Linux storage management technology to take storage devices and portray them as virtual storage.
### What is LVM-Thin storage? 
A storage technology that allows you to allocate storage space.
### What is ZFS? 
A file system designed to handle large amounts of data.
### How do different mediums of storage change how you interact with VMs and manage them in a virtualized environment?
Different storage mediums alter the performance, accessibility, and management within Virtual environments.

# Permissions in Proxmox: 
### How are permissions assigned in Proxmox? 
In the data center’s settings: Assign a role, which contains a set of permissions, to a user, group, or a token for the chosen object path.
### How granular do they get? 
Very. You can change permissions as specific as access to individual objects and actions
### Premade roles in Proxmox:
* Administrator: Grants full permissions to the user.
* PVEAdmin: Allows most tasks but excludes rights to modify system settings like PowerMgmt, Modify, or Realm.Allocate. 
* PVEVMAdmin: Provides full administrative control over virtual machines, including creation, modification, and deletion. 
* PVEDatastoreAdmin: Enables users to create and allocate backup space and templates. 
* PVEAuditor: Offers read-only access to the system, perfect for auditing purposes. 
* PVEUserAdmin: Allows for user administration tasks within Proxmox VE.

# Clusters: 
### How do Proxmox clusters function? 
They combine several servers for better availability and to centralize management.
### What is Corosync? 
A group communication system that provides the messaging and membership layer for clusters, so that servers can communicate and form a cluster group.
### What information is saved between clusters in separate cluster config files? 
Configurations for virtual machines and containers, storage settings, and cluster-wide settings like high availability and firewall rules.
### How are these cluster files stored and interacted with by each host?
They are stored using file systems that create virtualized storage pools, which allow hosts to access data as if it were local.

# Templates: 
### What are templates within Proxmox? What are they used for? 
Pre-configured VM images, which are used as blueprints to quickly deploy multiple instances.
### How do you create Templates?
Set up the VM how you want the template to be, then right-click it in Proxmox and select “More” > “Convert to Template”

# Clones: 
### What are clones in Proxmox? 
Copies of a virtual machine.
### What is the difference between linked clones and full clones? 
Full is standalone and uses separate disk space. Linked is dependent on the original’s disk space.
