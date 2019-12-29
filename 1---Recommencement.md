***Setup du fichier config de docker/docker-compose***

ajout du fichier master de config

`sudo mkdir /mnt/docker/config`

autoriser a écrire pour tlm dans le fichier docker

`sudo chmod 777 /mnt/docker/`


*** setup du partage de DATA ***
ajout du mounting point 

`sudo mkdir /mnt/docker/data`

installation du Cifs pour mount partage windows
`sudo apt install -y cifs-utils`

ajout du perma mount avec fstab

`sudo nano /etc/fstab`

ajouté le mouting point et changer le user et password

`//DATA/E  /mnt/docker/data  cifs  username=username,password=password,file_mode=0777,dir_mode=0777,iocharset=utf8  0  0`
