# Lab 4-2
## One-sentence summary of lab
* In this lab, I used packet tracer to learn how IP addresses and subnet masks are assigned when subnetting, including things such as the default gateway address, as well as how to test network connections using packet tracer by sending PDUs.
## Problems & their solutions
* Problem: The first 2 times I sent PDUs, they failed
  * Solution: I double clicked the red button under the "fire" column to rerun the PDU, which fixed the issue.
## Lab-specific Questions
* Configuration specifics of subnetting
  * In a subnet, the first IP address is the network address
  * The second IP address is typically used for the default gateway
  * The last IP address is the broadcast address, and is used when broadcasting to every device on the network
  * All other addresses can be assigned to devices as needed.
## Useful Commands
* Assigning an IP address to a device on packet tracer
  * Click on device -> config -> FastEtherNet0 (or relevant port) -> input desired IP into box labeled "IPv4 Address"
  * Subnet mask goes in box directly below IP address
* Assigning a default gateway
  * Click on device -> config -> input IP address of default gateway in box labeled "Default Gateway" under IPv4
* Sending a PDU
  * Click closed envelope in top bar, then click on source device, then click on destination device
  * Results of PDU show up in bottom right corner
* Rerunning a PDU
  * Under "fire" in PDU data in bottom right corner, double click red button