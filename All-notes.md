8/28/2026 Notes
* OSI model of data networking
* 7 layers
* Each layer encapsulates data a little more
* 7: application layer
* 6: presentation layer
* 5: session layer
* Network: session setup & teardown
* Letter analogy: tracking number
* 4: transport layer
* Network: port numbers tell receiver what application data is for
* Port 80 - HTTP web traffic
* Port 25 - SMTP e-mail
* Port 22 - SSH
* Letter analogy: internal routing info on envelope (room number, etc.)
* 3: network layer
* Network: IP addresses of sender & receiver
* Letter analogy: street address & zip code of sender & receiver
* 2: data link layer
* Network: defines how packets get onto media
* When it is safe to send
* Is recipient ready to receive
* Letter analogy: how the letter gets to the postal service (carrier picking up from mailbox, taking it to the post office, etc.)
* 1: physical layers
* Network: physically sending bits over physical cables (copper wires, fiber optic cables, radio waves)
* Letter analogy: what service sends the letter (USPS, etc.)
* Pneumonics: All people seem to need data processing/ please do not throw sausage pizza away
* Why it matters
* Gives visual description of what is going on with a particular system
* Helps to narrow down problems (e.g., is it a physical issue or a software issue?)
* What other layers of OSI information needs to work with
* Helps customers understand which layer new products work with


