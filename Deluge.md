Une fois le docker installer,
ont donner access au user du reseau
   - edit `core.conf` changer `allow_remote` de`false` à `true`.

Ensuite ont creer le/les users dans le fichier `auth`

Le `auth` doit contenir `<username>:<password>:<level>`.  (Case sensitive)
sinon on echo dans le fichier 
   - `echo "Moi:MyC0mpL3xPass:10" >> ../config/deluge/auth`

Finalement dans le gui/interface web, dans les preference de Download, il fait mettre `/data/$Location` dans le Download to:

###Deluge Config de docker-compose###

    volumes:

      - /home/jaune/docker/deluge/config:/config
      - **/home/jaune/docker/deluge/download**:/data 
