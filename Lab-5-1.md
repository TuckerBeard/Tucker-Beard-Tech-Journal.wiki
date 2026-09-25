# Lab 4-2
## One-sentence summary of lab
* In this lab, I learned how to create multiple LANs in packet tracer and how to connect said LANs using a router, as well as how to save router settings.
## Problems & their solutions
* N/A
## Lab-specific Questions
* How did you connect to a router?
  * I connected to a router by first adding PT-ROUTER-NM-1CFE modules for each LAN I wanted to connect. I then used copper straight-through wire to connect the switches for each LAN to the router, and input the default gateway of each LAN as the IP address in the settings for each module. Finally, I changed the port status of each module to "on", allowing it to send & receive packets from the LANs it is connected to.
## Useful Commands
  * Connecting a router to a switch
    * Click on Router -> turn off router using switch -> drag module PT-ROUTER-NM-1CFE into rightmost slot -> turn router back on -> config -> FastEthernetX/0 -> input IP address and subnet mask of default gateway of connected LAN -> toggle Port Status to "on"
  * Saving Config settings for router
    * config -> settings -> "save" option to the right of NVRAM
  * Accessing Routing table of router
    * click on router -> CLI -> exit command until prompt is "Router>" -> run show ip route
  * Accessing Routing table of PC
    * click on PC -> open command prompt -> run netstat -r