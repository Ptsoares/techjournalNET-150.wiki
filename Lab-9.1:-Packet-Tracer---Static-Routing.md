# Lab Summary
The goal of this lab is to understand how internetworking works, by configuring multiple routers to communicate with one another.
# Useful Commands and Instructions
`show ip route` allows the user to view the status of the routing process. In the context of the lab, this showed how various IPs are connected to one another. In this case there were two different scenarios which occurred, either there was a direct connection or there was a static connection (what I set up) to allow the IPs to communicate. "C" signifies "connected" while "S" signifies "static". The directly connected devices specified through what physical port the connection was made, and the static connections showed the first "hop" to access an IP address.
# Problems and Troubleshooting
I didn't have any large issues, however I used the pattern of the network to decipher how the `ip route` should be executed for router 3, which required some short notes.
# Tech Journal Questions:
### How do you enter "config mode" from the command-line interface of a router? 
Within the CLI, input `enable` followed by `config terminal`. This should allow you to input in config mode, thus enabling you to manually instruct the routers where to send certain packets.
### How do you enter a static route through the command-line interface (i.e., what command do you use, and what information does the command include?)
After you are in **config mode** (see previous), you would enter `ip route` followed by the network you are trying to reach, the subnet mask, and finally the IP of the next hop. For example: `ip route 129.170.60.0 255.255.254.0 153.104.1.2`.