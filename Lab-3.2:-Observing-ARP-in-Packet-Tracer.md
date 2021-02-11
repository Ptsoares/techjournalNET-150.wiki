# Lab Summary
Use packet tracer to better understand how the **Address Resolution Protocol** and Ethernet work, and understand the relationship between the two protocols. This will happen by simulating a small network that uses ARP and doing frame analysis.
# Useful Commands and Instructions
**`arp -a`** can be used to bring up the arp table, and any entries that might be there.
In the Switch Command Line Interface (CLI), inputting `enable` allows the user to become a root user, and then view the CAM table by inputting `show mac-address-table`. (Also see Tech Journal Questions)
# Problems and Troubleshooting
I did not face any issues when working on this lab, all of the tools and techniques went smoothly.
# Tech Journal Questions:
## How do you assign IP addresses and subnet masks to PCs in Packet Tracer?
Within Packet Tracer once you have a PC in the simulation, you can assign IP addresses and subnet masks by clicking on the desired PC and navigating to the "Config" tab. From there you select the option labelled "FastEthernet0" and halfway down the page you will see textboxes where the IP address and subnet masks can be assigned.
## How do you enter admin mode on the CLI in Packet Tracer?
When viewing the CLI in Packet Tracer (for example on the switch), you can change to administrative use by inputting `enable` within the interface, which then makes you a root user. You can confirm this by checking for the presence of a pound sign (#) where the user inputs entries.
## How can you view the MAC address table from the CLI in Packet Tracer?
After entering admin mode within the CLI in Packet Tracer, you simply input `show mac-address-table` into the interface, and the CAM table is shown. (Also see useful commands and Instructions)