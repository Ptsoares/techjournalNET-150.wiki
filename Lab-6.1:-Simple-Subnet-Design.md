# Lab Summary
The goal of this lab is to create equally sized subnetworks and ID the four major components of the subnet: (subnet mask, subnetwork address, broadcast address, and available host range)
# Useful Commands and Instructions
Remember that the number of bits to fulfill the number of subnets relies on the binary format (ex. if you make four equal subnets you need two bits, because two bits has four combinations of ones and zeroes (00,01,10,11))
# Problems and Troubleshooting
On my initial quiz attempt I misinterpreted the bits question, and once I looked over the instructions again I was able to correctly answer the question and better understand how the interaction worked.
# Tech Journal Questions:
### If you must support X equal-sized subnets, how many bits do you need in your subnet ID?
When making x-equal sized subnets, you simply need to consider how many combinations of 1's and 0's there are for each additional bit included: 1 bit has 2 combinations- 0 and 1. 2 bits has four combinations- 00,01,10,11. 3 bits has 8 combinations- 000,001,010,011,100,101,110,111. What this tells me is **Y = 2^X** where** X is the number of bits** and **Y is the number of equally sized subnets**.