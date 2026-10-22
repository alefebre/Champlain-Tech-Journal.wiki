*[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/Landing-Page]]*

*[[CLI Command Toolkit]]*

## Notes

* There can be more than one administrator account on a system: be careful. E.g, could have a system admin and a local admin or something, and you could mess stuff up.

### DNS Record Types
* A - Address record used to resolve a name to an IPv4 address.
* CNAME - Canonical Name record used to alias one name to another.
* AAAA - Address record used to resolve a name to an IPv6 address.
* PTR - Pointer Record used to resolve an IPv4 address to a name.
* MX - Mail exchange used to identify the email servers for a domain.
* SRV - Service locator used to locate services such as SIP servers, Conference servers, or other services.

### Disabling SSH Root Login in Rocky
* MAKE SURE YOU HAVE AN ADMIN USER.
* Edit the SSH Root login config with `vi /etc/ssh/sshd_config.d/01-permitrootlogin.conf`
   * Change `PermitRootLogin yes` to `PermitRootLogin no`
   * Write-quit the changes.
* Restart SSH with `systemctl restart sshd`
* Should be done; check with `sshd -T | grep -i permitrootlogin`
   * Should return `PermitRootLogin no`


***

## Lab Entries
### Lab Server Core & Remote Administrator Tools
* Creating a S: drive to the \\fs01-ari\sales share for the users in the Sales-Users group.
   * Create a GPO for the Sales-Users group.
   * Edit GPO:
      * Navigate to User Config > Preferences > Windows Settings > Drive Maps.
      * New Mapped Drive
         * Fill in the information and make sure the location is correct (Mine was misspelled, and it caused 45 minutes of headaches).


### Lab 05
* VM ad01
   * Creating an organizational unit (OU) structure.
      * Made an OU for the entire domain and child OUs for the domain's accounts, computers, and groups.
         * Created users named "Alice," "Bob," and "Charlie."
         * Added WKS01 to the computers OU.
         * Created a global security group for users Alice and Bob.
   * Creating a group policy object (GPO).
      * Defined who the policy applies to:
         * Added the global security group to the security filtering.
         * Added domain computers to the security filtering, ensuring they aren't altered by group policy.
      * Nuked the recycle bin. I prefer composting anyway.
   * Created another GPO in the Computers OU for disabling last user name display.
* Lab 05 Domain Diagram:

![Domain Diagram Image](https://github.com/alefebre/Champlain-Tech-Journal/blob/main/SYS-255%20Lab05%20Diagram.png)

### Lab 04
* VM ad01
   * Set up SSH on VM dhcp01
      * Installed DHCP Services.
      * Made a backup and changed /etc/dhcp/dhcpd.conf to include network information.
      * Started and enabled DHCPD
      * Added DHCP to the firewall.
      * Configured the DHCP lease time to default to 1 hour and max at 4 hours.
* VM wks01
   * Reconfigured network settings to use dynamic instead of static addresses.


### Lab 03
* VM dhcp01
   * Configured dhcp01 to be on the network using nmtui.
      * Assigned IP, gateway, DNS, and search domain.
   * Assigned hostname and created named user "ari," and added ari to the wheel group.
* VM ad01
   * Added A and PTR records for dhcp01 to the DNS configuration.
   * Remotely accessed dhcp01 using SSH.


### Lab 02
* VM ad01
   * Assigned a password to the admin account.
   * Assigned IPv4 Properties to connect to the LAN.
   * Installed AD DS.
      * Promoted the server to be the domain controller.
      * Created the forest ari.local and assigned a DSRM password.
      * Made a forward and reverse lookup zone. Created PTR records.
      * Made 2 domain users, one admin and one non-privileged account. These can be logged into on any workstation on the domain.
* VM wks01
   * Changed the VM's DNS server address to ad01's DNS address (so that wks01 can join the domain).
   * Changed the VM's system properties so that it was a member of the "Ari" domain. I like things being in my domain. Makes me feel like a king. Or maybe even an emperor. Emperor Ari sounds cool.


### Lab 01
* VM fw01
   * Setting up and assigning interfaces:
      * Assigned WAN and LAN to network interfaces. Assigned WAN to net0 and LAN to net1.
      * Turned on VM
      * In the console, selected option _1) Assign Interfaces_.
      * Assigned WAN to vtnet0 and LAN to vtnet1, which lines up with the Network interfaces.
   * Setting interface IP address.
      * WAN Interface:
         * Went through the steps and assigned 10.0.17.101 (My personal WAN) to the interface.
      * LAN Interface: 
         * Went through the steps and assigned 10.0.5.2 to the interface.
* VM wks01
   * Assigned the password for the admin account.
   * Assigned the IPv4 properties that the lab told me to assign.
* fw01 GUI configuration
   * I changed the defaults to what the lab instructions told me to and set any password to Champlain26.
* Deliverables
   * I was unable to ping google.com for deliverable 2.
      * A few days later, I tried again, expecting it to fail again, and it worked for some reason?? I don't even know leave me be.