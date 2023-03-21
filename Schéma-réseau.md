
![architecture](https://user-images.githubusercontent.com/71373280/226675749-c27bde2f-dc1d-4c52-a1b7-dcbcf9b57f7c.png)


# Explication
### DMZ
Dans la DMZ se trouve les services qui peuvent être joins depuis internet. L'accès depuis Internet à la DMZ est occupé par un firewall pour augmenter la sécurité. 


Les services de la DMZ comprennent : 
- un serveur web qui sera utilisé pour le site web vitrine et le site B2B dynamique
- le service mail
- le SOA externe

### Trusted zone
Dans la Trusted zone nous mettons les services qui peuvent être joins depuis l'intérieur mais dont les services externes ont aussi besoin.
C'est pour cela que le SOA interne ainsi que l'intranet se trouvent dans la Trusted zone mais aussi la DB qui envoie les informations dont le web dynamique a besoin. La Trusted zone est protégée par le même firewall que la DMZ.

### LAN
Dans la LAN se trouve les postes interne de l'entreprise, chacun de ceux-ci se trouvent dans une VLAN différente qui possède chacune une IP différente.

### Firewall
Nous avons décidé de mettre qu'un seul firewall pour facilité la construction de notre réseau. Deux firewall auraient pu être mis en place pour augmenter la sécurité de notre réseau, de la DB, etc., mais il n'était pas nécessaire de faire ainsi dans le cadre de notre projet vu que nous ne faisons qu'un prototype que ne sert que de teste. 