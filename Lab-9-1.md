# Lab 9-1
## One-sentence summary of lab
* In this lab, I learned how to enable RIPv2 on a cisco router in packet tracer, as well as how to look at specific routing data from RIPv2 packets.
## Problems & their solutions
* N/A
## Lab-specific Questions
* Configuring/Enabling RIPv2
  * Use "enable" command
  * "R1(config)#router rip" to enable RIP
  * "R1(config-router)#version 2" to switch to RIPv2
  * "R1(router-config)#network [connectedipaddress]" for each directly connected network to add it to the list of networks to share with other routers
## Useful Commands
* router rip
  * Used to enable RIP on a cisco router
* version 2
  * Used to switch to version 2 of RIP
* network
  * Used to set a directly connected network on the router's routing table to be shared with RIP
  * Syntax: network [connectedIpAddress]
* viewing RIP packet data in packet tracer
  * Click "simulation" button in bottom right
  * Click "edit filters" button
  * Disable all types except for RIP
  * Click play button to start capturing packets
  * Click on packet with desired source and destination device
  * Click on "Inbound PDU Details" tab
  * Scroll down to "RIP Route Packet" section - this section will have RIP packet data