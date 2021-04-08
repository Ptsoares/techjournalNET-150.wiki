# Lab Summary
The goal of this lab is to configure a network of virtual LANs in order to demonstrate an understanding of their uses and limitations. (Builds upon part 1 of the lab)
# Useful Commands and Instructions
In order to enter the **config interface** mode in the CLI in Packet Tracer, you do the following: Example is "config-interface" mode for Interface FastEthernet0/4: Input
`config terminal`
`interface FastEthernet0/4`
# Problems and Troubleshooting
I did not encounter any troubleshooting issues while working on this assignment.
# Tech Journal Questions:
### What is required for devices on different VLANs to ping each other?
In order for devices on different VLANs to ping each other, there needs to be a default gateway through which the packets can be sent (since the VLANs are treated as separate networks even if they share the same physical hardware). In this lab, this was achieved by connecting the switches to a router which acted as the default gateway for all three VLANs.