# Name

* `resolver.tiar.app`

* `IPv4: 174.138.21.128 port 53 or port 5003`

* `IPv6: [2400:6180:0:d0::5f6e:4001] port 53 or port 5003`

## Table of Contents

* [Features](#features)

* [Mikrotik](#mikrotik)



## Features

* Filter: Ad, Ad-tracking and Malware (Adblock)

* DNSSEC Validation

* No logs

* Free

## Mikrotik

In /ip firewall nat

~~~
add chain=dstnat action=dst-nat to-addresses=174.138.21.128 to-ports=5003 protocol=tcp dst-port=53

~~~

~~~
add chain=dstnat action=dst-nat to-addresses=174.138.21.128 to-ports=5003 protocol=tcp dst-port=53

~~~

https://wiki.mikrotik.com/wiki/Force_users_to_use_specified_DNS_server

