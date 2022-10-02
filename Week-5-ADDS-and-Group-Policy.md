## Working Notes
This week we configured the ADDS by creating an Organizational Unit (OU) in our domain and enacting group policy.

I started by creating a parent OU called SYS255 and 3 child OU's called Accounts, Computers, and Groups. I then created 3 accounts, Alice, Bob, and Charlie in the Accounts OU and placed WKS01 in the Computers OU. In the group OU I created a new group called custom-desktop which I added users Alice and Bob to.

Following that, I went into the Group Policy Management and created a new Group Policy Object (GPO) called sys255-desktop. Once it was created, I modified its security filtering. I removed Authenticated Users and added Domain Computers and the custom-desktop group. Then in the Delegation tab I set "Apply group policy" to Deny.

Next, it was time to define what the policy did. I selected edit and in the Group Policy Management Editor I found the policy "Remove Recycle Bin icon from desktop" which I set to Enabled.

Finally, I verified that this policy was working by logging into WKS01 as Alice. I ran the command `gpresult /r` which displays the applied group policy objects. sys255-desktop was listed as an Applied Group Policy Object and there was no recycling bin on the desktop so I was able to conclude it had been successfully applied.

Now that I'd finished making a User Policy I worked on creating a Computer Policy. In the SYS255/Computers OU I created a new GPO called DisableLastLogin. I changed the Security Filter to apply to Domain Computers, and not Authenticated Users. Then I edited the GPO and set the policy "Do not display last user name" to enabled.

I verified this policy was being applied by logging into WKS01 as an Administrator and running the commands `gpupdate /force` which is used to force update group policies and `gpresult /scope computer /r` to show the applied group policy objects on that machine. DisableLastLogin was displayed under Applied Group Policy Objects. Finally, I logged out and looked at the log in screen. The previously logged in users were no longer show so I knew that the DisableLastLogin policy had taken effect.


## Assessment Plan

[Network Diagram](https://drive.google.com/file/d/1NVSflrkW7Uz5VxoZdisdVrnMx4Gh_Uxl/view?usp=sharing)

**Overview**
* change the hostname and make a new local admin account on each computer
* change the adapter to use LAN

I plan on working on the firewall and workstation first. I expect I will be able to get those completed in class and then I will move onto DNS and DHCP. I don't think I will be able to complete both of those during the class time but I will see what I'm able to get done. I plan to start with the DNS server and then while DNS is installing on it and while it is rebooting I will work on the DHCP server. I've made notes of the key actions I need to take on each computer in order to help me remember all of them. 

**Firewall**
* add a second network adapter - one for WAN and one for LAN
* * assign them to em0 and em1
* configure the WAN, set the IP address (10.0.17.1xx), subnet mask, gateway, and name server
* configure the LAN, set the IP address (10.0.5.2), and subnet mask

**WKS**
* change the adapter to use LAN
*set the hostname and make a local admin account
* set the IP address (10.0.5.100), subnet mask (255.255.255.0). gateway (10.0.5.2) and  DNS server (10.0.5.2) the gateway and firwall will be set to the the firwall's LAN IP (eg. 10.0.5.2)
* configure the firewall in the browser
* * set the:
* * * hostname: fw-zed
* * * domain: zed.local
* * * DNS: 8.8.8.8
* * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

**DNS**
* change the adapter to use LAN
*set the hostname and make a local admin account
* set the IP (10.0.5.5), netmask (255.255.255.255), gateway (10.0.5.2), and DNS (10.0.5.2)
* * the gateway and DNS will be set to the firewall's IP
*  set the computer to be discoverable on the network
* promote server to domain controller
* * domain : zed.local
* work on DHCP while it installs and during reboot
* add DNS record for fw and wks
* * do PTR record (reverse lookup zone -> new zone) and then A record (zed.local -> new Host(A or AAAA))
* create 2 domain accounts - admin and regular (active directory users and computers-> zed.local/Users-> New)
* * add the admin user to the admin group (Domain Admins)
* change wks DNS server to DNS's IP (10.0.5.5)
* add wks to the domain (control panel -> system and security -> system -> system properties -> rename or change domain)

**DHCP**
* configure internet and hostname with nmtui
* create local admin account
* * `useradd zed`
* * `passwd zed`
* * `usermod -a -G wheel zed`
* add A and PTR records for dhcp to ad-zed
* install dhcp `sudo yum install dhcp`
* edit the dhcp file
* * `sudo -i`
* * `vi /etc/dhcp/dhcpd.conf`
* * must put semicolon after each line within config
* restart dhcp
* * `systemctl start dhcpd`
* configure firewal, make changes permanent and reload for them to take effect
* * `firewall-cmd --add-service=dhcp --permanent`
* switch wks over to dhcp

