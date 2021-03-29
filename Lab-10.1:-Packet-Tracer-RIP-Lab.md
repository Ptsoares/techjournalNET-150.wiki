# Lab Summary
The goal of this lab is to help build a better understanding of the RIP v2 protocol (a form of dynamic routing) and configure using RIP in a simple network.
# Useful Commands and Instructions
In order to setup the CLI to use RIP v2 you need to enter the following commands, in order, for each router you configure: `enable`, `config terminal`, `router rip` `version 2`, and then to utilize the command itself you would enter the command `network` followed by the network you wish to share (a connected network on the router). For example: `network 192.168.30.0`. It is also important to remember that using the command `show ip route` (after exiting config mode by entering the command `exit` twice) will give you a routing table to confirm that the table is updated properly and that the RIP command was successful.
# Problems and Troubleshooting
In this lab I did not face any issues regarding troubleshooting, I was able to complete the lab with the information provided and did not have any issues locating the tools/functions within Packet Tracer.
# Tech Journal Questions:
### How do you enable RIPv2 on a router?
In order to setup the CLI to use RIP v2 you need to enter the following commands, in order, for each router you configure: `enable`, `config terminal`, `router rip` `version 2`, and then you can enter commands to broadcast networks. (See "Useful Commands and Instructions)
### What networks should a RIP-enabled router advertise?
The networks which are attached to a router should be advertised using RIP v2. In the lab for example, R2 had 2 connected networks with which to send information through, 192.168.30.0 and 10.10.20.0. Therefore, RIP v2 was used by entering the command `network 192.168.30.0` and `network 10.10.20.0`.
### What command do you use to advertise a network?
`network` followed by the desired IP address.
### How do you view the PDU details of a packet in Simulation Mode?
In Packet Tracer, there is a **Simulation Panel** which has an **Event List**. In this list, there are the packets (which can be filtered), and you can access the PDU details by double-clicking on the desired packet. From there there are three tabs, in our case we selected _Inbound PDU Details_.