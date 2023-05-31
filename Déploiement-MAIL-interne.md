# Créer le serveur mail

Le conteneur mail a été créé à partir d'une image de base "_Ubuntu_". A partir de là, les protocoles SMTP, IMAP et POP3 vont être installés à l'aide du **RUN** en précisant pour chacun avec quel service ils vont fonctionner : soit "_Postfix_", soit "_Dovecot_". Une fois installés, nous allons déterminer le chemin de ceux-ci à l'aide du **COPY** afin que nous puissions les retrouver pour tout changement nécessaire. Pour finir ce Dockerfile, la commande **CMD** va permettre de lancer les service "_Postfix_" et "_Dovecot_" avec une précision : le fait que notre conteneur soit toujours "_running_" tant qu'on ne le coupe pas grâce à la partie "tail -f /dev/null".

Voici la configuration du Dockerfile: 
```code 
FROM ubuntu:latest

RUN apt update

RUN apt install dovecot-imapd dovecot-pop3d -y
RUN apt install postfix -y

COPY dovecot.conf /etc/dovecot/
COPY main.cf /etc/postfix/

CMD service postfix start && service dovecot start && tail -f /dev/null
```
***

Une fois fait, il nous faut maintenant nous occuper de la configuration des fichiers "_Postfix_" et "_Dovecot_". Ceux-ci seront donc copiés à l'emplacement choisi dans le Dockerfile. 

Fichier "dovecot.conf" : 
```code 
protocols = pop3 imap


#Utilisation des utilisateurs systmes et des shadow password
passdb {
  driver = shadow
}
userdb {
  driver = passwd
}

#Dovecot doit faire partie du groupe mail pour avoir les permissions sur /var/m>
mail_privileged_group = mail


#Indiquer où dovecot sendmail stocke le mail
mail_location = mbox:~/mail:INBOX=/var/mail/%u


#Pas de ssl par facilité
ssl=no
disable_plaintext_auth = no


#Configuration des logs : On veut un maximum d'informations
log_path=/var/log/dovecot.log
auth_verbose = yes
auth_verbose_passwords = yes
auth_debug = yes
auth_debug_passwords = yes
mail_debug = yes
```

Fichier "main.cf": 
```code
# Définir l'identité du serveur
myhostname = mail.woodytoys.interne
mydomain = woodytoys.interne

# Le mail sortant doit utiliser ce domaine comme adresse source
myorigin = $mydomain

# Accepter la distribution locale du courrier pour ces destinations
mydestination = $myhostname localhost.$mydomain localhost $mydomain

smtpd_banner = $myhostname ESMTP $mail_name

# Réseau à partir duquel nous acceptons les connexions smtp
mynetworks = 172.18.0.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject

#Configuration des log
maillog_file=/var/log/postfix.log
```
***

Une fois que tous nos fichiers sont correctement configurés, il ne nous reste plus qu'à créer notre image et lancer notre conteneur. L'image "mail_interne" va être créé à partir du Dockerfile se trouvant dans le dossier dans lequel on se trouve lors de la création, et la création du conteneur va se faire à partir du nom de l'image qu'on souhaite utilisé et portera le nom qu'on lui attribuera : dans ce cas-ci "mail_interne".

Pour faire cela nous avons utilisé les commandes suivantes : 

```code
docker build -t mail_interne .  //créer l'image 
docker run -d --name mail_interne mail_interne  //créer le conteneur et le lance  même non
```

***
# Créer des utilisateurs de test

Notre serveur mail est donc créé, il nous faut maintenant le tester pour voir si tout fonctionne comme prévu. Pour le tester il va falloir nous connecter à des utilisateurs internes et tester d'envoyer des mails d'un interne à un autre. La première chose à faire pour faire cela est de créer les utilisateurs dans le terminal du conteneur mail. 

Voici les commandes pour nous permettre de faire cela : 
```code
docker exec -ti mail_interne /bin/bash  //commande pour se connecter au terminal du conteneur
root@ubuntu> adduser toto  //commande faite dans le terminal pour ajouter l'utilisateur "toto"
root@ubuntu> adduser tutu  //commande faite dans le terminal pour ajouter l'utilisateur "tutu"
```

Il est important de savoir que lorsqu'on ajoute un utilisateur, il nous est demandé de choisir un mot de passe. Ce mot de passe va nous être important pour la suite, c'est pourquoi il ne faut surtout pas l'oublier. Dans le cadre d'un utilisateur de test, une pratique connue est de d'utiliser le nom de l'utilisateur comme mot de passe afin d'avoir plus facile à ne pas l'oublier.

Un fois que nos utilisateur sont enregistrés dans le conteneur mail, il faut maintenant que nous créons les utilisateurs du même nom, et ayant le même mot de passe que ceux créés dans le terminal, sur les machines qui vont nous servir pour faire le test d'envoie de mails. Les machines de test sont créées de la même manière que le serveur mail : via la création d'une image faite à partir d'un Dockerfile. 

Fichier Dockerfile pour la création d'une machine de test: 
```code
FROM ubuntu:latest

RUN apt update

RUN apt install dnsutils -y
RUN apt install iputils-ping -y
RUN apt install links -y
RUN apt install nano
RUN adduser toto
RUN echo "toto:toto" | chpasswd
RUN apt update
RUN apt install mutt -y

COPY .muttrc /home/toto

CMD tail -f /dev/null
```

Comme vous pouvez l'avoir remarqué, la création de l'utilisateur a été faite directement dans le Dockerfile, cela permet donc de ne pas le créer dans le terminal du conteneur. Vous aurez aussi sûrement remarqué l'installation de "_mutt_" qui est tout simplement un client de messagerie qui nous permet d'envoyer des mails et de consulter ceux que nous aurions reçu. 

Mutt possède également son fichier de configuration. Voici de quoi il est composé : 
```code
set from="toto@woodytoys.interne"
set ssl_starttls=no
set ssl_force_tls=no
set smtp_url = "smtp://mail.woodytoys.interne:25"

# Imap settings
set spoolfile="imap://toto@mail.woodytoys.interne/"
set imap_user = "toto@woodytoys.interne"
set imap_pass = "toto"
set folder = "imap://toto@mail.woodytoys.interne/"

set editor = "nano"
```

Vous avez maintenant les fichiers nécessaires afin de pouvoir vous connecter à une boite mail d'un utilisateur. Si vous en voulez plusieurs, il vous faudra répéter cette procédure autant de fois que vous voulez des utilisateurs.

Il ne vous reste plus qu'à tester d'envoyer des mails.

***

# Exemple d'envoie de mails

* Connexion à la boite mail de l'utilisateur "toto" : 
 
![toto1](https://github.com/bahuwart/Projet-admin-2/assets/71373280/d6769efd-076a-41a1-a1ac-0aab34c7d6db)

* Confection et envoie du mail vers l'utilisateur "tutu" : 

![toto2](https://github.com/bahuwart/Projet-admin-2/assets/71373280/5642b930-0753-4b15-8e1a-f8acc4c4e14f)

* Connexion à la boite mail de l'utilisateur "tutu" : 

![tutu1](https://github.com/bahuwart/Projet-admin-2/assets/71373280/9d4629e8-28d9-4bc1-b612-b39b4f0c7632)

* Ouverture du mail envoyé par l'utilisateur "toto" : 

![tutu2](https://github.com/bahuwart/Projet-admin-2/assets/71373280/2f0aa65b-07e3-4e2f-b7eb-cfe9c23089b8)
