## WORK IN PROGRESS - COME BACK LATER

### Connecting Mobiflight to MSFS2020 from a Remote PC

It is possible to run Mobiflight in a different PC than the one running the MSFS2020 simulator.  This can be achieved by establishing a remote IPv4 communication channel between both PCs using Simconnect.

### PC Running MSFS2020 


### PC Running Mobiflight Remotely
1. Create a file in the mobiflight installation folder and call it `SimConnect.cfg` 
2. inside the file add this

   `[SimConnect]`

   `Protocol=Ipv4`

   `Port=500`

   `Address=192.168.1.10`

