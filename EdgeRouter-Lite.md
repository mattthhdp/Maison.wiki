Activation de UPNP2 sur EdgeOS

* `configure`
* `set service upnp2 listen-on eth1`
* `set service upnp2 nat-pmp enable`
* `set service upnp2 secure-mode enable`
* `set service upnp2 wan eth0`
* `commit`
* `save`

Configuration de DUCKDNS

* `set service dns dynamic interface eth0 service custom-duckdns`
* `set service dns dynamic interface eth0 service custom-duckdns host-name MONLOGIN`
* `set service dns dynamic interface eth0 service custom-duckdns login nouser`
* `set service dns dynamic interface eth0 service custom-duckdns password MONTOKEN`
* `set service dns dynamic interface eth0 service custom-duckdns protocol dyndns2`
* `set service dns dynamic interface eth0 service custom-duckdns server www.duckdns.org`
* `commit`
* `save`
* `exit`