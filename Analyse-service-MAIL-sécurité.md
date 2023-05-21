## Connexion au serveur
Notre système de courrier électronique est géré via les services Postfix et Dovecot. Cependant, l'utilisation d'un MTA tel que Postfix présente une vulnérabilité importante. Pour éviter les utilisations malveillantes du nom de domaine de notre entreprise, nous recommandons de configurer un MSA qui exige une authentification pour envoyer des e-mails. Cette mesure de sécurité permettra de protéger l'accès au MTA et de prévenir les utilisations malveillantes du nom de domaine de notre entreprise. L'agent MSA se place avent le MTA. Il traite les demandes d’envoie de mails envoyées par le MUA. Il y répond favorablement si toutes les conditions sont remplies (identifiant et mot de passe correct, contenu autorisé…).

## Accès aux emails
Lors de l'utilisation de protocoles de messagerie tels que SMTP, POP3 et IMAP, les informations sont transmises en clair, ce qui peut entraîner une interception de la communication et la lecture des données échangées. Pour garantir la confidentialité des données, il est nécessaire de chiffrer la communication à l'aide du protocole TLS. Toutefois, il est recommandé d'utiliser une solution de chiffrement de bout en bout, comme S/MIME ou PGP, pour assurer une protection totale des données pendant la transmission du message.

## SPAM
Il est bien évidemment nécessaire que les e-mails de l'entreprise ne soient pas considérés comme du spam pour garantir leur arrivée dans la boîte de réception du destinataire. Pour réussir cela, les filtres anti-spam doivent être passés. Pour cela, l'adresse IP doit être sur la white-lists DNS et non sur la black-lists DNS, un RR de type PTR doit être enregistré dans le serveur DNS et des mécanismes de protection contre le spoofing tels que SPF et DKIM doivent être utilisés.

## Stockages des emails
Le serveur de messagerie est conteneurisé et hébergé sur Azure pour permettre une utilisation légère et une grande portabilité. Cependant, il est essentiel de sauvegarder les e-mails de manière permanente et sécurisée. Les volumes sont une solution pour enregistrer tous les fichiers d'un dossier en particulier. Ainsi, pour garantir la conservation de tous les e-mails, il est nécessaire de mettre en place un volume sur l'hébergement cloud utilisé.

## Spoofing
Il est possible pour une personne malveillante d'usurper l'identité de l'entreprise en utilisant son nom de domaine pour envoyer des e-mails. Pour minimiser ce risque, des solutions comme SPF et DKIM peuvent être mises en place. SPF permet d'authentifier les adresses IP autorisées pour envoyer des e-mails avec le nom de domaine de l'entreprise, tandis que DKIM signe numériquement les e-mails pour garantir leur authenticité.

## Bibliographie
https://www.openhost-network.com/blog/fonctionnement-messagerie-exchange-server/ consulté pour la dernière fois le 21/5/2023 à 14h30

https://learn.microsoft.com/fr-fr/exchange/policy-and-compliance/smime/smime?view=exchserver-2019 consulté la dernière fois le 21/5/2023 à 14h53

https://learn.microsoft.com/fr-fr/system-center/orchestrator/standard-activities/pgp-encrypt-file?view=sc-orch-2022 consulté la dernière fois le 21/5/2023 à 15h01

https://learn.microsoft.com/fr-fr/microsoft-365/security/office-365-security/email-authentication-dkim-configure?view=o365-worldwide consulté la dernière fois le 21/5/2023 à 15h22

Ainsi que le cours de Admin 2
