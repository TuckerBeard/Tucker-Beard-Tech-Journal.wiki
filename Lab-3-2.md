# Lab 3-2
## One-sentence summary of lab
* Analyzed ICMP reply packets from pings sent to other devices in order to better understand how and why routing between LANs is important.
## Problems & their solutions
* Mistakenly thought that my partner's IP address was the IP of the default gateway, solved by redoing the parts of the lab that required pinging my partner with their actual IP address.
## Lab-specific Questions
* Understanding ARP
  * ARP is short for Address Resolution Protocol, and is used to get the MAC address of devices in your LAN not currently in your device's ARP cache using the destination device's IP address.
* How to capture a packet and look through network traffic
  * In wireshark, click on the blue fin in the top left corner to start a capture, then hit the red stop button next to it to stop the capture. You can filter for different types of packets by typing the protocol they use in the top bar (for example, "arp" for ARP packets or "icmp" for ICMP packets).
## Useful Commands
* N/A (No new commands used in this lab)