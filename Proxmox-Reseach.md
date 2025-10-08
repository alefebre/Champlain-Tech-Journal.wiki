[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/ITS-192%3A-Range-Ops-Internship]]

# What distro of Linux is Proxmox built on? 

Proxmox is built on Debian GNU/Linux, a free, open source OS. It is often used by software and hardware developers because it runs on a wide variety of devices. It is maintained by an all-volunteer staff; more than a thousand developers work on Debian in their spare time, and most of them have never met in person. It’s named after the creator and his wife, Ian and Debra Murdock. Despite what maverickws says on the Proxmox forum, several major companies use Debian, including Google, Microsoft, IBM, Cisco, and HP, as well as several government organizations.

Sources:
* https://www.debian.org/intro/people 
* https://www.debian.org/intro/why_debian 
* https://www.debian.org/intro/philosophy 
* https://www.debian.org/intro/free 
* https://forum.proxmox.com/threads/why-debian.71047/ 
* https://www.debian.org/partners/
* https://www.debian.org/users/#com 
* [[https://en.wikipedia.org/wiki/Debian# | https://en.wikipedia.org/wiki/Debian#:~:text=On%20December%202%2C%202015%2C%20Microsoft,Debian%20virtual%20machine%20within%20Windows]]
* [[https://en.wikipedia.org/wiki/GLinux# | https://en.wikipedia.org/wiki/GLinux#:~:text=gLinux%20is%20a%20Debian%20Testing,Ubuntu%2Dbased%20distribution%2C%20Goobuntu]]



# How are system services managed/tracked/interacted with in Proxmox? What commands could you run to display running system services?

System services are managed by Proxmox’s management interface, which allows you to manage your cluster from any node. You can control all functions and access the history and logs of each node. There is also a CLI available for users who are comfortable with that sort of interface. 
		This command lists all running system services:

        systemctl list-units --type=service --state=running





# What are Proxmox-specific services that come "out of the box" on a new Proxmox install? List the default services for Proxmox and provide an explanation of their functionalities. (By default, services I mean things like pveproxy and similar technologies.) 

* pve-manager: Web-based GUI allowing users to manage their VMs, containers, storage, networking, and clusters from a web browser.
* pve-cluster: The service that handles cluster communication and data synchronization between Proxmox nodes.
* pve-ha-crm and pve-ha-lrm: Manage high availability features to ensure that VMs and containers can auto-restart on different nodes.
* pveproxy and pve-firewall: Manage network traffic and provide built-in security.



# Within the Corosync service, what main file allows you to edit cluster configurations? What is quorum? How does quorum determine how you work with your Proxmox cluster environment? 

The file /etc/corosync/corosync.conf allows you to edit cluster configurations, but directly editing this file can lead to issues with inconsistency, so you should instead edit the config through a CLI.

The definition of quorum is “the minimum number of members of an assembly or society that must be present at any of its meetings to make the proceedings of that meeting valid” (Oxford Languages). Within this context, quorum is the minimum number of votes (from online nodes) required for the cluster to make decisions and perform operations.

Quorum ensures cluster stability by requiring a majority of "votes" to perform operations, preventing "split-brain" scenarios where nodes conflict, which can corrupt data. (https://www.youtube.com/watch?v=VpJ7V9eNDyQ&t=112s 1:52)
