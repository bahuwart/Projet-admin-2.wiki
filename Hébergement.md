# Machine Virtuelle Azure
L'hébergement de nos services se fait sur une VM Azure
![Capture d’écran 2023-05-31 154701](https://github.com/bahuwart/Projet-admin-2/assets/116923453/67b6ced1-99ec-4715-bf89-3ac2172a46e4)

Pour pouvoir connecter nos services à internet, il a fallu ouvrir les ports de nos différents services que ce soit en TCP mais aussi en UDP pour les services qui en avaient besoin

![Capture d’écran 2023-05-31 154912](https://github.com/bahuwart/Projet-admin-2/assets/116923453/060a374d-c0eb-480c-8ad5-88a642dae73a)

Pour pouvoir tous accéder à la VM, il a fallu ajouter les membres du groupe dans le contôle d'accès IAM

![Capture d’écran 2023-05-31 155531](https://github.com/bahuwart/Projet-admin-2/assets/116923453/34e014aa-1bf7-457e-a1e6-e64c3d69844f)

La configuration d'une VM sur le cloud est facile car cela consiste en la même chose qu'une VM en local, la seule différence réside sur l'ouverture de ses ports à internet pour pouvoir faire des communications intermachines. 