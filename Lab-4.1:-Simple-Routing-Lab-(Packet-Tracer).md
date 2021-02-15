# Lab Summary
In this lab, a routed network is configured with the focus of observing layer 2 (Network Layer) header changes through routing, and understanding the goal of the default gateway.
# Useful Commands and Instructions
In this lab only the `ping` command was used, however there are multiple valuable instructions located at the bottom of the page in the section 'Tech Journal Questions'. For more information on the `ping` command, please consult the first lab entry (1.1).
# Problems and Troubleshooting
Initially I was viewing the incorrect packet when examining the packet entering the Multilayer Switch, and that created some confusion regarding identifying the MAC addresses. After consulting with my professor, we clarified where to look and thus resolved the misinterpretation. Apart from that the lab went smoothly.
# Tech Journal Questions
## How do you set the gateway address on a workstation in Packet Tracer?
To set the gateway for a PC, select the Config tab, and then select 'Settings' in the sidebar. Enter the gateway IP in the 'Gateway' field (ensure that the 'Static' button is selected).
## How do you set the IP and subnet mask on different interfaces of a multilayer switch?
Click on the multilayer switch, select the 'Config' tab in the window that appears, and then pick the 'FastEthernet' interface that you want to configure. Ensure that the IP address' and the default gateway's correspond to the gateway IP's defined.
## How do you enter simulation mode in Packet Tracer?
In the lower right-hand corner of the screen, there is a button labelled 'Simulation'.
## How do you set which types of packets you want to see in Simulation Mode?
Select the button 'Show All/None' at the bottom of the Simulation Panel and then select 'Edit Filters' to isolate which specific packets you are looking for.