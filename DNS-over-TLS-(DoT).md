# Name
* `dot.tiar.app`

* `IPv4: 45.32.105.4 - Port 853`

* `IPv6: 2001:19f0:4400:7bcc:5400:1ff:fed1:8599 - Port 853`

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
- address_data: 45.32.105.4       
  tls_auth_name: "dot.tiar.app"    
  tls_port: 853`    
~~~~

### IPv6
~~~
  - address_data: 2001:19f0:4400:7bcc:5400:1ff:fed1:8599 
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
   forward-addr: 45.32.105.4@853 #dot.tiar.app
   forward-addr: 2001:19f0:4400:7bcc:5400:1ff:fed1:8599@853 #dot.tiar.app IPv6
~~~

## [GL.iNet](https://www.gl-inet.com/products/gl-ar750s/) Router
![Imgur](https://i.imgur.com/6W5CYeL.jpg)
![Imgur](https://i.imgur.com/zFsBWbx.jpg)

## See also



