# Lab Summary
The purpose of this lab is to use common tools in the Windows terminal environment to test network connectivity, and provide an introduction to hostnames/IP addresses.
# Useful Commands and Instructions
The useful commands are described in the section headed with "Tech Journal Questions". No vital instructions apart from entering the command prompt (also outlined in the "Tech Journal Questions" section.
# Problems and Troubleshooting
When attempting to ping "www.google.com" I was prompted with "Request timed out." for all four packets. I tested another site (www.youtube.com) and faced the same issue. I deducted that there must be an issue with the internet if I can ping my default gateway but I cannot ping an outside source. I utilized the network troubleshooter to detect potential issues, to which it found none. I closed the command prompt, relaunched it, and pinged "www.google.com" again, and it had a 25% loss, so I tried one more time, and had a successful ping.
# Tech Journal Questions:
## `ipconfig`
* What information does this command provide? How do you use this command?
The `ipconfig` command allows the user to view information about each adapter on the computer. Here you can find the IP address (v4 and v6), the subnet mask, default gateway, and media state (all of above only if applicable). By using the command `ipconfig /all` you receive additional information such as the physical address and DHCP (Dynamic Host Configuration Protocol) details.
## `ping`
* What information does this command provide? How do you use this command?
The `ping` command allows the user to send packets to the specified IP address or url, and is a good way to test connectivity, whether it be the device, router, or the site itself. The ping command provides a description of the number of packets sent and received, along with how long it took in milliseconds.
## `tracert`
* What information does this command provide? How do you use this command?
The `tracert` command is used to show the path a packet takes when it is sent to the IP address and/or url specified. Up to 30 "hops" can be traced, and each one shows the time it takes, and the address of each location the packet hops to and from. This is useful in identifying all of the steps involved in sending information back and forth, and may help troubleshoot where issues and/or vulnerabilities could arise.
## `nslookup`
* What information does this command provide? How do you use this command?
The `nslookup` command is used to view information about a site, specifically what IP addresses are assigned to the site and what the actual name of the site is, along with its aliases. It also shows the connected server. This is a very useful tool that provides more information about a site and can be used for troubleshooting DNS (Domain Name System) issues.
## How do you open a command prompt on Windows?
Navigate to the magnifying glass, type "command" into the search bar, and select the option _Run as administrator_. The computer will prompt you with a question confirming you want to make changes to the computer. Select "yes". This will launch the Windows terminal environment.