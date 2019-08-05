# Name
* `dot.tiar.app`

* `IPv4: 174.138.29.175 - port 853`

* `IPv6: [2400:6180:0:d0::5f73:4001] - port 853`

## Table of Contents

* [Features](#features)
* [Android](#Android)
* [Stubby](#Stubby)
* [Unbound](#Unbound)
* [GL.iNet](#glinet-router) Router



## Features
* Filter: Ad, Ad-tracking and Malware (Adblock)
* DNSSEC Validation
* No logs
* Free

## [Android](https://www.android.com/versions/pie-9-0/) 9 (Pie)

![Imgur](https://i.imgur.com/jINJepw.jpg)

![Imgur](https://i.imgur.com/m71ffji.jpg)

## [Stubby](https://dnsprivacy.org/wiki/display/DP/DNS+Privacy+Daemon+-+Stubby)

### IPv4
~~~~
- address_data: 174.138.29.175       
  tls_auth_name: "dot.tiar.app"    
  tls_port: 853`    
~~~~

### IPv6
~~~
  - address_data: 2400:6180:0:d0::5f73:4001 
    tls_auth_name: "dot.tiar.app" 
    tls_port: 853
~~~

[Stubby configuration file](https://github.com/pengelana/blocklist/blob/master/stubby/stubby.yml.example)

## [Unbound](https://nlnetlabs.nl/projects/unbound/about/)

### IPv4

~~~
 forward-zone:
   name: "."
   forward-first: yes
   forward-tls-upstream: yes
   forward-addr: 174.138.29.175@853 #dot.tiar.app
   forward-addr: 2400:6180:0:d0::5f73:4001@853 #dot.tiar.app IPv6
~~~

## [GL.iNet](https://www.gl-inet.com/products/gl-ar750s/) Router
![Imgur](https://i.imgur.com/6W5CYeL.jpg)
![Imgur](https://i.imgur.com/pD78lMX.jpg)
![Imgur](https://i.imgur.com/fvhlKGr.jpg)




