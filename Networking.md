# Networking and technical basics

## Network fundamentals

Before installing and running PS3 you should get an overview of the network topology. The Playstation 3 communicates with your computer. If one wants to see web content like YouTube videos an internet connection is required. Most used technology for accessing the internet is an [ADSL][1]\- or [cable-internet][2]-connection. You connect the socket with a modem (ADSL or cable) which will later do the dial in. The modem can be connected directly to the computer. Most people use a WLAN-[router][3] to connect. The router is then a gateway to the internet for PS3 and your computer.

![topology_ps3.jpg][4]

### WLAN

In most [WLAN][5]-routers nowadays there is an integrated modem and WLAN-[accesspoint][6]. The PS3 and notebooks both have integrated WLAN-[NIC][7]s and can therefore communicate via WLAN when logged in into the access point. The integrated WLAN network card of PS3 is compatible to standard 802.11 b/g. This means a maximum network speed of 54Mb/s. To log in into the WALN-access point you need the following information:

  * WLAN network name ([SSID][8])
  * WLAN network password ([PSK][9])
  * encryption standard ([WPA][10], [WPA2][11])
  * radio channel / frequency

All these settings are defined on your WLAN router / access point. If there are a lot of WLAN-networks in your range try to change to a radio channel with the biggest frequency distance regarding the other channels. Otherwise you may experience poor network quality and speed. Another quality factor is having walls with much ferroconcrete.

You can reach an average speed of 35Mb/s. For streaming HD videos this might be not enough.

### LAN

The biggest advantage of [LAN][12] (wired connections) is its maximum bandwidth of 1000 Mb/s. One big disadvantage is you have to wire all devices, so you need physical access. The devices (router, computer, PS3) have to be wired with [Cat5e][13] S/FTP with RJ45-plugs. All devices have to be connected to your router integrated switch. Of course you can extend the switch ports of your router with an uplink to an external [switch][14]. If your router switch ports are 100 Mb/s you can tune up maximum speed with an external 1000 Mb/s switch. The link speed and duplex mode should be handled automatically via [autonegotiation][15]. Sometimes it does not work correctly and you have to change settings on your computer by yourself.

Example screenshot for changing linkspeed and duplex mode in Windows XP:

![autonegotiation.jpg][16]

### DLAN

If it is not possible to wire your devices but you need a higher network transfer rate there is a solution available called DLAN, also known as powerLAN. In this case you use your power line for sending data across it. Market leader for this technology is [devolo][17]. You can get DLAN adapters with up to 200 Mb/s.

There are new 1000 Mb/s powerline adapters available from Belkin!

### TCP/IP, DHCP, ICS, DNS and firewall

The router is default gateway for all devices in your home network. The communication is done via [TCP/IP][18] protocol. In such a network every device needs an identifier called [IP-address][19]. More than one program on your PC can use network at the same time. Therefore these programs also use an identifier called [port number][20]. PS3 media server uses port 5001 as default. You can change that if it is already used by another software. Your home network is a [private network][21] and therefore uses special IP-addresses. The IP range is limited by the so called [subnet mask][22] (e.g. 255.255.255.0). Because nobody can memorize a large numbers of IP addresses (like 74.125.67.100 for google.com) you need another network service called [DNS][23] which translates IP addresses into domain names and vice versa. The router forwards DNS requests to a DNS server of your provider and sends the answer to the requesting device.

Setting up an IP-network is not a simple task. There was also a need for automation. [DHCP][24] solves this issue. Your router has an integrated DHCP server which sets up every network device (PS3 or computer) automatically. Do not use DHCP and internet connection sharing ([ICS][25]), a windows feature, at the same time. ICS has to be deactivated.

It is possible that your computer has more than one network card built in. If you use virtualization software (VMware, Virtualbox, etc.) additional virtual NICs are created.

![netzwerkverbindungen.jpg][26]

