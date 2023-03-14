# 1. 	Identification dans le cahier des charges des fonctionnalités et demandes liée au service
* 	Fournir une adresse mail à chaque employé au format nom.prenom@woodytoys.be
*	Disposer d'adresses mail génériques : contact@woodytoys.be (redirigée chez la secrétaire) et b2b@woodytoys.be (redirigée sur les commerciaux)
*	Les employés doivent pouvoir consulter et envoyer des e-mails à l'aide d'un client mail classique (lourd) depuis les postes de l'entreprise
*	Les employés doivent également pouvoir accéder à leur mail en déplacement ou à domicile

# 2.	Identification des besoins techniques découlant de l'étape précédente
*	Un serveur de messagerie pour gérer les adresses mail des employés et les adresses mail génériques qui fonctionne avec les protocoles IMAP et STMP
*	Une infrastructure pour permettre aux employés d'accéder à leur mail depuis les postes de l'entreprise, ainsi qu'en déplacement ou à domicile (par exemple, un serveur de messagerie accessible via Internet), d’où le protocole IMAP et non le protocole POP3
*	Des sauvegardes régulières des données pour garantir la disponibilité et la récupération des e-mails en cas de panne ou de perte de données
*	Pour mettre en place des adresses mail sous le format [nom.prenom@woodytoys.be](mailto:nom.prenom@woodytoys.be) il faut en plus du serveur messagerie, mettre en place un annuaire LDAP.  qui permettra de centraliser les informations d'identification et de simplifier la gestion des utilisateurs.

# 3.	Identification des choix architecturaux à poser
*	Faut-il utilisé une solution externe qui gère pour l’entreprise ses mails et ses serveurs ou mettre en place soit même les serveurs et les gestionnaires mail ?
*	Dans le premier cas, facilité d’utilisation. Mais potentiels problèmes de sécurité et de confidentialité ainsi qu’un prix bien plus important.
*	Dans le second cas, serveurs locaux à l’entreprise mais difficulté de maintenance et de mise en place. Par contre gain de sécurité et de confidentialité, coût moindre sur le long terme.
*	La seconde option est la meilleure. La mettre en place de façon à favorisé sa migration implique de la conteneuriser sur le cloud de l’entreprise. 
* Comment sauvegarder les données en cas de crash ? 

# 4.	Choix des solutions logicielles

utilisation d'une solution Open Source telle que Postfix pour la gestion du serveur de messagerie et la communication entre les serveurs (MTA) et Dovecot pour la gestion des boîtes mail. Pour l'accès aux e-mails, il serait possible d'utiliser un client de messagerie classique comme Outlook.

Bien évidemment ces services seront utilisés sur un OS linux car la grande majorité des serveurs utilisent cet OS.

Dovecot et Postfix sont une bonne solution car ils possèdent des outils intégrés qui leurs permettent de facilement se configurer ensemble. https://www.dovecot.org/

L'utilisation de ces logiciels Open Source permettrait à WoodyToys de bénéficier d'une solution gratuite et adaptable à leurs besoins spécifiques.

En utilisant des logiciels Open Source, WoodyToys peut également avoir un plus grand contrôle sur les données de l'entreprise, car ils ne sont pas stockés sur des serveurs tiers comme c'est le cas avec Google Workspace. Cela peut être important pour garantir la confidentialité et la sécurité.

Pour ce qui est de la sauvegarde des données. Une façon simple est d'utiliser un logiciel de sauvegarde comme OfflineIMAP qui permet la récupération des données. Ce logiciel peut-être configuré sur le cloud avec Docker pour garantir son isolement et ainsi amélioré sa sécurité.

Enfin, l'utilisation de clients de messagerie classiques permettrait aux employés de WoodyToys de consulter et d'envoyer des e-mails à partir de leur poste de travail, ainsi que de n'importe quel autre appareil avec une connexion Internet, sans avoir besoin de transférer les données sur les serveurs de Google si une solution comme Google Workspace était utilisée.

En résumé, l'utilisation de logiciels Open Source tels que Postfix et Dovecot, ainsi que des clients de messagerie comme Outlook serait une solution adaptée pour WoodyToys car elle serait gratuite, adaptable, offrirait un plus grand contrôle sur les données de l'entreprise et permettrait une plus grande flexibilité dans l'accès aux e-mails.

