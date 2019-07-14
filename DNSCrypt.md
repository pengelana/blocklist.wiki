# Name
`2.dnscrypt-cert.dns.tiar.app`

## Table of Contents

* [Description](#description)
* [Features](#features)
* [Usage](#usage)
  * [v1](#v1)
  * [v2](#v2)

* [Android](#android)
* [iOS (iPhone/iPad)](#ios-iphoneipad) 
   * [DNSCloack](#dnscloak)
   * [Adguard Pro](#adguard-pro)
* [Linux/MacOS](#linuxmacos)
* [OpenWrt](#openwrt)
* [Pi-hole](#pi-hole)
* [Windows](#windows)
* [See also](#see-also)

## Features
* Filter: Ad, Ad-tracking and Malware (Adblock)
* DNSSEC Validation
* No logs
* Free

## Usage

### v1:

| param         | value         |
| ------------- |-------------  |
| provider-name|`2.dnscrypt-cert.dns.tiar.app`|
| resolver-address|`149.28.152.81`|
| provider-key |`EF96:8066:E8D9:94F0:65D8:3EDD:D31A:EEED:F56D:8657:463E:4ACA:47CD:D7FE:97C3:D4F6`|

https://oldwiki.archive.openwrt.org/inbox/dnscrypt

add to [csv](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/v1/dnscrypt-resolvers.csv) file:

`id-gmail,"id-gmail resolver","id-gmail content blocking","Singapore","",,2,yes,yes,no,149.28.152.81,2.dnscrypt-cert.dns.tiar.app,EF96:8066:E8D9:94F0:65D8:3EDD:D31A:EEED:F56D:8657:463E:4ACA:47CD:D7FE:97C3:D4F6,`


### v2:


`sdns://AQMAAAAAAAAADTE0OS4yOC4xNTIuODEg75aAZujZlPBl2D7d0xru7fVthldGPkrKR83X_pfD1PYcMi5kbnNjcnlwdC1jZXJ0LmRucy50aWFyLmFwcA`              

        
## Android

### [AdGuard](https://adguard.com/en/article/adblock-for-android.html)

![Imgur](https://i.imgur.com/e5Ugxok.jpg)

#### Disable App Filters

![Imgur](https://i.imgur.com/ndQIwRs.jpg)
       
## iOS (iPhone/iPad)

### [DNSCloak](https://itunes.apple.com/us/app/dnscloak-dnscrypt-doh-client/id1330471557?mt=8)

![Imgur](https://i.imgur.com/hTRFfEK.jpg)

### [Adguard Pro](https://apps.apple.com/us/app/adguard-pro-adblock/id1126386264)
* From main secreen, tap DNS Settings
* Scroll to the end of ENCRYPTED DNS SERVERS
* tap Add Custom..

![Imgur](https://i.imgur.com/WaRoonE.jpg)

Add below info:

- Name: `dnscrypt.tiar.app`
- Provider: `2.dnscrypt-cert.dns.tiar.app`
- Address: `149.28.152.81`
- Public Key: `EF96:8066:E8D9:94F0:65D8:3EDD:D31A:EEED:F56D:8657:463E:4ACA:47CD:D7FE:97C3:D4F6`

![Imgur](https://i.imgur.com/eg94pZq.png)

* tap Done
* Select `dnscrypt.tiar.app` then tap `< Adguard Pro` to go back to main screen

* tap Filters, then disable all the filters
* tap `< Adguard Pro` to go back to main screen

![Imgur](https://i.imgur.com/5FRQk5H.png)

* tap button on the right of the Status to enable `dnscrypt.tiar.app` 

![Imgur](https://i.imgur.com/nBviftv.png)

## Linux/MacOS
### [dnscrypt-proxy](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-linux)

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml)

## OpenWrt
### dnscrypt-proxy v1
[dnscrypt-proxy v1](https://oldwiki.archive.openwrt.org/inbox/dnscrypt)

1) copy [csv](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/v1/dnscrypt-resolvers.csv) to /usr/share/dnscrypt-proxy/dnscrypt-resolvers.csv
2) update /etc/config/[dnscrypt-proxy](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/v1/dnscrypt-proxy)
3) update /etc/[rc.local](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/v1/rc.local)


### dnscrypt-proxy v2
[dnscrypt-proxy v2](https://github.com/jedisct1/dnscrypt-proxy/wiki/Installation-on-OpenWRT) 

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml)

## Pi-hole
https://github.com/pi-hole/pi-hole/wiki/DNSCrypt-2.0

https://github.com/pi-hole/pi-hole/wiki/DNSCrypt

[dnscrypt-proxy config file](https://github.com/pengelana/blocklist/blob/master/dnscrypt-proxy/example-dnscrypt-proxy.toml)

![github](https://camo.githubusercontent.com/c8ca8e0c1b79caddac3b6bc239b9ae1ed473ac2d/68747470733a2f2f69312e77702e636f6d2f70692d686f6c652e6e65742f77702d636f6e74656e742f75706c6f6164732f323031382f30352f5265637572736976655265736f6c7665722e706e673f773d3537372673736c3d31)

## Windows
### [Simple DNSCrypt](https://simplednscrypt.org/)

![Imgur](https://i.imgur.com/qZpajsy.jpg)
![Imgur](https://i.imgur.com/U83kxJZ.jpg)
![Imgur](https://i.imgur.com/oIz8NYs.jpg)

## See also