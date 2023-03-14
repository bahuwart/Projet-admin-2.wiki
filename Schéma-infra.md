# Schéma de l'infrastructure de conteneurisation
![Infrastructure](https://user-images.githubusercontent.com/116266177/225056251-5e4c40b6-f2bf-4e56-9059-d554ce04257a.png)
## Explication
- Azure VNet : Azure permet de créer un réseau virtuel dans lequel on peut définir toutes les zones ainsi que l'accès à leur services. Ainsi qu'attribuer des adresses IP publiques pour accéder par exemple aux sites web.
- Azure passerelle VPN : permet de communiquer entre les zones de manière sécurisé et chiffrer.
- Azure Container Instances : permet de lancer des containers docker.
- Azure firewall : permet de placer des firewalls pour contrôler le trafic.
