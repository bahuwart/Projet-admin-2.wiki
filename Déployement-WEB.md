## Organisation des fichiers
Le service web est organisé sous la forme d'un fichier qui appartient au dossier Projet-admin-II qui gère tout les services du projet.

![Capture d’écran 2023-05-30 225148](https://github.com/bahuwart/Projet-admin-2/assets/116923453/49f68a6d-26a6-483e-bd88-b13eec62ff0d)

le service est contenu dans le dossier web2 qui contient la version finale de nos fichiers de configuration.
Dans ce dossier est stocké le Dockerfile ainsi que le dossier config qui contient la configuration du fichier apache2.conf, aussi un dossier sites qui contient le codes des 2 pages web et pour finir un dossier ssl qui contient les fichiers de configuration du https.

![Capture d’écran 2023-05-30 225908](https://github.com/bahuwart/Projet-admin-2/assets/116923453/e7ec3d6b-8162-4acb-996e-ed600636dbd8)

## Virtual Hosting et configuration HTTPS

Dans le dossier config se trouve le fichier de configuration apache2.conf et les fichiers www.conf et b2b. conf qui sont après copiés dans le fichier apache2.conf lors du build du dockerfile. Ces fichier contiennent le virtual hosting par nom ainsi que la sécurité ssl.
![Capture d’écran 2023-05-30 231426](https://github.com/bahuwart/Projet-admin-2/assets/116923453/9e85bbd6-afdd-4d37-a620-1afd31825fba)
> ici l'exemple de la configuration pour le host virtuel www.
Les requêtes vers le port 80 sont redirigées vers le port 443 qui permet de sécuriser la connexion.

## Sites statique et dynamique

Dans le dossier sites y figures le fichier statique appelé index.html et le fichier dynamique appelé index.php.
Le code du fichier statique n'est pas très intéressant car il ne s'agit que de l'HTML pur.
Par contre le fichier dynamique codé en php est plus intéressant car on y trouve une route de connexion à la base de donnée, qui demande pour s'y connecter l'adresse ip de la base de donnée qui est un conteneur docker qui tourne en local ainsi que son nom, son mot de passe et finalement le nom de l'utilisateur qui souhaite se connecter à la base de donnée.

![Capture d’écran 2023-05-30 232655](https://github.com/bahuwart/Projet-admin-2/assets/116923453/ac51afcf-44c4-4997-a65e-b82fccb19e25)

## Certificats SSL

Le dossier SSL quand à lui ne contient que les fichiers nécessaire à la configuration HTTPS qui seront ajouté au conteneur docker lors de son lancement. Ces fichiers sont des certificats zeroSSl. 

![Capture d’écran 2023-05-30 233905](https://github.com/bahuwart/Projet-admin-2/assets/116923453/d3bb73da-3db7-4d87-9781-ee41d1855676)

## Dockerfile

Dans le Dockerfile est d'abord installé à partir de l'image php-apache les logiciels pour le fonctionnement de la base de donnée Mysql.
Ensuite, sont créés des fichiers de logs pour les 2 sites web.
Après, les certificats de sécurité SSL sont copier dans le conteneur ainsi que les fichiers de configurations pour les 2 sites web.
Enfin, les fichiers de configuration sont activés et le serveur web apache est démarré.
Bien évidemment il ne faut pas oublier d'ouvrir les ports 80 et 443.

![Capture d’écran 2023-05-30 234503](https://github.com/bahuwart/Projet-admin-2/assets/116923453/c5ac3730-54a2-49e6-b553-f3216320644c)

## Test de connexion depuis l'interne
Pour tester la connexion au sites web depuis l'interne, il suffit de joindre le site avec un utilisateur interne. Cet utilisateur interne est représenté 
par un conteneur docker appelé pc1 qui fait parti du réseau interne.
pour rentrer dans ce container il faut faire la commande **docker exec -it pc1 bash**.
Ensuite, lorsque l'on est bien dans le pc1, on fait la commande **links http://b2b.woodytoys.interne** (ou **links http://www.woodytoys.interne** pour le site statique)
![Capture d’écran 2023-05-31 151439](https://github.com/bahuwart/Projet-admin-2/assets/116923453/db14037b-fb86-4da1-b3c9-d91be5b566bf)
> le site dynamique s'affiche bien

## Tester la connexion depuis l'externe
Pour tester la connexion externe, il suffit de taper le nom de domaine du site dans la bar de recherche du navigateur. Comme le site est protégé en https, on peut y accéder avec le protocole https.

![Capture d’écran 2023-05-31 151900](https://github.com/bahuwart/Projet-admin-2/assets/116923453/24ce0fa4-2faf-4844-9620-32f29ac7f296)

Grâce au virtual hosting, on peut accéder au site dynamique en changeant l'url.

![Capture d’écran 2023-05-31 151937](https://github.com/bahuwart/Projet-admin-2/assets/116923453/65a727ca-f939-45aa-a9a2-2af91e9564dc)

## La base de donnée
La base de donnée tourne sur un container docker indépendant dans le réseau interne. Elle est connectée au site web dynamique grâce au docker-compose.

![Capture d’écran 2023-05-31 152915](https://github.com/bahuwart/Projet-admin-2/assets/116923453/db080111-37d1-4703-81fd-252b365a4254)

Le dossier qui contient la base de donnée est appelé db et contient un Dockerfile et un fichier de configuration appelé setup.sql.
le fichier Dockerfile est build à partir d'une image mysql.
Ensuite on lance la base de donnée avec ses permissions, on y crée les variables d'environnement de la db ainsi que son mot de passe.
Pour finir on copy le fichier setup.sql dans le containeur docker lors du lancement du conteneur. 

![Capture d’écran 2023-05-31 153441](https://github.com/bahuwart/Projet-admin-2/assets/116923453/c39af1bb-091f-48b6-a0b2-717599e59883)

le fichier setup.sql contient les tables, les users et les données de la base de donnée qui seront créés lors du lancement du conteneur.

![Capture d’écran 2023-05-31 153527](https://github.com/bahuwart/Projet-admin-2/assets/116923453/e6824d70-2bb0-483c-8ad8-d8ee83d3a9ff)

## Erreurs et maintenance

Le site web et la db étant liés par un docker-compose. On peut aisément voir les logs en cas que problèmes lors du lancement du docker-compose avec la commande **docker-compose up**. attention à ne par rajouter l'option -d à la commande car cela empêcherait dès lors de voir les logs.