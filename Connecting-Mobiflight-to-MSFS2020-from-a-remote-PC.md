## WORK IN PROGRESS - COME BACK LATER

### Connecting Mobiflight to MSFS2020 from a Remote PC

It is possible to run Mobiflight in a different PC than the one running the MSFS2020 simulator.  This can be achieved by establishing a remote IPv4 communication channel between both PCs using Simconnect.

### In the PC Running MSFS2020 

1. Edit the file named `Simconnect.xml`.  This file is located in the folder `C:\Users<user_name>\AppData\Local\Packages\Microsoft.FlightSimulator_8wekyb3d8bbwe\LocalCache` if you are running the MS Store version of MSFS2020.  If you are running the Steam version, the file will be located in `C:\Users<user_name>\AppData\Roaming\Microsoft Flight Simulator`

2. There are three Simconnect.Comm sections in this file. Select the one that says `<Protocol>IPv4</Protocol>` and now change the `<Scope>` from `local` to `global`

![image](https://user-images.githubusercontent.com/86563553/159312837-3226ba5f-68bb-4329-8e42-c8353cda51d2.png)

3.  Save this file and restart MSFS2020.

### In the PC Running Mobiflight Remotely

1. Create a file in the Mobiflight installation folder and call it `SimConnect.cfg` 

2. inside the file add this

   ``[SimConnect]`

   `Protocol=Ipv4`

   `Port=500`

   `Address=192.168.1.10``

   Note the Address is the IP address of the PC running the simulator.  The port number should be open in the Windows Firewall config.

3. Because Mobiflight expects to find the simulator running with a process called `FlightSimulator.exe` in the same PC, we need to fool Mobiflight by having such named process running.  To do this, locate the file `hwinfo.exe` copy it and rename the copy `FlightSimulator.exe`

4. Run this FlightSimulator.exe file

5. Start Mobiflight.  You should be able to see the Simconnect indicator with green checkmark.

The Windows Firewall may need to be disabled in both PCs.

For more information see the following links:

[https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_CFG_Definition.htm](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_CFG_Definition.htm)

[https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_XML_Definition.htm](https://docs.flightsimulator.com/html/Programming_Tools/SimConnect/SimConnect_XML_Definition.htm)
