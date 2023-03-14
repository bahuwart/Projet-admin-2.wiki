
![schema_reseau](https://user-images.githubusercontent.com/116923453/225016192-62300104-8517-4f6e-a19c-e9794e030cdb.png)

# Explication
### DMZ
Dans la DMZ se trouve les services services qui peuvent être joins depuis internet. Ces services sont sont moins sécurisés car ils n'ont qu'un firewall entre eux et internet. Les services de la DMZ comprennent : 
- le web vitrine
- le service mail
- le web dynamique
- le SOA externe

### Trusted zone
Dans la Trusted zone nous mettons les services qui peuvent être joins depuis l'intérieur mais dont les services externes ont aussi besoin.
C'est pour cela que le SOA interne ainsi que l'intranet se trouvent dans la Trusted zone mais aussi la DB qui envoie les informations dont le web dynamique a besoin. La Trusted zone est protégée par un second firewall pour augmenter sa sécurité.

### LAN
Dans la LAN se trouve les postes interne de l'entreprise.

### Firewall
nous avons décidé de mettre 2 firewall pour garantir une meilleure protection des données interne de l'entreprise. Si les services internes sont directement exposés à l'internet, les requêtes des utilisateurs pourraient altérer les données cruciales.  