# _Qu'est-ce que Samba ?_

Samba est un logiciel d'interopérabilité qui permet à des ordinateurs Unix de mettre à disposition des imprimantes et des fichiers dans des réseaux Windows, en mettant en œuvre le protocole SMB/CIFS de Microsoft Windows. Samba donne la possibilité aux ordinateurs Windows d'accéder aux imprimantes et aux fichiers des ordinateurs Unix en permettant aux serveurs Unix de se substituer à des serveurs Windows.


## Installation : 

### Première étape télécharger l'image : 

> docker pull appcontainers/samba

### Lancer le container : 

> docker run -d -it \

> --name samba \

> -h samba \

> -p 138:138/udp \

> -p 139:139 \

> -p 445:445 \

> -p 445:445/udp \

> -e SMB_USER='martinouh' \

> -e SMB_PASS='gorlier258/' \

> appcontainers/samba

`Nous devons faire les volumes après avoir lancé le container à fin de ne pas écraser les fichiers présent dans celui-ci`

`Tout d'abord docker cp NomDuContainer:/path pathSurHote en suite faire le(s) volume(s) et lancer le container.`

###Fichier principal de la configuration Samba : 

>sudo vi /etc/samba/smb.conf

![smb.conf](http://i.imgur.com/GFXXGh0.png)

### Explications du fichier : 

La section **[global]** apparait dans presque chaque fichier de config Samba ,quand bien même elle n'est pas obligatoire.
La section **[global]** sert à deux choses. Les options pour l'ensemble du server sont définies ici, toutes les options qui s'appliquent sur les partages vont être utilisées par défaut pour ceux-ci, à moins qu'on l'écrase dans la section du partage.

Par exemple, lorsqu'un client accède au partage **[test]**, Samba lit la section **[global]** en premier et applique l'option read only = no pour chaque partage qu'il rencontre dans tout le fichier config. Donc dans **[homes]** et **[test]**. Quand Samba lit les paramètres de **[test]**, il voit que l'option read only = yes et écrase celle qu'il avait de la section **[global]** avec la valeur de **[test]** ,donc read only = yes

La section **[homes]**

Si un client essaye de se connecter à un partage qui n'apparait pas dans le smb.conf, Samba va rechercher un partage **[home]** dans celui-ci. Si il y en a un, le partage non trouvé serra assumé étant un nom d'utilisateur Unix. Si cet utilisateur apparait dans la base de données "password" sur le serveur samba, Samba va en déduire que le client est un utilisateur Unix essayant de se connecter sur son repertoire /home/directory sur le serveur.

La section **[printers]**

Similaire à **[homes]**, si un client essaye de se connecter à un partage qui n'est pas dans smb.conf et que son nom ne peut être trouvé dans le fichier "password", Samba va regarder si il y a un un partage "printer". Samba fait ceci en allant lire le fichier dans (etc/printcap) pour voir si il y a un partage à ce nom qui y apparait. Si il y en a un ,Samba crée un partage avec le nom du "printer".

**Les paramètres :**

`workgroup = WORGROUP #le nom de notre groupe de travail`

 `security  = user #Si le serveur accepte authentification via mot de passe, le client peut alors faire des montages                    sans devoir remettre son mot de passe`

`read only = yes #Seulement lecture dans les partage (option de base vu au-dessus)`

`browsable = no #Choisir si le partage peut être vu depuis un 'net view' et dans la browse list`

`path = #chemin vers la fichier/dossier`

`printable = yes # Important de mettre oui pour que Samba sache qu'il y a des partage de printers`

`min print space = 2000 # espace disque devant être disponible sur le disque contenant le dossier, ça aide à limiter l'espace que prennent les impressions, ce qui peut surcharger le server.`

### Maintenance : 

Ajouter un utilisateur : 

Il faut d'abord ajouter un utilisateur Unix (dans le container)

> adduser martinouh

Ensuite sur samba avec son mot de passe 

> smbpasswd -a martinouh


Arrêter le container : 

> docker stop samba

Fonctione avec le --name du container

Supprimer le container arrêté : 

> docker rm samba

Accèder au container en mode console : 

> docker exec -it samba bash 