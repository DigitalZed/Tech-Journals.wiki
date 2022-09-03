This week we are configuring Windows 10 to communicate with the Internet and configuring our personal firewall that separates our LAN from the class WAN.

I started by modifying the settings on my firewall VM to add a second network adapter I then assign one adapter to the LAN and the second to the WAN. I then booted up the firewall, reassigned the network interfaces, and set their IP address. 

Then I started configuring my Windows workstation. First I made sure it was connected to the LAN then I changed the name of the workstation and added a local admin account for myself. 

After that I modified the IPv4 settings so that the computer was assigned the proper IP address. I then accessed the pfsense firewall page and modified the settings there.

Following that I verified that the firewall and workstation were connecting to the internet by running the ping command. Both pings were successful in sending and receiving a packet so I was able to conclude that I had configured it correctly. 