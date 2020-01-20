# Name

`https://doh.tiarap.org/dns-query` `(cached via Cloudflare)`

`https://doh.tiar.app/dns-query`

## Table of Contents

* [Features](#features)
* [Android](#android)
  * [Intra](#intra-app)
  * [Nebulo](#nebulo)
* [iOS (iPhone/iPad)](#ios-iphoneipad)
  * [DNSCloack](#dnscloack)
  * [Morhill DoH Switcher](#morhill-doh-switcher)
* [Chrome](#chrome)
* [Firefox](#firefox)
* [Linux](#linux)
  * [dnscrypt-proxy](#dnscrypt-proxy)
  * [~~Cloudflared~~](#cloudflared)
* [MacOS](#macos)
* [OpenWrt](#openwrt)
* [Pi-hole](#pi-hole)
* [Windows](#windows)
  * [dnscrypt-proxy](#dnscrypt-proxy-1)
* [See also](#see-also)

## Features
* Filter: Ad, Ad-tracking and Malware (Adblock)
* DNSSEC Validation
* No logs
* Free

## Android

### [Intra App](https://play.google.com/store/apps/details?id=app.intra&hl=en_SG)

`URL: https://doh.tiarap.org/dns-query`

`URL: https://doh.tiar.app/dns-query`

![Imgur](https://i.imgur.com/GccGCkH.jpg)
![Imgur](https://i.imgur.com/YcAVmgV.jpg)
![Imgur](https://i.imgur.com/ajiX3fb.jpg)

### [Nebulo](https://play.google.com/store/apps/details?id=com.frostnerd.smokescreen&hl=en_US)

`URL: https://doh.tiarap.org/dns-query`

`URL: https://doh.tiar.app/dns-query`

![image](https://user-images.githubusercontent.com/787301/65695717-a04d6680-e0aa-11e9-977f-cc080609ca48.png)

![image](https://user-images.githubusercontent.com/787301/65695907-f28e8780-e0aa-11e9-8bad-f3d49115411a.png)

![image](https://user-images.githubusercontent.com/787301/65696204-6892ee80-e0ab-11e9-8e3d-c54d15e9e540.png)

![image](https://user-images.githubusercontent.com/787301/65695842-d8ed4000-e0aa-11e9-9d66-521522c4ac32.png)

## iOS (iPhone/iPad)

### [DNSCloack](https://itunes.apple.com/us/app/dnscloak-dnscrypt-doh-client/id1330471557?mt=8)

![Imgur](https://i.imgur.com/9grJVjA.jpg)


### [Morhill DoH Switcher](https://itunes.apple.com/us/app/morhill-doh-switcher/id1451319401)

![Imgur](https://i.imgur.com/rXLl8cd.png)

## Chrome

### [**_Meh!_**](https://groups.google.com/a/chromium.org/forum/#!msg/net-dev/offElT1V6cM/XDLlL_5JBQAJ)

1) Type in the addres bar `chrome://flags` then search for `secure dns`, enable it.

![Screen Shot 2020-01-19 at 6 15 52 PM](https://user-images.githubusercontent.com/787301/72679532-098a3700-3aeb-11ea-8d73-a8cd4229d3c1.png)

2) terminal/cmd/cli:

doh.tiar.app

`--enable-features="DnsOverHttps<DoHTrial" --force-fieldtrials="DoHTrial/Group1" --force-fieldtrial-params="DoHTrial.Group1:Fallback/false/Templates/https%3A%2F%2Fdoh%2Etiar%2Eapp%2Fdns-query"`

doh.tiarap.org

`--enable-features="DnsOverHttps<DoHTrial" --force-fieldtrials="DoHTrial/Group1" --force-fieldtrial-params="DoHTrial.Group1:Fallback/false/Templates/https%3A%2F%2Fdoh%2Etiarap%2Eorg%2Fdns-query"`

Microsoft Windows can use shortcut:

![index](https://user-images.githubusercontent.com/787301/72731645-0ff1df00-3bcf-11ea-9677-405f162fc5fa.jpg)




## Firefox 
https://wiki.mozilla.org/Trusted_Recursive_Resolver

https://hacks.mozilla.org/2018/05/a-cartoon-intro-to-dns-over-https/

_**Firefox 73.0b2**_

* _address bar - **about:config** - search: **network.trr**_

- Replace `network.trr.resolvers` with:

`[{ "name": "Cloudflare", "url": "https://mozilla.cloudflare-dns.com/dns-query" },{ "name": "NextDNS", "url": "https://trr.dns.nextdns.io/" }, {"name":"Tiarap", "url": "https://doh.tiarap.org/dns-query"}]`

- Change `network.trr.useGET` to `true`

* _Preferences_ - _Network Settings_

From drop down menu, choose `Tiarap` then click OK.

![Screen Shot 2020-01-09 at 9 10 57 PM](https://user-images.githubusercontent.com/787301/72071077-ee1e6f80-3325-11ea-98a1-c84f3669b707.png)

## Linux
### dnscrypt-proxy

[Installing dnscrypt-proxy on Linux](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-linux)

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/tree/master/dnscrypt-proxy/v2)


### [~~Cloudflared~~](https://developers.cloudflare.com/1.1.1.1/dns-over-https/cloudflared-proxy/)

[`"Content-Type", "application/dns-message"`](https://tools.ietf.org/html/rfc8484#section-6) not supported by [~~cloudflared~~](https://github.com/cloudflare/cloudflared/pull/108) 

**[dns.google is not compatible with "cloudflared" #113](https://github.com/cloudflare/cloudflared/issues/113)**

## MacOS

### dnscrypt-proxy

  [Installing dnscrypt-proxy on macOS](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-macOS) 

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/tree/master/dnscrypt-proxy/v2)

## OpenWrt
### dnscrypt-proxy
[Installation on OpenWRT](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-on-OpenWRT) 

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/tree/master/dnscrypt-proxy/v2)


## Pi-hole
https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0

https://docs.pi-hole.net/guides/dns-over-https/

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/tree/master/dnscrypt-proxy/v2)

![Pi-hole](https://docs.pi-hole.net/images/DoHConfig.png)

## Windows

### dnscrypt-proxy
[Installing dnscrypt-proxy on Windows](https://github.com/DNSCrypt/dnscrypt-proxy/wiki/Installation-Windows#overview)

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/tree/master/dnscrypt-proxy/v2)