-------------------------------------------------------------------------------------------------------------------------------
* 9/1/2026 Notes
* Network types
* WAN
* Wide area network, country or continent
* LAN
* Local area network, room, building, or campus
* MAN
* Metropolitan Area Network, city
* PAN
* Personal area network, singular person
* Nanoscale
* Near-field (NFC)
* Body (BAN)
* Personal (PAN)
* Near-me (NAN)
* Local (LAN)
* Campus (CAN)
* Metropolitan (MAN)
* Regional (RAN)
* Wide (WAN)
* LAN
* Computer network that connects computers within a limited area (residence, school, lab, campus, or office building)
* Ethernet
* Protocol & standards for wired communications
* Wi-fi
* Protocol and standards used for wireless communications
* WAN
* Covers a large geographic distance
* Typically involves telecommunication networks
* LAN Topologies
* Types of topologies
* Bus topology
* Common in ethernet networks that used coaxial cable
* Coaxial cable strings one device to the next
* Pros: simple, uses less cable
* Cons: 1 break in cable = whole network goes down
* Mesh topology
* Every device is connected to every other device
* Pros: Highly redundant, network still works even if a single cable breaks
* Cons: extremely complicated cabling and lots of it, scales very poorly
* Star topology
* Most commonly used topology
* Nodes send packets to router, which then sends it directly to the receiving node
* Pros: single cable break only disconnects one node, nodes do not need to share any cables
* Cons: uses lots of cabling, whole thing goes down if central device goes down
* Star-mesh hybrid topology
* Modern enterprise networks typically use this
* Star topology connects user devices, mesh topology connects backbone devices
* See topology slideshow for example
* Ring topology
* Most commonly found in factories and other specialized networks
* Each node passes token to the next, node waits until it has the token to send data
* Pros: no collisions, predictable packet route
* Cons: can be slowed down significantly by inactive/idle nodes
-------------------------------------------------------------------------------------------------------------------------------
* 9/4/2026 Notes
* MAC addresses
* Networked devices have an electronic hardware interface to the LAN called a Network Interface Card or NIC
* NIC contains MAC address
* MAC address is 6 bytes/48 bits in length, displayed in 12 hexadecimal digits
* Example: 33:c4:d8:90:e2:fb
* Hexadecimal used because 1 byte can be written as 2 hex digits -> why hex digits are written in pairs
* 6 hex digits can represent 16.7 million RGB combinations
* MAC address technically a 48-digit string of binary digits
* First 6 hex codes used to indicate vendor of network interface
* Last 6 are unique & assigned by the vendor - provide information that allows data to reach destination in LAN
* Company MAC addresses
* Intel: 00-AA-00-B6-7A-57
* Apple: 00-0A-27-B7-3E-F8
* Used in Datalink layer of OSI model (2nd layer)
* Provides physical address for NIC, but no info as to network location - IP solves this
* 3 components of a computer’s network address
* Network ID - first part of IP address
* Host ID - second part of IP address
* MAC address
* IP address
* 32-bit number
* Typically displayed as 4 8-bit numbers with dots between
* Known as dotted decimal notation
* Each 8-bit number is called an octet
* Example - 10000001101010100001001011011100 = 129.170.18.220
* Each octet can have value of 0-255
* Includes both network id and host id
* Network id can be anywhere from 8 to 30 bits
* Subnet mask used to define how many bits are in network id
* Organization “owns” 129.170.0.0
* Allows them to assign any IP address from 129.170.0.1 to 129.170.255.254
* Subnet masks can be written in dotted decimal
* 255.255.0.0 = /16
* 255.255.255.0 = /24
* Practice
* Ip address: 150.61.128.19/24
* 10010110 00111101 10000000 00010011
* OSI model layers
* 1 - Physical layer
* Physical wires, ethernet, wifi, etc.
* 2 - Datalink layer
* MAC address assigned by manufacturer
* Has MAC addresses of current (source) and next hop (destination)
* Changes each hop (previous destination becomes new source, new destination determined by whichever router/device it is going to next
* 3 - Network layer
* IP addresses, used when going outside of LAN
* Has IP address of sender and receiver
* Constant throughout hops
* Wireshark
* “Decodes” transmission data and lets us see it in detail
* “captures “ network traffic - also called “sniffing”
* Can show what info is relevant to each layer
* Using
* View interfaces under “capture”
* Shows which NIC is processing traffic
* First header shows 1st layer data, 2nd header shows 2nd, 3rd shows 3rd, etc.
* 2nd header also tells what IP (v4 or v6) next header will use
* Bottom of screen shows bit data of packet
* Clicking on something under 3rd header (ex: source IP address) will highlight corresponding bit representation of data in bottom of screen
-------------------------------------------------------------------------------------------------------------------------------
* 9/8/2026 Notes
* LAN
* Devices on a LAN can only communicate “NIC to NIC”
* NICs only pay attention to packets with its own MAC address as the destination MAC address or Layer 2 broadcasts with all FFs in destination MAC (see ARP)
* Hubs
* “Dumb” layer 1 devices
* Do not inspect any packet addresses, just send all packets out to all ports
* NICs either accept or discard packet based on destination mac address
* Very rarely used nowadays because there are much better options
* Switches
* Most modern LANs use “switched star” topology
* Switches connect devices
* Switches are layer 2 devices - inspect packets for MAC addresses
* Can send packets directly to recipient
* Lookup tables (CAM, MAC, lookup tables)
* Store MAC addresses of devices connected to each port
* Uses lookup table to send packets directly to the recipient device
* Acts like a hub until table is built
* Listens to packets to obtain MAC addresses of each device - when a device sends a packet through it for the first time, it tracks the source MAC address of the packet and stores that MAC address in the lookup table with the port it came from


* ARP
* How systems within a LAN find each other’s MAC addresses
* Address Resolution Protocol
* Example:
* Comp A wants to talk to comp C
* Comp A knows Comp C’s IP address
* NICs only pick up packets with their MAC address, so comp A needs comp C’s MAC address
* Comp A sends broadcast with all F’s in MAC address asking who is using Comp C’s ip address
* Comp C responds to Comp A with MAC address
* ARP is this process
* ARP broadcasting for the same IP over and over again is very inefficient
* Operating systems use ARP Cache to store MAC addresses of recently resolved IP addresses
* Remember - can only store MAC addresses of devices on the same LAN
* Connecting to a system on a different network
* System sends ARP request to default gateway
* Layer 2 header (source & destination MAC addresses) always addressed for direct NIC to NIC communication
* Destination MAC will always be the next NIC
* Source & destination MAC change continuously as packet travels
* Broadcast domains
* ARP and other broadcasts cause problems with more than a few thousand hosts
* This is one of the reasons we create different networks
* Networks all connected by routers
* Broadcast domains are like zip codes
-------------------------------------------------------------------------------------------------------------------------------
* 9/15/2026
* Subnetting
* Organizations assigned a network address to use on the internet
* Champlain college - 216.93.144.0/20
* All champlain IPs have to start with the same 20 bits
* Most organizations need more than one “network”
* There are limits to how many hosts can be on a network
* Organizations use some host bits to create new networks
* Example: changes subnet mask to /24 to create new networks
* All 0s in host ID refers to network itself - cannot be assigned
* All 1s in host ID refers to broadcast ID - cannot be assigned
* Classes of IP addresses
* A
* 1.0.0.0 - 127.255.255.255 (SNM = /8)
* Usually for ISPs and large corporations
* B
* 128.0.0.0 - 191.255.255.255
* Typically for universities and medium-sized businesses
* C
* 192.0.0.0 - 223.255.255.255
* Small businesses and home networks
* D and E
* Exist, but are not applicable here
* Private ranges not routable on internet
* A = 10.0.0.0/8
* B = 172.16.0.0/12
* C = 192.168.0.0/24
* Reserved ranges
* 127.0.0.0/8 - Loopback, can be pinged to make sure your NIC is working (ping 127.0.0.1)
* B = 169.254.0.0/16 Link-local host only
-------------------------------------------------------------------------------------------------------------------------------
* 9/22/2026
* How different networks talk to each other
* Routers have multiple NICs
* Trying to connect multiple routers/networks
* Routers only know about networks they are directly connected to
* Routing table
* Keeps track of IP addresses of networks connected to router, which port said network is connected to, and the network address of that network
* Also keeps track of hop count for each network (how many hops it takes for a packet to reach the network)
* Traceroute - traces path of routers packet takes to get to its destination
* CISCO IOS
* Cisco Internetworking Operating System
* NOT apple iOS
* Used on most cisco switches and routers
* Some security appliances use OS derived from linux instead of cisco
* Many cisco devices have some support for GUI, network admins often use CLI (Command Line Interface)
* CIOS config file 
* One big text file
* Configuration commands really just add, remove, or edit a line in that file
* 2 versions
* Startup-config - last version saved, if router/switch is restarted, config loads this
* Running-config - version of the config currently running in memory
* Saving running-config
* Run copy running-config startup-config
* Copy run start
* Command modes
* User EXEC mode - basic monitoring and status commands
* Prompt: router>
* Privileged EXEC mode - admin access
* Prompt: router>#
* Global Config Mode - device-wide config settings
* Prompt: router(config)#
* Interface config mode - Configure Interface settings
* Prompt: router (config-if)#
* Tips
* Up arrow - displays last entered commands
* ? - shows all options currently available or to complete existing command
* Tab key - autocompletes command
* Use “exit” to go “up” a mode
* “Show run” in privileged mode - view config file
* “Do show run” in config mode
* To delete line from config use “no”
* Example: ip address [ipaddress] assigns an ip address to an interface, no ip address [ipaddress] removes it
-------------------------------------------------------------------------------------------------------------------------------
* 9/29/2026
* More subnetting
* Smallest subnet mask possible - /8
* Increments w/ certain subnet masks
* /23 - 3rd octet increments by 2
* /22 - 3rd octet increments by 4
* /21 - 3rd octet increments by 8
* Private IPs
* IPv4 exhaustion - all IPv4 addresses have been assigned by IANA
* Most organizations have own limited public IP addresses or get some from their ISP
* Organizations usually have more systems than public IPs
* Need to use private IP ranges for internal systems
* 10.0.0.0/8
* 172.16.0.0/12
* 192.168.0.0/24
* These IP ranges are not routable on the internet
* Example: champlain
* Champlain has 216.93.144.0/20
* These IPs used on some subnets
* Lab sunbets use 192.168.0.0/24
* Wireless and some others use 172.16.0.0/12 networks
* NAT (Network Address Translation) - used to “map” private IPs to public IPs efficiently
-------------------------------------------------------------------------------------------------------------------------------
* 10/13/2026
* Routing tables
* Contain: network address, subnet mask, next hop, physical interface
* Default route
* Used by default if destination network is not on routing table
* Commonly used to send all internet traffic to an ISP
* Ex: routers on champlain’s network only need to know local IP addresses for champlain, all other traffic can be sent to default route
* How routing tables are built
* Direct connection - automatically added to table
* Added manually by network admins (static)
* This does not scale well
* Using protocols to send routing table information to neighbors (dynamic)
* Connection between 2 routers counts as its own network, with a /30 subnet mask (only needs 2 host addresses)
* Adding a routing table entry manually
* RouterX(config)# ip route networkaddressdestination subnetmask nexthopip
-------------------------------------------------------------------------------------------------------------------------------
* 10/20/2026
* Routing protocols
* Routing protocols used to send packets to one another w/ info about networks and how to access them
* Routers use info from these packets to build routing tables
* RIP (Routing Information Protocol)
* Routers broadcast information about connected networks to connected routers
* In packet tracer
* 32 bit header
* Under 4th header
* IP address
* Netmask
* Next hop
* Metric
* Configuring in Cisco
* R1(config)#router rip
* R1(config-router)#version 2
* R1(router-config)#network [connectedipaddress]
* See slideshow for what each cmd does
* Classes
* IGP (Interior Gateway Protocol)
* used for routers inside a given organization’s network
* Carries information about internal infrastructure prefixes
* Examples: RIPv2, OSPF, ISIS
* EGP (Exterior Gateway Protocol)
* used by edge routers to talk to ISPs
* Used to convey routing information between organizations
* Decoupled form IGP
* BGP (Border Gateway Protocol) is currently the most widely used EGP
* Why differentiate
* Scaling to large networks
* Communicating between levels of hierarchy
* Limit scope of failure
* Define admin boundaries
* Being able to merge separate organizations
* Connecting multiple IGPs
* Dynamic IGP types
* Distance vector (ex: RIPv2)
* Routers send out broadcasts w/ routing table
* Other routers listen and update tables accordingly
* Tables sent usually every 30-60 seconds
* Routing preference based solely on hops (# of routers between networks)
* Easy to configure, works well for simple or small networks
* Noisy, slow to converge, very poor scaling
* Link state (ex: OSPF)
* Most popular for IGP
* Routers figure out who their neighbors are
* Prioritizes bandwidth for route selection
* After initial connection, only sends keep-alives and updates w/ changes
-------------------------------------------------------------------------------------------------------------------------------
* 10/23/2026
* DHCP (Dynamic Host Configuration Protocol)
* Assigns IPs, subnet mask, default gateway/router, and DNS server address to devices on a network automatically
* Works within a LAN
* DHCP server
* Runs service that assigns & tracks IP addresses
* How it works
* Client checks if it has an IP
* If no, sends out broadcast asking for IP address
* Destination MAC address is all FFs
* DHCP server eventually receives packet
* DORA (Discover, Offer, Request, Acknowledgement)
* Represents back-and-forth communication between client and server
* Discover - broadcast to all networks
* Offer - DHCP offers IP lease to device
* Request - client requests to use IP lease sent by server
* Acknowledgement - server sends acknowledgement to client that lease was accepted
* Why last 2 steps are necessary
* Networks can have multiple DHCP servers for redundancy (multiple offers can be received)
* With just DO, attackers can spoof lots of DHCP requests, leading to all usable IPs being used up (DDOS attack)
* DHCP leases
* Only valid for certain period of time known as “lease time”
* Clients must renew IP address w/ DHCP server in order to keep using it
* Prevents systems from taking up IPs that are no longer connected to network
* Lease time depends on how frequently clients join/leave subnet (more traffic = shorter leases)
* Very low traffic subnets can have lease times of hours or days, while high traffic subnets might have lease times in minutes
* Renewal and rebinding
* After initialization (DORA)
* Just does RA, also known as Renewing and Rebinding
* If acknowledgement/rebinding fails, restarts from beginning of DORA (rare occurrence)
* Will learn more about DHCP in NET-215
* Configuring DHCP servers covered in SYS-255
* DNS servers
* Responsible for internal DNS resolution
* -------------------------------------------------------------------------------------------------------------------------------
* 10/27/2026 Notes
*  
* -------------------------------------------------------------------------------------------------------------------------------
* 11/3/2026 Notes
* VLANs
* VLAN - Virtual Local Area Network
* A group of devices on one or more LANs configured to communicate as if they were attached to the same wire despite being on multiple different LAN segments
* Based on logical instead of physical connections
* Define broadcast domains in layer 2 network
* Broadcast domain is the ste of all devices that will receive broadcast frames from any device within the set
* Broadcast domains typically bounded by routers because routers do not forward broadcast frames
* VLANs can span across multiple switches
* Traffic cannot pass directly to another VLAN within a switch or between two switches
* Interconnecting 2 VLANs requires use of routers or layer 3 switches
* Often associated with IP subnetworks
* Switchports need to be configured/defined for appropriate VLAN when using VLANs
* Types of port configurations
* Access port - used for end devices, can only be assigned a single VLAN
* Trunk port - can carry multiple VLANs and are used to connect switches
* Trunk ports tag packets with VLAN id
* VLAN ids must be consistent across switches
-------------------------------------------------------------------------------------------------------------------------------
* 11/10/2026 Notes
* Wireless networking
* Most computer networks use twisted pair and fiber optic cables to interconnect LANs
* Benefits of wireless networks
* Increased mobility & collaboration
* Easier to expand
* Simpler & faster to install
* Increased scalability
* Can be used to network in areas otherwise too costly/complicated to wired
* IEEE 802.11 standard
* Defines layer 1 (Physical) and layer 2 Medium Access Control (MAC) 
* Currently 4 physical layer technologies
* DSSS
* FHSS
* OFDM
* Infrared
* Wireless standards in general
* How far can they reach
* How much data can be sent
* Is it backwards compatible
* Comparison to different cars
* Examples
* 802.11a
* 802.11b
* 802.11g
* 802.11n
* 802.11ac
* 802.11ax
* Developed in 2019, most widely used today
* Name changes
* 802.11 naming conventions not used as often anymore
* Now naming convention is Wi-Fi x
* Wireless management protocols
* Authentication
* Determining someone is who they say
* Association
* Allocating resources to a device
* Data delivery
* Ensuring data gets to destination
* Privacy
* Encryption
* Access points
* A transmit/receive unit (transceiver) that interconnects data from wireless LAN to wired network
* SSID - Service Set Identifier
* The “name” of the wireless network
* Used to identify what wireless data traffic is allowed to connect to the network
* Access point uses SSID to determine if the client can join the wireless network
* Term used to describe a wireless connection being obtained is an “association”
* Like VLANs for wireless LANs
* Wi-fi channels
* As more entities add wifi capabilities, available bandwidth becomes more crowded & importance of finding a clear channel increases
* Primarily operate at a 2.4 GHz frequency
* 11 channels, each 20 MHz wide
* Total bandwidth of 100 MHz is available
* Channels overlap
* Only 3 really useable channels - 1, 6, and 11
* Site survey
* Admin walks around with a laptop running special software to map where all transceivers are, what areas they cover, and what channels they are using
* Wi-fi interference
* Wireless devices are essentially little radio stations
* Too many in close proximity can interfere with each other
* Wi-fi security
* WPA2 (Wi-fi Protected Access)
* Provides authentication and encryption
* Most common version of wi-fi
* Uses PSK or Enterprise
* PSK (Pre-Shared Key)
* Password for the SSID
* Enterprise
* Integrated with organization directly
* Example: champ-student w/ username/password
* Managing access points
* Direct control
* Standalone APs configured independently
* “Fat AP”
* Good for single APs in a home or small business
* Controller-based
* APs get configuration from a central controller
* Central controller is hardware appliance or VM in a data center
* Good for multi-AP deployments, widely used
* “Thin AP”
* Cluster
* Newer
* APs connect to each other over network
* Makes configurations on 1 AP and distributes to others
* No controller
* Good for installations with a few APs and somewhat simple config
* Controller-less
* APs get configuration from a cloud-based service
* Supported by a specific vendor
* Managed through admin portal
* Becoming increasingly popular
-------------------------------------------------------------------------------------------------------------------------------
* 11/17/2026 Notes
* Steps of a cyber-attack
* Reconnaissance - finding the target
* Probe - find the vulnerability
* Longest phase, can take very very long time
* Exploit - take advantage of vulnerability to complete attack
* Champlain college recon activity
* Info about champlain domain registrations
* Info about champlain’s registered IP addresses
* Whose accounts might be useful
* What vendors champlain uses for software and hardware
* ICANN (Internet Corporation for Assigned Names and Numbers
* Organizations must register domain names
* Data found
* Domain record activated - sep 23, 1993
* Domain record expires - july 31, 2027
* Admin contact - chris north
* Phone number & email address
* Tech contact - wayne buttles
* Phone number & email address
* Nameservers - servers that lead to the proper domain (?)
* IANA - Internet Assigned Numbers Authority
* Responsible for global coordination of IP addresses
* Divided into 5 regions
* AfriNIC - africa region
* APNIC - asia/pacific
* ARIN - north america
* LACNIC - latin america & carribean
* RIPE - europe, middle east, & central asia
* Network defense techniques
* Access control
* Using network connections and routing devices to control access to a system
* How system is connected to network
* Not connected to any network
* Best defense
* On a private network
* Used for highly secure environments
* On the internet
* Routers
* Can create routing rules to control networks that can & cannot communicate
* Can create ACLs (Access Control Lists) to drop certain types of traffic, such as certain protocols or spoofed addresses
* Network address translation
* Using private IP addresses internally and translating to “public” IPs when communicating on internet
* Private addresses used on local network
* Router translates private to public IPs and keeps track of translation in a table
* Allows for outbound traffic from devices using private IPs
* Firewalls
* Device that controls traffic in & out of a network based on a ruleset
* Layer 4 firewalls
* Can have rules based on layer 3
* Can allow/deny based on internal & external IP addresses
* Example: “allow all outgoing traffic from [ip]”, “deny all traffic coming from [ip]”, “allow all traffic going to [ip]”
* Can allow/deny based on internal & external port numbers
* Can be used in conjunction with ips to allow traffic to and from specific devices and ports on those devices
* Layer 7 - application firewalls
* Can inspect entire packet, including data
* Can set layer 3 and 4 rules, as well as rules based on info in the data such as URLs or specific applications regardless of ports
* Intrusion detection
* IDS (Intrusion Detection Systems)
* Monitor network traffic for traffic patterns that indicate cyber-attacks
* Generates notifications for network & system administrators
* “Dumber” version of IPS
* Intrusion prevention
* IPS (Intrusion Prevention Systems)
* Same as IDS but can block or drop traffic it identifies as attacks
* Types of IPS
* Signature-based
* Inspects packets, looks for known bad activity
* Blocks vulnerability probes, exploits, malicious traffic
* Must be KNOWN bad activity
* Reputation-based
* Maintains list of “bad” IP addresses and domain names that are updated frequently
* Can block traffic from bad IPs and domains
* Anomaly-based
* Inspects “traffic flows”
* Data about transmissions between hosts
* IP addresses, ports, number of packets, size of packets
* Detects “anomalous” activity and can block hosts if misbehaving
* Can detect things like spam, network scans, port scans on individual hosts, or DoS/DDoS attacks
* Stealthwatch anomaly-based
* Anomaly-based on network border
* Slightly more sophisticated w/ malware detection
* Not great at stopping data from getting out
* Many systems that can prevent outgoing data are turning to subscription-based, very expensive
* Palo Alto layer 7 firewall
* Signature-based Intrusion Prevention System on network border
* Subscription updates signatures for new threates
* “Reputation blacklist”
* Blocks system compromise attempts
* Blocks some malware, spyware, and phishing
* Is a firewall & IPS
* Costs kind of absurd amounts of money
* Other
* VPNs
* Encrypted remote access
* Prevents network traffic sniffing
* Secure wireless networks
* Authenticated & encrypted wireless networks
* Troubleshooting methods
* Steps for troubleshooting
* Gathering information
* Analyzing information
* Eliminating possible causes
* Formulating a hypothesis
* Testing the hypothesis
* Solving the problem
* 6 approaches
* Top-down
* Goal is to find the highest OSI layer still working
* If browser can’t load webpage
* Can it connect to other pages on that server? (Layer 7)
* Can you netcat to port 80 (layer 4)
* Can you ping the server (layer 3)
* Can you ping your router (layer 2/3)
* Is cable okay? (layer 1)
* Layers 5/6 handled by computer, so are not tested
* Bottom-up
* Same as top-down but opposite direction (tests layer 1 first, then 2/3, etc.)
* Divide and conquer
* On larger or more complex systems, it can be helpful to try and isolate generally where the problem is, then use another approach
* Can web server ping router? - yes, likely client-side issue
* Follow-the-path
* Variation of divide and conquer
* Useful when trying to find problem across multiple networks and devices
* Start on one side and test each hop/connection along the way
* For example, command like traceroute/tracert can identify issues along path
* Spot-the-differences
* Comparing configurations, software versions, hardware, or other device properties between working and nonworking situations
* Try to resolve problem by changing nonworking elements to be consistent with working ones
* “show running-config” for CISCO IOS
* Move-the-problem
* Physically swap components and observe
* Does problem stay in place
* Does problem move with component, or disappear entirely
* Used to isolate the problem and scope to a single element
* Connecting to a different physical port on switch/wall jack
* Wireless connection to a different access point
* Switching out a network cable
* Trying connecting to a remote server with a different ISP
-------------------------------------------------------------------------------------------------------------------------------
