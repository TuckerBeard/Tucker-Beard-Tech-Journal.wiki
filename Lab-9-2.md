# Lab 9-1
## One-sentence summary of lab
* In this lab, I learned how to configure OSPFv2 in packet tracer, as well as how to view OSPF routing table data.
## Problems & their solutions
* N/A
## Lab-specific Questions
* Configuring OSPFv2 on cisco
  * "enable" -> "config terminal" -> "router ospf 1" to tell the router to use OSPF -> "network [networkaddress] [wildcardmask] area [area]" for each directly connected network to tell OSPF to share those networks with connected routers
## Useful Commands
* router ospf 1
  * Used to switch router to using OSPF
* network [networkaddress] [wildcardmask] area [area]
  * Used to add directly connected networks to OSPF to be shared
  * [networkaddress] is the network address of the network to add
  * [wildcardmask] is the wildcard mask of the network to add (essentially the subnet mask, but 1's and 0's swap)
    * Example: Network has subnet mask of 255.255.255.0, corresponding wildcard mask would be 0.0.0.255
  * [area] is the area number of the network to add, this is determined by the network admin when this command is run
* show ip route ospf
  * Similar to "show ip route", but filters so only OSPF entries are shown
  * For each entry, second number in the brackets is the cost of the route (OSPF prioritizes lowest cost route)
* show ip ospf 1
  * Used to view detailed information about OSPF routing process
* show ip ospf neighbor
  * Used to view RIDs (router IDs) of neighboring routers, as well as other data such as their IP and the interface they are connected to