# Lab 3-1
## One-sentence summary of lab
* Sent and monitored ARP requests and replies created by pings between various systems, both in and out of the LAN.
## Problems & their solutions
* N/A
## Lab-specific Questions
* How to dump ARP cache in linux
  * sudo ip -s -s neigh flush all
  * if asked for computer password, input it and hit enter
## Useful Commands
* sudo ip -s -s neigh flush all
  * Clears ARP cache on linux
* arp -a
  * views all MAC addresses & their associated IP addresses in your ARP cache