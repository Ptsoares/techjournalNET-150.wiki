# Lab Summary
The purpose of this lab is to see how MAC addresses play into local area network communication, see the address resolution protocol, and begin working with the Wireshark application.
# Useful Commands and Instructions
`ipconfig /all` is the fastest way to determine your default gateway on a Windows computer, by entering the Command Prompt and entering this into the terminal. There weren't any other commands used in the terminal for this lab, however it is helpful to note that the filter feature on Wireshark makes the process of locating a specific packet, if you know what internet protocol to filter out.
# Problems and Troubleshooting
When I pinged the instructor IP address in the command prompt, I inspected the capture in Wireshark and noticed that the MAC addresses hadn't changed. I tried the process again to ensure that it wasn't the incorrect IP address being pinged, and I looked in the capture and saw that the destination was in fact the correct IP address, however the information given only provided me with the communication between my computer and the router. After discussing this with the instructor and taking notes on the lecture this eventually made sense, because the router was the first place the packet has to be sent on the way to the different IP, as it does not share the same LAN.
# Tech Journal Questions:
## How did you find the Ethernet interface to use for Wireshark?
I knew that I had a wireless network connection, so I figured I'd be using Wi-Fi. The graphs outlining network activity on Wireshark confirmed this assumption, and I selected Wi-Fi because it had the most activity.
## Did you use any filters to find your ping packets?
Entering the internet message control protocol or **imcp** in Wireshark, which is the protocol used for pings, made it easier to find the desired packets as opposed to searching through hundreds of various packets. 
## Where did you find the MAC addresses within the network packets?
The MAC addresses were located underneath the Ethernet header, specifically the first two rows when selecting the dropdown arrow. They were located at the end of the line in parenthesis.