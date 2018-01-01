Installation d'une vm avec Ubuntu 16/Debian8 et moins

Mettre **address ip Static**:
* `sudo nano /etc/network/interfaces`

1. `auto eth0`
1.   `iface eth0 inet static`
1.    `address 192.168.1.25`
1.    `netmask 255.255.255.0`
1.    `network 192.168.1.1`
1.    `gateway 192.168.1.1`
1.    `dns-nameservers 192.168.1.1`

Nouveau Ubuntu/Debian (fichier .yaml surveiller espacement)

1. `network:`
1.   `version: 2`
1.   `renderer: networkd`
1.   `ethernets:`
1.      `ens3:`
1.        `dhcp4: no`
1.        `dhcp6: no`
1.        `addresses: [192.168.1.25/24]`
1.        `gateway4: 192.168.1.1`
1.        `nameservers:`
1.          `addresses: [192.168.1.1]`
` sudo netplan --debug generate`
 `sudo netplan apply`


Update du systeme

* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo apt-get dist-update`
* `sudo reboot`

Installation de docker et docker-compose


* `sudo apt-get install docker`
* `sudo apt-get install docker-compose`

Installation de partage reseau
* `sudo apt-get install samba` 
* `sudo apt-get install cifs-utils`

Ajout du host "Data" dans le fichier de ubuntu
* `sudo nano /etc/hosts`
* `192.168.1.8     data.localdomain        data`

et finalement ont auto-mount le partage
* `sudo nano /etc/fstab`
* `//192.168.1.8/TV   /home/jaune/DATA auto   username=server,password=pass,uid=1000,iocharset=utf8  0   0` 

_erreur avec la commande fstab, la commande fonctionne mais le serveur (quand redemarrage il y aura) demandera si activer le mode maintenance, a verifier/regler_


