# Lab Summary
The goal of this lab is to configure a network of virtual LANs in order to demonstrate an understanding of their uses and limitations.
# Useful Commands and Instructions
When configuring the VLANs, it is important to pay close attention to which ports are being assigned, and to ensure that the VLAN names are consistent in order to ensure connectivity.
# Problems and Troubleshooting
I did not face any troubleshooting issues during the completion of this lab.
# Tech Journal Questions:
### How do you create a VLAN on a switch?
When in Packet Tracer, click on the desired switch. On the sidebar, there is an option labelled _VLAN Database_ under the _Config_ tab. On this page, you have two entry fields, the name and number of the VLAN. Once you input the desired information (make sure it is consistent on all switches).
### How do you configure an access port on a switch?
Go to the ports and change the VLAN number to match the desired VLAN (when looking at connections to devices make sure to select **Access Port** and only select the desired option.
### How do you configure a trunk port on a switch?
For the ports connecting switches, you will change that selection to **Trunk Port**, and ensure that the VLAN connections are all selected (in this case there were also default ports included which did not need to be adjusted). Note that if the switch is connected to more than one other switch that you also repeat the process for the other accompanying ports as well.