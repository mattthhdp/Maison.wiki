Installation d'une vm avec Ubuntu/Debian

* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo apt-get dist-update`
* `sudo reboot`
* `sudo apt-get install docker`
* `sudo apt-get install docker-compose`
* `sudo apt-get install cifs-utils`  --pour les partages réseau
* `sudo nano /etc/hosts`
ont ajoute le nom pour le dns du partage 
* `192.168.1.8     data.localdomain        data`
et finalement ont auto-mount le partage
* `sudo nano /etc/fstab`
* `//192.168.1.8/TV   /home/jaune/DATA auto   username=server,password=pass,uid=1000,iocharset=utf8  0   0` 




