# Situation 2

## Constatation du problème

### Links

Le links vers la page http://www.woodytoys.lab n'est pas atteignable. 

![image](https://github.com/user-attachments/assets/04306e19-c73c-4c8d-b9ec-e44d5088dcf6)

En revanche, le links vers la page http://blog.woodytoys.lab, lui fonctionne bien.

![image](https://github.com/user-attachments/assets/ef79ccb0-cc97-411f-a881-5f5d75a516b3)

## Récupération des symptômes 

Vu qu'on sait grâce à la photo d'erreur juste au dessus, que l'on a l'erreur "The requested URL was not found on this server." C'est une erreur 404. Qui indique que la ressource recherchée n'est pas trouvée.

### Dig

J'ai fait deux dig, l'un vers www.woodytoys.lab et l'autre vers blog.woodytoys.lab. 
Les deux sont une réussite donc pas de problème de ce coté là.

![image](https://github.com/user-attachments/assets/e68c8fab-d8c8-4326-811a-1e807d3fa8dd)

![image](https://github.com/user-attachments/assets/479a05d0-d026-4077-be08-d73293ecb8d7)

### Ping

J'ai également fait un ping vers www.woodytoys.lab et blog.woodytoys.lab. Les deux sont également une réussite.

![image](https://github.com/user-attachments/assets/add4cc63-f888-4d72-87ec-2152c9c2816d)

![image](https://github.com/user-attachments/assets/9e0ab8ab-a1af-40b1-94e2-b7b035ba5056)

### Capture Wireshark

Ici en faisant une **Capture Wireshark**, cela confirme le problème. On voit au niveau de la trame 6 que l'on a la même erreur que lorsque que l'on essaye de faire un links, "404 Error". Qui part de la requête GET HTTP/1.1. Le GET signifie l'action. Donc il demande la ressource par défaut. C'est donc très fortement une question de mal-configuration des fichiers **Apache**.
Je vais donc aller jeter un coup d'œil dans le(s) fichier(s) de configuration(s) **Apache**.

![image](https://github.com/user-attachments/assets/a7ccf730-69e1-4bd5-b367-b78354123e3f)

### Verification des fichiers

Je vais d'abord vérifier qu'il y a bien un fichier html à lire. Il y'en a 4.

![image](https://github.com/user-attachments/assets/48be5f4a-e727-4421-80a5-e31023a289b7)

Je vais ensuite aller voir le "DocumentRoot".

![image](https://github.com/user-attachments/assets/0d38bda6-a4c6-42a1-8f82-d3be00e69b2d)

Il est mis qu'un répertoire est bien existant ("/var/www/html/www").
Je vais vérifier si il existe réellement. Et c'est bien le cas.

![image](https://github.com/user-attachments/assets/f15ceeee-d91b-4cbb-a073-18170146270a)

D'autre part on a pu voir le problème. Juste en dessous du "DocumentRoot", on a le DirectoryIndex.
DirectoryIndex permet de changer la valeur par défaut par une autre que l'on choisi manuellement.
Ici, sa valeur est fixée à : "home.html". Or la valeur habituelle est "index.html". De plus, dans le répertoire "www", il y a seulement un fichier html qui s'appelle "index.html".

![image](https://github.com/user-attachments/assets/53f23ab3-d4a2-428a-8a56-71fba5231621)

## Explication du bug

C'est une erreur de référencement. On a donc soit le choix de garder l'option DirectoryIndex et sa valeur ("home.html") mais donc il faut aller changer le nom du fichier html dans le repertoire "www" (photo ci-dessus). Ou alors, retirer l'option DirectoryIndex et le problème sera directement réglé.

## Réparation du problème

Je vais donc retirer laisser l'option avec la valeur par défaut "index.html".

![image](https://github.com/user-attachments/assets/2dc6560c-4c26-4767-8b1b-711938ae0630)

Il faut maintenant relancer **Apache** (apache2ctl restart).

## Preuve de fonctionnement

Voilà maintenant cela fonctionne ! 

![image](https://github.com/user-attachments/assets/6b4a649f-0c81-4906-8423-eab5b5df5d8f)