Autres alternatives à Postfix : Exim et SendMail. SendMail est une solution dépassée mais qui était très populaire par le passé. Exim est une très bonne alternative car elle est aussi facilement configurable avec Dovecot. Ces deux autres solutions sont Open sources comme Postfix. 
Le choix de Postfix plutôt que Exim est notamment motivé pour des raisons de sécurité, en effet Postfix est réputé pour sa sécurité, ce qui est un atout crucial pour une entreprise. 

Autres alternatives à Dovecot : Courier IMAP ou Cyrus IMAP. Ceux-ci sont les 2 principaux concurrents à Dovecot mais ne représente qu’une petite part de marché dans un secteur ou Dovecot est en position de presque monopole. Pour des questions d’interopérabilité et de facilité d’utilisation, Dovecort reste la meilleure solution de serveur mail

Pour le choix des clients de messageries, il existe de nombreuses alternatives. Les choix entre ces alternatives sont plus motivés par préférences quand à l’interface utilisateur que pour des raisons de performances ou de sécurité. Outlook étant un client simple et reconnu. Son choix parait être judicieux.
## Tableau de comparaison entre Postfix, Exim et Sendmail 
|Caractéristique | Postfix | Sendmail | Exim |
| -------------- | ------ | ----- | ------ |
| Support | Cross-platform | Cross-platform | Linux |tg |
| Architecture logiciel | Basé sur les thread et les processus | Basé sur les évènements | tf|
| Documentation | Très complète, facile d'accès et traduite en français (ce qui facilite le travail) | Document assez complète traduite en anglais |dr|
| Utilisation | Conçu pour les serveurs web | Conçu pour les serveurs web et proxy |dez|
| Gestion des contenus | Gère les contenus statiques et dynamiques | Ne peut pas traiter les contenus dynamique de manière native |drd|
| Performances | Logiciel sûr et fiable pour les entreprise. Assez performant et rapide pour les sites web à faible trafic | Logiciel léger et rapide pour des sites web à gros trafic. Capable de gérer des connexions simultanées grâce à sont architecture événementielle asynchrone | zs|

# 5.	Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration.

## En conclusion, pour mettre en place un service mail de A à Z il faut :
1.	acheter un nom de domaine grâce à des sites web comme OVH, Gandi ou Namecheap pour cela.
2.	Ensuite, installer un serveur mail sur un serveur dédié ou sur une machine virtuelle. Et dans ce cas Postfix. Pour l'envoi de mails et Dovecot pour la gestion des boîtes aux lettres. Ces deux logiciels sont largement utilisés et sont open source.
3.	Une fois Postfix et Dovecot installé , configurer en fonction des besoins . Pour Postfix, les paramètres de base, tels que le nom de domaine, les restrictions d'envoi, les paramètres de sécurité, etc. Pour Dovecot,  les paramètres de stockage, les restrictions d'accès, les protocoles à utiliser, etc.
4.	Après avoir configuré Postfix et Dovecot, créer des comptes de messagerie pour les employés de WoodyToys en utilisant le format nom.prenom@woodytoys.be. Ensuite, créer une boîte mail pour chaque compte d'utilisateur en utilisant Dovecot. Egalement configurer les adresses mail génériques, comme contact@woodytoys.be et b2b@woodytoys.be.
5.	Une fois les comptes de messagerie configuré, configurer un client mail sur les ordinateurs des employés. Dans notre cas Microsoft Outlook. 
6.	Mise en place d'un système de sauvegarde régulière des serveurs mail et des boîtes mail des utilisateurs pour éviter de perdre des informations en cas de problèmes.
# 6.	Sources.
*	https://medium.com/swlh/setting-your-own-mail-server-in-10-steps-56bcf9b88c7d consulté pour la dernière fois le 6/3/2023
*	https://geekflare.com/self-hosted-email-server/ consulté pour la dernière fois le 6/3/2023
*	https://www.plesk.com/blog/various/postfix-vs-sendmail-vs-exim/ consulté pour la dernière fois le 6/3/2023
*	https://fr.wikipedia.org/wiki/Simple_Authentication_and_Security_Layer consulté pour la dernière fois le 6/3/2023
*	ChatGPT : J'ai utilisé l'outil ChatGPT d'abord en lui posant des questions large du style (comment devrais je mettre en place un service web de A à Z) pour ensuite affiner ses réponses. Lors des réponses du chat bot, j'allais systématiquement vérifier ses réponses sur des sites internet fiables. je lui demandais de répondre à mes questions sur base du cahier des charges que je lui avait préalablement donné.  