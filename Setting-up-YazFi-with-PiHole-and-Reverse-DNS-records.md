**To be very clear: this document is more of a reference guide than a tutorial/how-to.** While there will be some tutorial-like elements, a lot of people have put in a lot of work to share their software, firmware, scripts, and knowledge. This document is not intended to detract from any of that, but to provide references to them, and occasionally some of my personal insight.  Where possible, I would highly recommend supporting the efforts of those individuals or groups by donation, links, and/or saying thanks on the various platforms in the links.

It is also worth noting that there are likely multiple ways to accomplish what was done here, this is simply the process that I used for my network, and it worked well for me.

With that said, let’s begin. 

## Assumptions
I am moving forward with the assumption that you already have the following:
* An Asus router running the minimum version of [Asuswrt-Merlin](https://www.asuswrt-merlin.net/) required to work with YazFi (see Supported Models, and Firmware versions)
* A Pi-hole supported device/docker container with [Pi-hole](https://pi-hole.net/) installed
* A basic knowledge of the Linux command line (file structure, nano)
* A very basic understanding of Networking (i.e. knowing what a MAC address is, and what an IP address is)
* A willingness to break some stuff while you get this working

Before you begin the following steps, this is a good time to ensure that you have a **Domain Name** set up under your **LAN->DHCP** settings if you haven’t already, as the Pi-hole will need this to be specified to recognize device names for ARP information instead of just IP addresses.  This is customizable, to a large extent. Using something simple like “lan” or “local” is pretty common.

## Pointing the Router to Pi-hole DNS
### NOTE: You should not use DNS-over-TLS (DoT) - it will hide the contents of DNS requests from the Pi-hole.  I will link to a method to use DNS over HTTPS (DoH) in the Pi-Hole at the end of this document, if you wish to use that feature.

There are a few ways that you can accomplish pointing your router to the Pi-hole, depending on your use case.  If you only want a few devices to use Pi-hole, you could certainly assign their DNS manually and call it good.  Regardless of which method you choose, you should ensure that you set the **Advertise router's IP in addition to user-specified DNS** to _No_ in the **DNS and WINS Server Setting** in the  **Advanced Settings->LAN->DHCP Server** section of your router's settings (see [this post](https://www.snbforums.com/threads/yazfi-enhanced-asuswrt-merlin-guest-wifi-inc-ssid-vpn-client.45924/page-58#post-570628))

If you want have Pi-hole as the default DNS server, but be able to manually alter that on a per-device basis, you could either:
* Use the Pi-hole IP address(es) in your router’s DHCP DNS Server Settings (found under **Advanced Settings** in **LAN->DHCP**)
* Use a **DNSFilter** exception (using the _No Filter_ option) after following the instructions below

### OR 

You can force traffic through the Pi-hole (making exceptions, as desired) by using **DNSFilter** in your router’s settings (found under **Advanced Settings** in **LAN->DNSFilter**). There is a great guide for how to set this up [here](https://www.reddit.com/r/pihole/comments/dfm5j4/guide_for_asuswrtmerlin_users_with_screenshots/).  Exceptions can be made to bypass the filter by adding devices, by their MAC address, to the **Client List** area and setting to **No Filter** or another DNS server from the list. It should be noted, however, that the Guest Networks set up through YazFi may bypass this setting (see [this post](https://www.snbforums.com/threads/yazfi-enhanced-asuswrt-merlin-guest-wifi-inc-ssid-vpn-client.45924/page-58#post-570464)), so when configuring your Guest Networks, be sure to explicitly assign your Pi-hole's DNS address(es) there, too.

If you intend to assign IP reservations to any of the devices on your YazFi subnets, or have any devices that do not broadcast a hostname and cannot be configured to do so, this might be the easiest time to gather up their MAC addresses because once the devices are joined to the Guest WiFi subnet(s), they will no longer appear in the **Network Map** (as of this writing).  While there are other ways to accomplish this after joining devices to the Guest Network(s), now is probably the easiest time to do so.

Next, in the Pi-hole administration interface, go to **Settings->DNS**. Under **Interface listening behavior**, select **Listen on all interfaces, permit all origins** (see [this link](https://www.snbforums.com/threads/asus-rt-ac86u-running-merlin-guest-network-setup-with-local-dns-pihole.55734/) for why), then under **Advanced DNS Settings**, check **Use Conditional Forwarding**.  Enter your router’s IP address and the domain used by your router’s DHCP settings.

After completing these steps, it’s a good idea to reboot your router just to ensure that any connected devices are forced to renew their connections and network settings.

If all has gone well, at this point, you are able to access the internet, and can see the traffic routing through the Pi-hole via its query logs.

## Install and Setup YazFi Guest Network(s)

Follow the installation and setup instructions in the ReadMe on the main YazFi github page [here](https://github.com/jackyaz/YazFi).  

While it is entirely possible to set up the YazFi Guest Network via the web UI of your router, I recommend using an SSH connection and the script’s setup to do so initially.  My anecdotal experience is that it’s quicker and doesn’t take down non-guest WiFi connections like the UI does when applying settings.

## A Note on DHCP Reservations
Firstly, it is worth noting that there is a difference between a _static IP address_ and a _DHCP reservation_.  The former is set at the client interface level (i.e. your device's WiFi or ethernet NIC); the latter is assigned when your device _requests_ any address from the DHCP server (meaning it is not independently aware of a set IP address, it's merely asking the DHCP server for one), and the DHCP server has set aside an IP that it will only assign to that interface's MAC address.

For instructions on setting up name resolution with static IP addresses, refer to bennor's instructions [here](https://www.snbforums.com/threads/yazfi-enhanced-asuswrt-merlin-guest-wifi-inc-ssid-vpn-client.45924/page-57#post-564713).

If you intend to use reserved IPs and/or custom hostnames to clients that will be on the YazFi subnets, the appropriate place to do that will be in the file located at _/jffs/scripts/dnsmasq.postconf_ from an SSH connection to your router (you will likely need to create this file using a text editor like nano, vi, etc.), and **ensure that it is set to allow execution once done editing it by entering the command "_chmod 0755 /jffs/scripts/dnsmasq.postconf_" in the SSH connection's command line**.  

These entries should be added here instead of _/etc/dnsmasq.conf_ because the latter will be overwritten anytime you reboot the router. For format and instructions, refer to bennor's excellent write-up [here](https://www.snbforums.com/threads/yazfi-enhanced-asuswrt-merlin-guest-wifi-inc-ssid-vpn-client.45924/page-32#post-473403).  An example usage is:
```
#!/bin/sh
source /usr/sbin/helper.sh
CONFIG=$1
#Set IP reservation
pc_append "dhcp-host=[MAC ADDRESS],[DESIRED HOSTNAME],[DESIRED IP ADDRESS]" $CONFIG

#Set Hostname
pc_append "dhcp-host=[MAC ADDRESS],[DESIRED HOSTNAME]" $CONFIG
```
_Do not include the brackets in your actual assignments._

**It is a good idea to backup any settings you place here to a file located somewhere off of your router, like on a USB stick, in case you ever need to do a factory reset**

## Subnet Name Resolution/rDNS settings for LAN clients

A final step in getting rDNS (reverse DNS) resolution for _IP Reservations_ is to add a config file to your Pi-hole device.  This step is optional, and may not be necessary in your network environment.  It was in mine in order to get reverse DNS lookups and host names to appear instead of IP addresses to appear in Pi-hole's logs, but others have reported everything working fine without following this next step.

Create a new file in /etc/dnsmasq.d following the naming convention as specified [here](https://discourse.pi-hole.net/t/things-you-can-do-with-dnsmasq/2595).  In my setup, all I needed to do was add the following entries to a file named _10-subnet-dns.conf_  (I’m using 3 subnets, the default 192.168.1.x, and YazFi Guest Networks 192.168.2.x and 192.168.5.x):

```
server=/2.168.192.in-addr.arpa/192.168.1.1
server=/5.168.192.in-addr.arpa/192.168.1.1
```
**As always, any custom files that you change should be backed up somewhere off the device.**

So what, exactly, does this step do?  It tells your DNS server (Pi-hole) that it should have access to specific subnets (note the subnet values are IP address in reverse, e.g. /2.168.192 examines the full 192.168.2.X range's ARP records from the router's address).  In my environment, I was unable to perform reverse DNS lookups (_nslookup [IP Address]_) without either doing this, or writing out an exhaustive list with an entry per device, and my Pi-hole's query log and "Top Clients" graphs only showed IP addresses, and not hostnames.

## Completion

It might be a good idea to reboot/restart both your router and Pi-hole device at this point, and if all went well, you now have your subnets set up with Pi-hole acting as the DNS server.

## Further Privacy: 
DNS over HTTPS (DoH)
There has been some debate regarding how much privacy DoH provides, but if you want it for all requests sent from your Pi-hole, and are OK with using Cloudflare as your name provider, I found the following guide to be extremely helpful in setting up 

DoH:
[https://docs.pi-hole.net/guides/dns-over-https/](https://docs.pi-hole.net/guides/dns-over-https/)

DoH or Dnscrypt (dnscrypt-proxy 2):
[https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0](https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0)

Unbound:
More documentation explains how to setup with Unbound.
[https://docs.pi-hole.net/guides/dns/unbound/](https://docs.pi-hole.net/guides/dns/unbound/)

Stubby(DoT):
Install stubby stub resolver **sudo apt install stubby** . Configure the .yml file with a listening address and port that Pi-Hole can use along with your favorite DoT servers. (There are several guides across google for compiling stubby for those who wish to have the latest version.) 