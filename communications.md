Communications System
=====================

The communication system consists of the UDOO's WiFi module. This wireless interface is
configured to act as an access point (AP) using hostapd, an AP and authentication server,
and dnsmasq, a lightweight DHCP server. An AP was favoured over an ad-hoc network because
of its compatibility with many devices, thus allowing for easier development and testing.

The hostapd configuration file determines the parameters for the AP:

	/etc/hostapd/hostapd.conf
	
The network interface config file is used to assign the hostapd config profile:

	/etc/network/interfaces
	
The dnsmasq config file determines the address pool and leasing schemes:

	/etc/dnsmasq.conf
	

If internet access is required on the UDOO, see the note below.

Connecting to a wireless access point from the command-line
-----------------------------------------------------------
Add the following to `/etc/network/interfaces`.

	auto wlan0
	iface wlan0 inet dhcp
	wpa-essid <NETWORK_SSID>
	wpa-psk <NETWORK_PASSWORD>
	
Acquire an IP address:

	sudo dhclient -v wlan0
	
A restart of the UDOO may be required.


* To obtain a list of networks within range:

	$ sudo iwlist wlan0 scan
 

