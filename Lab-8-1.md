# Lab 8-1
## One-sentence summary of lab
* In this lab, I learned how to configure static routes in routers in packet tracer in order to allow for communication between networks
## Problems & their solutions
* N/A
## Lab-specific Questions
* How to configure static routes
  * click on router -> CLI -> input "config terminal" in terminal -> input ip route w/ destination network address, next hop, and destination subnet mask to add entry to routing table (see below for exact syntax)
## Useful Commands
* config terminal
  * Puts you in global config mode - router(config)#>
* exit
  * used to go "up" a mode
  * from global config mode, puts you in privileged EXEC mode - router#>
* ip route
  * used to add a static route to the routing table
  * must be in global config mode to use
  * syntax - ip route [DestinationNetworkAddress] [DestinationSubnetMask] [NextHopIpAddress]