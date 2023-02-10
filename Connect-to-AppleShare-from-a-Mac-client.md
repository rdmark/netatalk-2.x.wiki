# Connect to AppleShare from a Mac client
This section provides some pointers to how to connect to the AppleShare server provided by Netatalk.

## AppleTalk
AppleTalk is compatible with the oldest version of the Macintosh System Software that supported networking, as well as network enabled Apple II and Lisa systems, up until Mac OS X 10.8.

AFP over classic AppleTalk (DDP) is plug and play, with available servers detected automatically if the ```atalkd``` daemon is running and has registered the AFP server.

On System 6.0.x and later, open up Chooser and select AppleTalk. The file server should be detected automatically.

On Mac OS X 10.8 or earlier, open the Finder and select Network from the left drawer. The file server should be detected automatically. 

## TCP/IP
AFP over TCP (DSI) can be used on Mac OS 7.1 and later. Mac OS 8.1 and later supports AFP over TCP out of the box, but on older versions you need to install [AppleShare Client 3.7.4](https://macintoshgarden.org/apps/appleshare-client-372) (or later.) You may also need to install [Open Transport 1.3](https://macintoshgarden.org/apps/open-transport-13-gold-master) if a compatible version of OT is not already installed.

Mac OS X 10.0 onwards supports service discovery for AFP over TCP, but in Classic Mac OS you have to enter the IP address to the AFP file server manually in the Chooser.

Note that the AppleShare Client 3.7.4 installer will refuse to install on a 7.1 System, so you will have to copy the AppleShare extension over manually.

## Mac Emulators
The AFP server can be accessed also from within a Mac emulator with a network bridge, such as Basilisk II.

In Basilisk II, make sure you configure the emulator with the slirp or tap network interface, and install the AppleShare Client / Open Transport software on the emulated system as instructed above. In the TCP/IP control panel, configure DHCP and make sure you can ping the host with OTTool or similar utility. At this point, you should be able to reach the shared drive through TCP, or even AppleTalk if you choose the tap interface.