For security reasons a [firewall][27] is integrated in your router. The firewall restrics communication with the internet. Most router integrated firewalls do not restrict communication in your local network. It is also possible that there is a personal firewall software running on your computer. To get UMS running you have to open port 1900 (UPnP discovery) and 5001 (UMS). If you change the port for UMS in configuration you have to change your firewall settings as well.

### UPnP

Windows only discovers UPnP devices in your home network when [SSDP][28] service is running. Here is a Microsoft knowledge base article on [how to enable SSDP][29].

![ssdp.jpg][30]

### General advices  
UMS and the renderer(s) need to be on the same network, and also on the same IPv4 subnet. It won't work with IPv6 only, but dual IPv4 and IPv6 should work. Some people have trouble with the "same subnet" part because they don't know enough about networking, but it basicly means that there can't be a router "between" UMS and the renderer. If UMS is connected with wired network and the renderer(s) with wireless, there's often a wireless router between them that doesn't forward the signals they need to detect eachother. Many wireless routers can be run in "bridged", "transparent" or "access point" mode. If run this way, they won't operate as a router and won't block the signals. Likewise, a firewall on the computer running UMS is a common cause for trouble, or the "Stealth mode" that block multicast for the macOS users.

If the network is working properly, UMS and the renderer will find each other within a few seconds, usually as soon as you've started UMS. If you have to wait more than 30 seconds, your network is probably configured wrong (with a router or firewall between them only letting some signals through). Some times the signals will travel one way but not the other, which can lead to detection working some times only, or that you have to turn things on in a particular order for them to discover each other. All this is an indication of an improperly configured network. UMS doesn't define the "rules" for how the network must be configured to work, it's in the UPnP/DLNA protocols themselves and apply to all eqipment that rely on this to communicate.

* * *

  * Next: [SSL issue][32]
  * Previous: [Introduction][31]
  * Top: [Index][33]

   [1]: http://en.wikipedia.org/wiki/Adsl
   [2]: http://en.wikipedia.org/wiki/Cable_internet
   [3]: http://en.wikipedia.org/wiki/Router
   [4]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/topology_ps3.jpg
   [5]: http://en.wikipedia.org/wiki/Wireless_LAN
   [6]: http://en.wikipedia.org/wiki/Access_point
   [7]: http://en.wikipedia.org/wiki/Network_card
   [8]: http://en.wikipedia.org/wiki/SSID
   [9]: http://en.wikipedia.org/wiki/Pre-shared_key
   [10]: http://en.wikipedia.org/wiki/Wpa
   [11]: http://en.wikipedia.org/wiki/Wpa2#WPA2
   [12]: http://en.wikipedia.org/wiki/Local_area_network
   [13]: http://en.wikipedia.org/wiki/Category_5_cable
   [14]: http://en.wikipedia.org/wiki/Network_switch
   [15]: http://en.wikipedia.org/wiki/Autonegotiation
   [16]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/autonegotiation.jpg
   [17]: http://www.devolo.com/consumer/dlan-mains-supply-network-fastest-200-mbit.html
   [18]: http://en.wikipedia.org/wiki/Tcp/ip
   [19]: http://en.wikipedia.org/wiki/Ip_address
   [20]: http://en.wikipedia.org/wiki/Port_number
   [21]: http://en.wikipedia.org/wiki/Private_network
   [22]: http://en.wikipedia.org/wiki/Subnet_mask
   [23]: http://en.wikipedia.org/wiki/Domain_Name_System
   [24]: http://en.wikipedia.org/wiki/Dhcp
   [25]: http://en.wikipedia.org/wiki/Internet_Connection_Sharing
   [26]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/netzwerkverbindungen.jpg
   [27]: http://en.wikipedia.org/wiki/Firewall (Firewall)
   [28]: http://en.wikipedia.org/wiki/Simple_Service_Discovery_Protocol
   [29]: http://support.microsoft.com/?scid=kb%3Ben-us%3B941206&amp;x=13&amp;y=8
   [30]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/ssdp.jpg
   [31]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Introduction
   [32]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/SSL-issue
   [33]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Index
  