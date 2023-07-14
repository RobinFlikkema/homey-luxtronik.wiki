This page describes some decisions made in the Homey App for Luxtronik devices

# Discovery
Most important for devices is being able to discover them. At the time of writing, Homey support three types of discovery for network based devices (MAC, mDNS-SD and SSDP).
Sadly Luxtronik devices do not support mDNS-SD and SSDP (this is confirmed by distributors of Alpha Innotec). This leaves MAC-based discovery.
## MAC Discovery
MAC Discovery is currently not implemented due to the following reasons:
* MAC Ranges of these devices are unknown
* The Luxtronik controller does not respond to broadcast pings; And this seems to be the only way Homey does MAC-based discovery.