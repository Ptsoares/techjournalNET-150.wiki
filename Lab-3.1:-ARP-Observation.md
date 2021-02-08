# Lab Summary
This lab focused on the **Address Resolution Protocol** or ARP, and the way that the 2nd and 3rd layer of the OSI model interact. The lab also demonstrated how ARP works, and the significance of broadcasts and the interactions between devices on a LAN.
# Useful Commands and Instructions
This lab utilized a couple of commands to efficiently execute a couple of processes, they are as follows:
`ipconfig /all` was used to identify the **Default Gateway**
**`netsh interface ip delete arpcache`** was the primary command used in this lab to clear the ARP Cache.
# Problems and Troubleshooting
With this lab I wanted to figure out how to refresh the Wireshark program and record new packets while still capturing on the WiFi. To figure this out I consulted my instructor who then demonstrated the easiest way to do so. I also had some issues initially when trying to find the correct packets to examine, and I was able to find them after filtering for ARP packets by looking for communications from my computer broadcasting to the network asking for the default gateway (10.0.0.1).
# Tech Journal Questions:
## How to open an Admin Command Prompt
In Windows 10, you can open the command prompt as an administrator by selecting the search bar and typing _cmd_ into it. When the Command Prompt is shown, select the option **"Run as Administrator"**. You should be prompted by the computer to allow or deny the service to make changes to the computer, click **"Accept"**. This will then launch the Command Prompt with admin access.
## How to clear the ARP cache
When in the command prompt as an administrator, enter the command shown above in _Useful Commands and Instructions_, `netsh interface ip delete arpcache`. This will clear the ARP cache for you.
## How can you filter a packet capture in Wireshark to view just ARP packets?
In Wireshark there is a search bar above the packets that allows you to filter the results shown beneath. Here you can enter protocols into the search bar so that you only need to look through the packets relevant to the protocol you are searching for.
## Any other Wireshark info that is useful
The fin icon in the upper left-hand corner allows you to start a new packet capture from within the application, using the same focus. You can choose to save or discard the previously captured packets.
## Any issues you ran into and how they were resolved
See _Problems and Troubleshooting_.
