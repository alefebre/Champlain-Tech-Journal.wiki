## Glossary:
* 

***

## Notes:
* 6 Cybersecurity "Concepts"
    * CIA: Confidentiality, Integrity, and Availability triad
        * Ensure: Only those who should have access to data do, the data has not been changed, and the data is accessible when needed.
    * Think like an Adversary
        * Consider and anticipate the potential actions of a malicious force.
    * Defense in Depth
        * Multiple Layers of security in case the first ones fail.
    * Keep it simple
        * Minimize complexity where it isn't needed.

* Threats
    * Intentional, Unintentional, Acts of Nature, Environmental
    * Anything that could exploit a vulnerability and obtain, damage, or destroy an asset.
    * Threats REQUIRE vulnerabilities.
    * Not all threats have malicious intent.
    * Could be: Natural events, environmental events, unintentional events, human error, intentional/malicious acts.
* Attackers
    * Theft, Disclosure, Disruption, Destruction, Subversion
    * Any kind of malicious activity that attempts to collect, disrupt, deny, degrade, or destroy information system resources or the information itself.
    * Could be: Motivated by theft, disclosure, disruption, destruction, subversion, or just curiosity, from inside or outside an organization.
* Vulnerabilities
    * Weaknesses or Flaws
    * Could be: Human, physical, network, hardware, software.
    * A weakness in an information system, system security procedures, internal controls, or implementation that could be exploited or triggered by a threat source.
* Systems are only as secure as their weakest link.
* Sending a packet:
    * Look up Recipient Address
        * Domain Name System (DNS)
        * Convert hostname to IP address
    * Add headers to data
        * Put bits to header with recipient/sender IP address
    * Send packet to Network Interface Controller (NIC)
    * Transmits onto network 
        * Sent to local router (aka default gateway)
    * Router sends packet to next router
    * How does the router know where to send the packet next? 
        * Routing table of IP networks
    * Ends at local router of recipient
    * Router and switches send to recipient 
        * Uses Host part of IP address and Mac Address


***

## Interesting Websites:
* [OSINT Framework](https://osintframework.com/):    (Open Source Intelligence) For information on public, open-source places that could be used for causing potential harm.
* [Have I been pwned](https://haveibeenpwned.com/):    Check if your email has been in a data breach.
* [Have I been pwned (password)](https://haveibeenpwned.com/Passwords):    Check if your password as been in a date breach.
* [Password Security](https://www.security.org/how-secure-is-my-password/):    Check the security of your password.
* [Spokeo](https://www.spokeo.com/):    Look up personal information of anyone.