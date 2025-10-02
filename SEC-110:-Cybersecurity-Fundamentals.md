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
    * Authentication
        * Verifying that users are who they claim to be.
    * Non-repudiation
        * "Ensure that user performed activity by proof that they cannot deny."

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

* There are 3 components to a computer's network address:
    1. Network ID
        * Zip code
        * Beginning of address
        * Anywhere from 8 to 30 bits
    2. Host ID (Node ID)
        * Street address
        * Whatever is left over from NET ID
    3. MAC Address
        * Unique to every network adapter
        * Like a street address
    * Subnet Mask:
        * Defines how many bits are in the NET ID
    * e.g.:
        * Binary IP address:
            * 10000001101010100001001011011100
        * Translated to dotted decimal:
            * 129.170.18.220
        * Subnet Mask is /24
            * First 24 bits are network ID
        * NET ID: 129.170.18
        * Host ID: 220

* OSI Model:
    * A conceptual framework to standardize how network systems communicate.
    * Layers: 
    1. Physical Layer
        * Wires and signals: carries data
    2. Data Link Layer
        * Getting data across the wires: MAC addresses
    3. Network Layer
        * Finding the best route: IP addresses and routers
    4. Transport Layer
        * Keeping data in order: TCP and UDP
    5. Session Layer
        * Managing connections: keeping you connected
    6. Presentation Layer
        * Translation Data: convert data into a format your device understands
    7. Application Layer
        * What you see and use

* Multi-factor Authentication
    * A security method where you require users to provide multiple forms of ID to verify their identity.
    * Usually uses 2 out of 3: 
        * What you know: Username, password, pin, security question, etc.
        * Physical: Key card, USB, smartphone, email address, etc.
        * Biometric: Fingerprint, facial recognition, voice recognition, retina scan, etc.

* Encryption
    * Converting information or data into code to protect it.
    * 2 Basic Methods:
        * Symmetric: One session key.
        * Asymmetric: Two session keys.
    * Data at rest is encrypted.
        * Can be whole disk, volume, or file encryption.
        * Usually using symmetric encryption.
        * AES (Advanced Encryption Standard)
    * Data in transit is encrypted.
        * Usually uses asymmetric encryption,
        * SSL (Secure Sockets Layer)
        * TLS (Transport Layer Security)
        * SSH (Secure Shell)
    * Ciphers
        * Algorithms that transform plaintext into unreadable ciphertext using encryption, and reverse it with decryption.
        * Atbash Cipher: reverse the alphabet.
        * Caesar Cipher: Rotate the alphabet X many times.
    * Asymmetric Encryption
        * Uses key pairs:
            * Public key: a key available to anyone.
            * Private key: a key that only the owner knows.
        * Any message encrypted using the public key can only be decrypted by the matching private key.
        * Any message encrypted using the private key can only be decrypted by the matching public key. 

* Hash Functions
    * Algorithm that computes a fixed-bit-length string from a block of data and is used to test the integrity of a file.
    * "Message": the data
    * "Message digest" or "hash": the fixed-bit string output
    *Popular hashing algorithms:
        * MD5: Creates a 128-bit message digest
        * SHA-1" Creates a 160-bit message digest
        * SHA-2: 256 and 512-bit message digests
    * Salting: Adding a string of random characters to a password before it is hashed and stored to create an extra layer of randomness.
    * Rainbow Tables: Password-cracking tools that use a table with precomputed hash values to crack the password hashes in a database. Salting helps prevent this by ensuring that the same password used by two users will not return the same value because of the random salt value.

* Steganography: The practice of concealing information within another message or physical object to avoid detection. "Hiding in Plain sight."
    * Examples:
        * Invisible Ink
        * Embedding a picture
        * Masking an audio file
        * Inserting data into a video frame
        * Hiding text in whitespaces
        * Metadata


* Digital Signatures: Ensure users cannot deny the sending of a message that they originated.

***

## Interesting Websites:
* [OSINT Framework](https://osintframework.com/):    (Open Source Intelligence) For information on public, open-source places that could be used for causing potential harm.
* [Have I been pwned](https://haveibeenpwned.com/):    Check if your email has been in a data breach.
* [Have I been pwned (password)](https://haveibeenpwned.com/Passwords):    Check if your password as been in a date breach.
* [Password Security](https://www.security.org/how-secure-is-my-password/):    Check the security of your password.
* [Spokeo](https://www.spokeo.com/):    Look up personal information of anyone.