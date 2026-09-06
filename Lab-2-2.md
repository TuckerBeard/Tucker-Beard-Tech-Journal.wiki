# Lab 2-2
## One-sentence summary of lab
* In this lab, I learned how to use wireshark to track packets, as well as view specific data on the packet, such as the source and destination MAC addresses.
## Problems & their solutions
* N/A
## Lab-specific Questions
* What is a MAC address and what are its components?
  * A MAC address is piece of data contained in the NIC of a networked device that represents the device's vendor and location in the network
* How to get a MAC address
  * When capturing a packet with wireshark, you can see the MAC address of the source and of the destination in the packet data section.
* What is Wireshark and how to use it.
  * Wireshark is a piece of software that allows you to capture network traffic & packets that pass through your workstation, as well as view all the data that said packets contain. Click on the blue fin in the top left to start capturing the ethernet interface, then hit the red stop button next to it when you are done. In the space below, all captured packets will be listed. To view a packet and its data, click on it and all its data will show up in the section below.
* How to find a protocol in Whireshark
  * In the space below the listed packets, select the 3rd header. To find the IP of the sender/receiver in dotted decimal notation, it can be found under the 3rd header. The hex representation of it will be highlighted in the full packet data to the right when it is selected.
* Useful Commands
  * Starting/Stopping Packet Capture in Wireshark
    * Click blue fin in top left to start capture, red button next to it to stop.
  * ip route show
    * Command used on linux to view default gateway IP address and some other data
  * ping \[ipaddress] -c \[number]
    * used in linux to specify number of packets to send when using ping command
  * 2nd Wireshark Header
    * Shows IP version used by packet, as well as source and destination MAC addresses
  * 3rd Wireshark Header
    * Shows source and destination IP address data of packet