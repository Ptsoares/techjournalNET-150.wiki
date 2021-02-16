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
Entering `ipconfig` into your command prompt should bring up a list of your adapters on the computer and the associated data shown above. In my case I found that my IPv4 Address is 10.0.0.60 and my default gateway is 10.0.0.1. This information can then be used with the `ping` command to test connectivity.  
If using `ipconfig /all`, you receive more information, notably the physical or MAC address associated with the respective adapter. Because I know that my active adapter is my "Wireless LAN adapter Wi-Fi:", I can consult the information table for the information above and utilize this as needed.  
Ultimately the goal of using ipconfig is generally to attain more information about how your device communicates, and all you need to do is access the Windows Command Prompt (see how to at the bottom of the page), and enter `ipconfig` into the prompt.
## `ping`
###  What information does this command provide? How do you use this command?
* The `ping` command allows the user to send packets to the specified IP address or url, and is a good way to test connectivity, whether it be the device, router, or the site itself. The ping command provides a description of the number of packets sent and received, along with how long it took in milliseconds. To use the `ping` command, you first need to enter the command prompt (see how at the bottom of this page). When there you can then enter ping commands. Examples are as follows.
### Examples of `ping` commands:
* `ping 10.0.0.1` is how I ping my default gateway, which is how I communicate outside of the LAN.
* `ping www.google.com` is another way to ping, which pings the IP address of the given website, in this case Google.com.
* The results of these pings will read something like the following:  
Pinging 10.0.0.1 with 32 bytes of data:  
Reply from 10.0.0.1: bytes=32 time=4ms TTL=64  
Reply from 10.0.0.1: bytes=32 time=4ms TTL=64  
Reply from 10.0.0.1: bytes=32 time=4ms TTL=64  
Reply from 10.0.0.1: bytes=32 time=5ms TTL=64
  
Ping statistics for 10.0.0.1:  
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),  
Approximate round trip times in milli-seconds:  
    Minimum = 4ms, Maximum = 5ms, Average = 4ms
## `tracert`
* What information does this command provide? How do you use this command?  
The `tracert` command is used to show the path a packet takes when it is sent to the IP address and/or url specified. Up to 30 "hops" can be traced, and each one shows the time it takes, and the address of each location the packet hops to and from. This is useful in identifying all of the steps involved in sending information back and forth, and may help troubleshoot where issues and/or vulnerabilities could arise.  
When using `tracert`, you need to specify what site you are looking to trace route. For example, if I wanted to trace the route of the packets that I sent to YouTube, I would enter the command `tracert www.youtube.com`. This will then prompt you with a statement along the lines of "Tracing a route to www.youtube.com [address_here] over a maximum of 30 hops". After this message there is a table that will generate with one "hop" per row. The time in milliseconds and the address will be shown, often providing insight into locations that the packets are sent to/through while on route. The command prompt will state "Trace complete." when it is finished with the trace route, and your user's entry prompt will again return to the console.
## `nslookup`
* What information does this command provide? How do you use this command?
The `nslookup` command is used to view information about a site, specifically what IP addresses are assigned to the site and what the actual name of the site is, along with its aliases. It also shows the connected server. This is a very useful tool that provides more information about a site and can be used for troubleshooting DNS (Domain Name System) issues.  
When I enter `nslookup www.youtube.com` into the console, I receive the server name and address first, in this case "cdns01.comcast.net" is the server, and the address is "2001:558:feed::1". Beneath this is the _Non-authorative answer:_, which provides us with the site's real address (guess what, www.youtube.com is actually youtube-ui.l.google.com!). Beneath this there are a number of other addresses associated with the site, and at the bottom are any aliases associated (in this case www.youtube.com is an alias of the actual site address.  
Again, like in the previous commands, the `nslookup` command is entered through the Windows Command Prompt console, which is access by following the process at the bottom of this page.
## How do you open a command prompt on Windows?
Navigate to the magnifying glass, type "command" into the search bar, and select the option _Run as administrator_. The computer will prompt you with a question confirming you want to make changes to the computer. Select "yes". This will launch the Windows terminal environment.