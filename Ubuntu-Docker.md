voir config de base de [Ubuntu avant](https://github.com/mattthhdp/Maison/wiki/Ubuntuconfig)

Installation de docker et docker-compose

* `sudo apt-get install docker && sudo apt-get install docker-compose`

Ajout du host "Data" dans le fichier de ubuntu
* `sudo nano /etc/hosts`
* `192.168.1.8     data.localdomain        data`

et finalement ont auto-mount le partage
* `sudo nano /etc/fstab`
* `//192.168.1.8/TV   /home/jaune/DATA auto   username=server,password=pass,uid=1000,iocharset=utf8  0   0` 

_erreur avec la commande fstab, la commande fonctionne mais le serveur (quand redemarrage il y aura) demandera si activer le mode maintenance, a verifier/regler