# Schéma de l'infrastructure de conteneurisation
![infrastructure-conteneurs](https://user-images.githubusercontent.com/116923453/225044439-2c2bb82b-09b3-4da8-b35c-50e5104872bb.png)
## Explication
- Azure VNet : Azure permet de créer un réseau virtuel dans lequel on peut définir toutes les zones ainsi que l'accès à leur services. Ainsi qu'attribuer des adresses IP publiques pour accéder par exemple aux sites web.
- Azure passerelle VPN : permet de communiquer entre les zones de manière sécurisé et chiffrer.
- Azure Container Instances : permet de lancer des containers docker.
- Azure firewall : permet de placer des firewalls pour contrôler le trafic.