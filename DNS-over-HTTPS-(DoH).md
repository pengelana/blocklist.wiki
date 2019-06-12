# Name
`https://doh.tiar.app/dns-query`

## Table of Contents

* [Features](#features)
* [Android](#android)
* [iOS (iPhone/iPad)](#ios-iphoneipad)
  * [DNSCloack](#dnscloack)
  * [Morhill DoH Switcher](#morhill-doh-switcher)
* [Chrome](#chrome)
* [Firefox](#firefox)
* [Pi-hole](#pi-hole)
* [Windows](#windows)
* [Linux/MacOS](#linuxmacos)
  * [dnscrypt-proxy](#dnscrypt-proxy)
  * [Cloudflared](#cloudflared)
* [See also](#see-also)

## Features
* Filter: Ad, Ad-tracking and Malware (Adblock)
* DNSSEC Validation
* No logs
* Free


## Android

### [Intra App](https://play.google.com/store/apps/details?id=app.intra&hl=en_SG)

![Imgur](https://i.imgur.com/GccGCkH.jpg)
![Imgur](https://i.imgur.com/YcAVmgV.jpg)
![Imgur](https://i.imgur.com/ajiX3fb.jpg)

## iOS (iPhone/iPad)

### [DNSCloack](https://itunes.apple.com/us/app/dnscloak-dnscrypt-doh-client/id1330471557?mt=8)

![Imgur](https://i.imgur.com/9grJVjA.jpg)


### [Morhill DoH Switcher](https://itunes.apple.com/us/app/morhill-doh-switcher/id1451319401)

![Imgur](https://i.imgur.com/rXLl8cd.png)

## Chrome

### [**_Meh!_**](https://chromium-review.googlesource.com/c/chromium/src/+/1194946/8)

terminal/cmd/cli:

~~~
--enable-features="dns-over-https<DoHTrial" --force-fieldtrials="DoHTrial/Group1" --force-fieldtrial-params="DoHTrial.Group1:server/https%3A%2F%2Fdoh%2Etiar%2Eapp%2Fdns-query/method/POST"
~~~

## Firefox 
https://wiki.mozilla.org/Trusted_Recursive_Resolver

https://hacks.mozilla.org/2018/05/a-cartoon-intro-to-dns-over-https/

* _Preferences_ - _Network Settings_

![Imgur](https://i.imgur.com/Gq29P20.png)

* _address bar - **about:config** - search: **network.trr**_

![Imgur](https://i.imgur.com/ZVots9J.jpg)

## Pi-hole
https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0

https://docs.pi-hole.net/guides/dns-over-https/

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml)

![Pi-hole](https://docs.pi-hole.net/images/DoHConfig.png)

## Windows
### [Simple DNSCrypt](https://simplednscrypt.org/)

![Imgur](https://i.imgur.com/8z7ikL7.png)

## Linux/MacOS

### [dnscrypt-proxy](https://github.com/jedisct1/dnscrypt-proxy)

  [Installing dnscrypt-proxy on macOS](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-macOS) 

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml)

### [Cloudflared](https://developers.cloudflare.com/1.1.1.1/dns-over-https/cloudflared-proxy/)

1) Install cloudflared using homebrew:

`brew install cloudflare/cloudflare/cloudflared`

2) Create `/usr/local/etc/cloudflared/config.yaml`, with the following content
~~~
proxy-dns: true

proxy-dns-upstream:
    - https://doh.tiar.app/dns-query
 ~~~

3) Activate cloudflared as a service

`sudo cloudflared service install`

4) Test

`dig +short @127.0.0.1 github.com A`

5) If OK, change DNS on your mac to `127.0.0.1` (System Preferences->Network->Advanced->DNS)

If DNS stop working, restart the service:

`sudo cloudflared service uninstall`

`sudo cloudflared service install`


## See also

