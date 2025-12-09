*[[<- back | https://github.com/alefebre/Champlain-Tech-Journal/wiki/Landing-Page]]*

## Tools:
* [[Subnet Sheet]]
* [[Tool for Calculating subnets with address and CIDR | https://jodies.de/ipcalc]]
* [[Tool for Network IP Binary Conversion and Netmask Binary Conversion | https://docs.google.com/spreadsheets/d/1ZVt26xu6dloy3aRHL921ITEHbfgE2l3_An_YJeWnkfQ/edit?gid=0#gid=0]]
* [[How to set up router-on-a-stick for VLAN | https://www.cisco.com/en/US/docs/ios/lanswitch/configuration/guide/lsw_cfg_vlan_encap.html#wp1003419]]





## Notes: 
* Ginter should provide better instructions for his labs and make sure they work. Ginter needs to do better. **Bad Ginter.**
* ARP: or Address Resolution Protocol, translates a known IP address into its corresponding MAC (Media Access Control) address to enable communication within a local network. When a device needs to send data to an IP address on the same network, it broadcasts an ARP request asking, "Who has this IP address?". The device with the matching IP address responds with an ARP reply containing its MAC address, which the requesting device then stores in its ARP cache and uses to send the data.
* OSI Model Layers:
    1. Physical
    2. Data Link
    3. Network
    4. Transport
    5. Session
    6. Presentation
    7. Application
* Routers: Direct data packets between different networks by determining the most efficient path for them to travel and forwarding them to their destination.
* Hub: Connects multiple devices to a local area network (LAN) by repeating and broadcasting incoming data to all connected devices.
* Switch: Connects multiple wired devices, such as computers and servers, to form a local area network (LAN).
* When doing static routes in routers, the address is the target subnet's network address, and the next-hop is THE PORT THE ROUTER YOU'RE CONFIGURING IS CONNECTED TO.
* Configuring VLANs in Packet Tracer:
    * Creating VLANs: `Switch > Config > VLAN Database > enter number + name` Then assign a VLAN to a port.
* Devices on the same VLAN need to be on the same subnet. E.g., if a device on VLAN 10 has an IP on the net address 10.10.10.0, another device on VLAN 10 needs to be on the same Net address for them to communicate correctly. Here is a table with correct configuration:

Device Number | VLAN | Net Address
------ | ------ | ------
1 | 10 | 10.10.10.0
2 | 20 | 10.10.20.0
3 | 10 | 10.10.10.0
3 | 20 | 10.10.20.0


***
## Lab Summaries:
* **Lab 1-1: Network Connectivity testing:** We used various commands in Command Prompt to explore IPv4 addresses and network connections.
    * Commands Used:
        * `ipconfig`: Outputs network information about your system.
        * `ping`: Tests network connectivity to other systems in the Local Network.
        * `tracert`: Outputs the route (path) and transit delays of packets across an IP network. Useful tool for diagnosis in a network.
        * `nslookup`: Outputs the Domain Name System (DNS) to obtain domain name or IP address mapping.
* **Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices:** We used Cisco Packet Tracer to set up virtual network devices and connect them into one network so they could communicate. We verified they could communicate using the ping command.
* **Lab2-2: Observing LAN Activity:** We used the command prompt application and Wireshark to observe MAC addresses in LAN communication. We experimented with basic features of Wireshark and looked at ARP communication as well.
    * Wireshark tip: Using the display filter is really helpful. Use it.
    * Helpful commands:
        * `getmac /v`: gives a list of MAC addresses related to your device. More concise and legible than doing ipconfig /all.
* **Lab3-1: ARP Observation:** We explored how ARP is exchanged between hosts on a LAN, and the flow between ARP.
    * Wireshark display filters:
        * `arp`: filters by ARP only
        * `ip.addr: == [IPv4 address]`: filters by only exchanges with that IPv4 address.
        * `ip.addr: != [IPv4 address]`: filters by exchanges excluding that IPv4 address.
* **Lab3-2: Exploring Broadcast Domains:** We explored exchanging information, especially MAC addresses, between devices on a LAN. Very similar to lab 3-1.
* **Lab 4-1: Observing ARP in Packet Tracer:** We experimented with Cisco's Packet Tracer in order to become more familiar with the software.
    * Helpful command:
        * `enable`: in the switch CLI to enter admin mode.
* **Lab 4-2: Simple Routing Lab:** We observed packets crossing a router and the Layer 2 header changes resulting from that. We also examined default gateways in Cisco.
* **Lab 4-3: Simple 2-Network Packet Tracer Lab:** We observed and experimented with the role of a router in a network using Cisco's Packet Tracer. We used simulation mode to look at the exchange of packets for a web server.
    * Save router configs in cisco: `Config > Settings > Find NVRAM > Click Save`
* **Lab 5-1: Routing Lab:** We messed around with configuring networks and looked at how to examine packet transferring using sniffers. We observed layer 2 header changes as packets cross routers, and we experimented with default gateways.
* **Lab 6-2: Classful Subnetting:** This lab was somewhat of a culmination of everything we learned about Cisco Packet Tracer so far, as well as introducing RIP (Routing Information Protocol) to connect routers through serial connections. I learned a little bit more about CIDR and how you can use it to partition off different subnets. I actually had fun figuring out this lab.
* **Lab 7-1: VLSM:** This lab felt like a step up from Lab 6-2. It took everything that lab did and added more independence to how you set everything up. I learned that you have to add a RIP to the router for every subnet connected to it. This means that one router had 3 RIPs and the other had 2. This was definitely the biggest struggle for me this lab, but I was able to overcome it with a little bit of guidance. I also learned how to use Google Sheets for deliverable 1 of this lab, so that's pretty cool.
* **Lab 9-1: Packet Tracer: Static Routing:** We used static routes to set up communication between routers.
* **Lab 9-2: Packet Tracer: Static Routing, Part 2:** We configured routes and subnets using static routes. Please kill me.
    * WHEN USING STATIC ROUTES, THE ADDRESS IS THE SUBNET'S NETWORK ADDRESS AND THE NEXT-HOP IS THE ROUTER IT IS CONNECTED TO, WHETHER OR NOT THERE IS A SWITCH IN THE WAY.
* **Lab 10-1: Packet Tracer: RIP Lab:** We set up RIPv2 on routers and examined RIPv2 packets.
    * Setting up RIPv2:
        * Enable config mode: `config`
        * Enter router rip config mode: `router rip`
        * Specify RIP version: `version 2`
        * Specify the networks to connect to the router: `network x.x.x.0`
* **Lab 11-1: VLANs in Packet Tracer pt. 1:** We set up VLANs between switches to simplify connecting subnets and not have to use stupid RIP or static routing. I configured switches to support multiple VLANs and different access and trunk ports. VLANs are awesome.