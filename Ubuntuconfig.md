Installation d'une vm avec Ubuntu 16/Debian8 et moins

Mettre **address ip Static**:
* `sudo nano /etc/network/interfaces`
 ```
auto eth0
    iface eth0 inet static
     address 192.168.1.25
     netmask 255.255.255.0
     network 192.168.1.1
     gateway 192.168.1.1
     dns-nameservers 192.168.1.1
```
Nouveau Ubuntu/Debian (fichier .yaml surveiller espacement)
* `sudo nano /etc/netplan/01-netcfg.yaml`

```
network:
  version: 2
  renderer: networkd
  ethernets:
     ens160:
       dhcp4: no
       dhcp6: no
       addresses: [192.168.1.25/24]
       gateway4: 192.168.1.1
       nameservers:
         addresses: [192.168.1.1]
```
 `sudo netplan --debug generate`

 `sudo netplan apply`


Update du systeme

* `sudo apt-get -y update && sudo apt-get upgrade`
* `sudo apt-get -y dist-upgrade`
* `sudo reboot`

Installation de docker et docker-compose

* `sudo apt-get install docker && sudo apt-get install docker-compose`

Installation de partage reseau
* `sudo apt-get install samba` 
* `sudo apt-get install cifs-utils`

Pour éditer facilement les fichiers (Attention full access)

`mkdir /home/jaune/docker`
`chown 0777 docker`

ont restart le service
`systemctl restart smbd`

`sudo nano /etc/samba/smb.conf`
```
[Docker Share]
comment = Docker Files
path = /home/jaune/docker/
writable = yes
guest ok = yes
guest only = yes
browseable = yes
create mask = 0777
directory mask = 0777
```
