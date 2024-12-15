# Situation 1 : Problème d'affichage du site blog.woodytoys.lab

## Constatation du problème

### Analyse des liens

- **Lien vers www.woodytoys.lab** : Le lien fonctionne correctement.
- **Lien vers blog.woodytoys.lab** : Bien que la page soit accessible via la commande `links`, le contenu n'est pas correctement affiché. Le mot "blog" devrait être visible à la place de "WWW", suggérant un problème de configuration serveur ou de contenu.

### Observation via Wireshark

Une capture Wireshark a été réalisée pour analyser la requête HTTP envoyée vers le domaine `blog.woodytoys.lab` depuis un poste de travail.

![Capture Wireshark](https://github.com/user-attachments/assets/f712a651-799f-4c84-956b-999ee4f5637d)

- La requête retourne un code HTTP 200 OK, confirmant que la connexion avec le serveur se fait sans problème.

### Vérification du serveur avec `netstat`

Une commande `netstat -nltp` a été exécutée sur le serveur web.

![Capture Netstat](https://github.com/user-attachments/assets/bd6969f5-0327-4f1c-8ace-035ca921589d)

- Le serveur Apache écoute sur les ports 80 (HTTP standard) et 8000.
- `www.woodytoys.lab` fonctionne sur le port 80, mais `blog.woodytoys.lab` semble être servi via le port 8000.

### Analyse de la configuration d'Apache avec `apache2ctl -S`

La commande `apache2ctl -S` a été utilisée pour examiner la configuration des Virtual Hosts d'Apache.

![Capture Configuration Apache](https://github.com/user-attachments/assets/9c9258cb-3ad2-4321-8449-a2e98a288e5b)

- On observe que `www.woodytoys.lab` est configuré sur le port 80, mais que `blog.woodytoys.lab` écoute sur le port 8000, ce qui n'est pas correct pour un accès standard.

### Test de connexion sur le port 8000

Une tentative de connexion via le port 8000 a été effectuée pour vérifier si le site est servi correctement sur ce port.

![Capture Connexion Port 8000](https://github.com/user-attachments/assets/2f0db615-7c7c-4acb-93ee-2cccdfa5234b)

- La connexion sur le port 8000 a fonctionné, confirmant que le site est accessible mais uniquement via ce port.

### Vérification du fichier de configuration du Virtual Host

Le fichier de configuration du Virtual Host pour `blog.woodytoys.lab` a été examiné avec la commande `cat /etc/apache2/sites-available/blog-woodytoys-lab.conf`.

![Capture Fichier Conf Virtual Host](https://github.com/user-attachments/assets/c45ce91e-b394-4f4d-aa22-2b20da932842)

- Il a été constaté que le Virtual Host de `blog.woodytoys.lab` est configuré pour écouter sur le port 8000 au lieu du port 80.

## Description du problème

L'erreur se trouve dans la configuration du Virtual Host `blog.woodytoys.lab`, où le port est incorrectement configuré sur 8000 au lieu de 80. Cela empêche l'affichage correct de la page via le port HTTP standard.

## Proposition de solution

1. Modifier la configuration du fichier `blog-woodytoys-lab.conf` :
   - Remplacer `8000` par `80` pour que le site `blog.woodytoys.lab` soit servi sur le port HTTP standard.
   
2. Relancer Apache pour appliquer les modifications :
   - Exécuter `apache2ctl restart`.

### Vérification après modification

Une fois la modification effectuée et Apache redémarré, le site `blog.woodytoys.lab` s'affiche correctement.

![Capture Résultat Modifications](https://github.com/user-attachments/assets/44b97e74-6d4c-4c7a-b640-f18111af557f)
