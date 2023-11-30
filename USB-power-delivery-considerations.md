This information was provided by @komp in the Discord Hardware channel

So there are multiple reasons why you won't be able to get more than, the 800mA. The first part of the answer lies in the board design itself. It looks like the design is the exact same as for all Pro Megas, just with a different receptacle here. It is just made for this amount of current. The copper traces, the parts, everything... and therefore there is a fuse rated at 800mA that trips if you draw more. It's a protection feature, so it doesn't catch fire and burns down your house. It also protects the board to some extent, but I wouldn't rely solely on a fuse for that purpose.
That's the first part. Next is a lesson on USB, that others might find useful, too.

First of all, USB is complicated. The specifications aren't entirely straightforward and sometimes contradict themselves. 
We have to differentiate between the plug/receptacle specification (USB-A, USB-B, MircoUSB, USB-C...) and the actual USB specification. The plug specification doesn't make any statement on the current that you can get from it.
Then there's the USB specification and now it gets interesting.
The first thing we need to accept is that not you, or your device, decides, how much power it gets. It's the host's (your computer) decision. Always.
Most devices we use are USB 2.0 devices. USB 2.0 has a current capability of 100mA. Yes, 100mA. That's the current the host must provide to every device. You probably thought of 500 or 900mA, right? Well... The device can indicate to the host that it needs more (or is capable of handling more). In this case the host can provide max. 500mA for USB 2.0, but it doesn't have to necessarily. Remember it's the host's decision. This process is called enumeration and it's a very complex thing that happens in the first milliseconds when you plug in a USB device. And it is the device's responsibility to monitor the current availability and adjust its current draw. That's why it's complicated to design USB devices. 
The same applies to USB 3 or whatever you want to call it (the USB implementers forum changed the naming scheme of USB 3 more than once). Here you get 150mA/900mA after enumeration. 
And then there's USB C... stand by, I'm reaching Discord's character limit, new message.

USB C is - first of all - a connector specification and does not indicate the amount of power you can get from it. Or does it? 
Well, there's one exception called USB Type C current. It's rated at 15W, hence 5V/3A. It only works when both the host and the device use USB C connectors. And again here: the host decides if you can get 3A, not the device. 
USB C devices can be USB 2.0 or USB 3 devices, limiting their current to 500mA and 900mA. 
And then there's USB Power Delivery. Under certain circumstances you can get more than 5V from a host (precisely we're not speaking of hosts and devices anymore, but of UFPs and DFPs - Upstream/Downstream Facing Ports). That is, if you use an active cable with built in electronics to indicate that the cable is capable of higher power. In addition, also the DFP and the UFP must indicate their capability and negotiate the power supply rating. With this protocol and under the right circumstances you can get up to 200W from a USB port. But that's a different story and we're already too deep in the rabbit hole.
Last but not least, you might be wondering why your USB wall charger can deliver 5V/2.1A through a USB A or MicroUSB port. The answer is simple: because it's a wall charger. It's not a host. There is no data communication taking place. It's kind of an abuse of the USB specification, the industry has de facto established their own standard. 
But all of these applications are outside of the specification and therefore never guaranteed to work. 
Ok, that's it. And that was just the tl;dr version of it. Hope you made it to the end. 

