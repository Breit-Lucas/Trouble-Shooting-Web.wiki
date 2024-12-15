# Situation 1 : Problème d'affichage du site blog.woodytoys.lab

## Constatation du problème

### Links

Je vais faire un `links` vers `www.woodytoys.lab` et `blog.woodytoys.lab`.

![Capture d'écran 2024-12-15 153743](https://github.com/user-attachments/assets/82b92e6f-f767-4007-b07e-5b49d7973583)
![Capture d'écran 2024-12-15 153753](https://github.com/user-attachments/assets/3ff38c65-80e5-456e-b0e9-e4231d182218)

Nous pouvons voir que vers `www.woodytoys.lab`, cela fonctionne très bien.

![Capture d'écran 2024-12-15 153812](https://github.com/user-attachments/assets/ee02d585-7c6f-4ddd-9e03-a98c4738f987)
![Capture d'écran 2024-12-15 153820](https://github.com/user-attachments/assets/7507d2e6-f944-48f6-aae4-9d40035dee78)

La page `blog.woodytoys.lab` est accessible via la commande `links` sans problème, mais elle ne s'affiche pas correctement. En effet, le mot "blog" devrait être visible à la place de "WWW", ce qui suggère probablement un problème de configuration du serveur web ou du contenu de la page que l'outil "links" tente d'afficher.

## Récupération des symptômes

### Capture Wireshark

Je fais une capture Wireshark entre le switch et le serveur web et je fais ma requête HTTP sur le poste direction vers le domaine `blog.woodytoys.lab`.

![Capture d'écran 2024-12-15 154541](https://github.com/user-attachments/assets/f712a651-799f-4c84-956b-999ee4f5637d)

On peut voir que la requête se passe sans problème. Le code 200 OK nous le confirme.

### Netstat

Je vais faire un `netstat -nltp` sur le serveur web.

![Capture d'écran 2024-12-15 154738](https://github.com/user-attachments/assets/bd6969f5-0327-4f1c-8ace-035ca921589d)

Attention !!! D'après la capture d'écran, on peut voir que le serveur Apache est en écoute sur deux ports : 80 (port standard HTTP) et 8000. Le port 80 est le port par défaut pour les connexions HTTP. Si je veux accéder à `http://blog.woodytoys.lab/`, c'est normalement ce port qui est utilisé. Vu que `links` ne renvoie pas le contenu attendu, il est possible que le contenu attendu pour `blog.woodytoys.lab` soit servi sur le port 8000 au lieu du port 80.

Si "www" est affiché sur le port 80 et "blog" est configuré sur le port 8000, le comportement observé pourrait être dû à :

- Une mauvaise configuration des Virtual Hosts ou une absence de redirection ou un oubli de standardisation.

## Commande `apache2ctl -S` :
J'utilise cette commande pour vérifier la configuration du serveur ce qui me donnera plus d'informations.

![Capture d'écran 2024-12-15 154912](https://github.com/user-attachments/assets/9c9258cb-3ad2-4321-8449-a2e98a288e5b)

On peut voir que `www.woodytoys.lab` écoute bien sur le port 80, mais que ce n'est pas le cas de `blog.woodytoys.lab`, qui lui, écoute sur le port 8000. Ce n'est pas normal !

Il faut donc vérifier si le site `blog` est configuré sur le port 8000.

Cela nous apportera deux informations si ce test réussit :

1. Cela nous confirmera qu'il existe un VirtualHost pour le site `blog`.
2. Cela nous confirmera qu'il est simplement configuré sur le mauvais port (8000 à la place du port 80).

Je teste donc la connexion sur le port 8000 :

![Capture d'écran 2024-12-15 155038](https://github.com/user-attachments/assets/995e2b77-c26d-4eee-bcaf-e27d941ba7dc)
![Capture d'écran 2024-12-15 155050](https://github.com/user-attachments/assets/3becbf82-f3f9-41ee-9a3e-4b81902a6e34)

Cela fonctionne bien, ce qui confirme les hypothèses.

### Vérification du fichier de configuration du Virtual Host blog

J'affiche la configuration du fichier de configuration du Virtual Host `blog` avec la commande `cat /etc/apache2/sites-available/blog-woodytoys-lab.conf`.

![Capture d'écran 2024-12-15 155215](https://github.com/user-attachments/assets/c45ce91e-b394-4f4d-aa22-2b20da932842)

On peut voir dans le fichier que c'est le port 8000 qui est attribué au Virtual Host `blog` au lieu du 80.

## Description du problème

L'erreur se trouve dans le fichier de configuration du Virtual Host `blog.woodytoys.lab` où le port donné est le 8000 au lieu du 80.

## Proposition de solution

Il suffit de modifier la configuration du fichier de configuration avec la commande `nano /etc/apache2/sites-available/blog-woodytoys-lab.conf` et de remplacer 8000 par 80 pour que le contenu attendu sur `blog` soit servi sur le port 80.

Il ne faut pas oublier de relancer Apache après avoir modifié la configuration avec `apache2ctl restart`.

Je vérifie maintenant si la page `blog.woodytoys.lab` s'affiche correctement.

![Capture d'écran 2024-12-15 155322](https://github.com/user-attachments/assets/44b97e74-6d4c-4c7a-b640-f18111af557f)
![Capture d'écran 2024-12-15 155050](https://github.com/user-attachments/assets/f2d394eb-a28c-456d-be4b-e5aa26540012)
