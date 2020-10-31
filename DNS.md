# Name

* `resolver.tiar.app`

* `IPv4: 174.138.21.128 port 53 or port 5003`

* `IPv6: [2400:6180:0:d0::5f6e:4001] port 53 or port 5003`

## Table of Contents

* [Features](#features)

* [Mikrotik](#mikrotik)

* [Ubnt EdgeOS](#ubnt-edgeos)


## Features

* Filter: Ad, Ad-tracking and Malware (Adblock)

* DNSSEC Validation

* No logs

* Free

## Mikrotik

In `/ip firewall nat`

`add chain=dstnat action=dst-nat to-addresses=174.138.21.128 to-ports=5003 protocol=tcp dst-port=53`

`add chain=dstnat action=dst-nat to-addresses=174.138.21.128 to-ports=5003 protocol=tcp dst-port=53`

https://wiki.mikrotik.com/wiki/Force_users_to_use_specified_DNS_server

## Ubnt EdgeOS

`eth0 = WAN interface`

`eth1 = LAN interface`

Enter configuration mode

`configure`

Set DNS IP `174.138.21.128` and Port `5353`

`set service dns forwarding options 'server=174.138.21.128#5353'`

Listen on LAN interface

`set service dns forwarding listen-on eth0`

tell dhcp-client not to add the ISP DNS server to /etc/resolv.conf

`set interfaces ethernet eth0 dhcp-options name-server no-update`

commit & save configuration

`commit; save`

https://help.ui.com/hc/en-us/articles/115010913367-EdgeRouter-DNS-Forwarding-Setup-and-Options


