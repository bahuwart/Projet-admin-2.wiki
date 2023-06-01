## configuration générale

On a une partie interne et un partie externe. 
La partie interne est accessible seulement de l'interne et permet de résoudre les différents services interne tandis que la partie externe permet à tout le monde d'accéder au ressources dns public notamment le site b2b et www.

## DNS interne

Pour le dns interne il faut faire en sorte d'accepter seulement certaine adresse ip. 

```
        allow-recursion {
                172.18.0.0/16;
                127.0.0.1/32;
        };
```