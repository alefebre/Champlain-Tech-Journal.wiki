*[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/Landing-Page]]*

## Notes:
* CPU controls commands
    * Receives task, decodes task, then executes the task

* Hard Drives (HDD): Components used for long-term, non-volatile storage of data. Data is stored magnetically on spinning platters by a mechanical read/write head.
* Solid-State Drives (SSD): A Storage device that uses flash memory for faster speeds, better durability, and lower power usage than Hard Drives.
* Solid-State Hybrid Drive (SSHD): A hybrid storage device that combines an HDD with a NAND flash memory cache.
* Integrated Drive Electronics (IDE): aka Parallel Advanced Technology Attachment (PATA). An older interface standard for connecting storage devices to a computer's motherboard.
* Serial Advanced Technology Attachment (SATA): Standard interface for connecting storage devices.
* External SATA (eSATA): Extension of the SATA standard that allows SATA drives to be connected to other external devices.
* Installing and configuring devices with RAID: Connect the drives, then enter your system's BIOS/UEFI to enable RAID mode and set up the RAID array.
* Fixing Storage device problems:
    * Make sure cables are plugged in completely
    * Try different USB ports.
    * Restart the Computer.
    * Test the storage device with a different device.
* Keeping a Drive healthy: Make sure the device doesn’t overheat or get shocked, do regular software updates and drive health checks, and always keep enough free disk space. For HDDs, regularly defragment the drive and perform backups. Always use surge protectors.

* Dial-up Networking: Uses a modem and a telephone line to connect a computer to the Internet Service Provider (ISP) by dialing a specific number, converting digital data to analog signals for the phone line, and back to digital data at the ISP's end.
* Satellite Networking: Uses satellites to send and receive data.
* Cable Networking: Uses physical cables to connect network devices, creating a physical system for data transfer.
* Fiber Networking: Uses thin glass strands to transmit data as pulses of light.
* Wi-Fi Networking: enables devices to connect to the internet wirelessly using a router that translates data into radio signals.
* Cloud Computing: On-demand computing services like servers, storage, databases, networking, and software on the internet, so users can pay for what they use and scale their resources.
* Virtualization: Creating a simulated version of a computing resource from a single physical hardware system.

* System Utilities: Applications that allow users to do maintenance on their computer.
    * Search: Searching for files on the user’s computer.
    * File manager: Viewing and editing files.
    * Image Viewer: Viewing, printing, and modifying images.
    * Uninstaller: Removing downloaded apps.
    * Disk Cleanup: Cleaning up the disk to help performance.
    * Disk Defragmenter: Defragging the disk.
    * Backup and restore: making backups on external storage devices.
    * Firewall: monitors network traffic.

* CMC - Computer management console: Console that allows users to access several tools for computer management and administration. E.g., task scheduling, event scheduling, user management, etc.

* Windows Boot Process: 
    * Preboot: BIOS looks for an operating system
    * Windows Boot Manager (bootmgr.exe): executes winload.exe and loads Windows.
    * Windows Operating System Loader (winload.exe): loads drivers
    * Windows OS kernel (ntoskrnl.exe): Finishes operations and shows the login screen.

* Task Manager: lots of tools and information about applications. Can view and kill apps, see the usage of your CPU, GPU, RAM, etc., and more.



***

## Lab Summaries

* Lab 1: Data Types
    * Used converter tables to convert ASCII, EBCDIC, decimal, binary, and hexadecimal.
    * Tables used:
        `https://www.unit-conversion.info/texttools/ascii/`
        `https://www.rapidtables.com/convert/number/ascii-hex-bin-dec-converter.html`

* Assignment: Week 6 - PC Purchase
1. Briefly describe the activities you perform frequently on your computer that is important for having a fast and functional system.  The description should be relevant to respond below.

I don’t need a very fast and high-performance setup for gaming; I just need a reliable system for school work. Most of my work consists of using web browsers, so I don’t need top-of-the-line GPUs or CPUs. 

2. Complete the table below with your quote.

| Computer Component  | Quantity | Price | Rationale for Component |
| ----------- | ----------- | ----------- | ----------- |
| Intel Core i5-12400F 2.5 GHz 6-core Processor  | 1  | $116.00         | Good mid-range processor for its price. Doesn’t need to be too much because I’ll mostly be using browsers.    |
| Thermalright Peerless Assassin 120 SE 66.17 CFM CPU Cooler  | 1  | $34.90         | Cheap option for cooling, probably won’t need an exceptional cooling system for chrome tabs.    |
| MSI PRO B760-P WIFI DDR4 ATX LGA1700 Motherboard | 1  | $149.99         | Good budget motherboard, also at a pretty low price compared to its past prices.    |
| G.Skill Ripjaws V 32 GB (2 x 16 GB) DDR4-3200 CL16 Memory  | 1  | $84.99         | Wanted 32GB of RAM because Chrome is a resource hog, and I need lots of tabs sometimes.    |
| Samsung 990 Pro 1 TB M.2-2280 PCLe 4.0 X4 NVME Solid State Drive  | 1  | $89.99         | 1TB of storage felt like enough, especially because I store most of my academic work in Google Drive rather than on my device.    |
| MSI GeForce RTX 3060 Ventus 2X 12G GeForce RTX 3060 12GB 12 GB Video Card  | 1  | $279.97         | Went for a cheap graphics card because I probably won’t do much gaming on a school PC.    |
| Phanteks XT PRO ATX Mid Tower Case  | 1  | $58.98         | Cheap case. No need for a fancier one when this works.    |
| Corsair RM850e (2025) 850 W Fully modular ATX Power Supply  | 1  | $114.95         | Plenty of power for the components I have while still being on the cheap end.    |
| Total Cost      |                       |            $929.77       |                      |   


* Lab 9a: made a little information extraction tool. Can be found under the "main" branch or [[here | https://github.com/alefebre/Champlain-Tech-Journal/blob/main/forensics_extractor.bat]]