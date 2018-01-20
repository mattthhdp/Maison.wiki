voir config de base de [Ubuntu avant](https://github.com/mattthhdp/Maison/wiki/Ubuntuconfig)

Installation de docker et docker-compose

* `sudo apt-get install docker && sudo apt-get install docker-compose`

Ajout du host "Data" dans le fichier de ubuntu
* `sudo nano /etc/hosts`
* `192.168.1.8     data.localdomain        data`

ajout du full access (dangereux)
* `sudo chown -R nobody:nogroup /home/jaune/DATA`
* `sudo chmod -R 0777 /home/jaune/DATA`

et finalement ont auto-mount le partage
* `sudo nano /etc/fstab`
* `//192.168.1.8/TV /home/jaune/DATA cifs username=Kodi,password=123Qwerty,uid=nobody,iocharset=utf8,noperm 0 0` 
