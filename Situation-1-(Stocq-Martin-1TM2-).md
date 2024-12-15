# Situation 1 : Problème d'affichage de la page blog.woodytoys.lab

## 1. Constatation du problème

### Utilisation de Links
# Test d'accès à www.woodytoys.lab
# Le site se charge correctement
links www.woodytoys.lab

# Test d'accès à blog.woodytoys.lab
# Le site ne s'affiche pas correctement et affiche "WWW" au lieu de "BLOG"
links blog.woodytoys.lab

# Résultats observés :
# - L'accès à www.woodytoys.lab fonctionne correctement.
# - L'accès à blog.woodytoys.lab affiche "WWW" à la place de "BLOG", ce qui suggère un problème de configuration.

# Voici des captures d'écran des résultats observés :

# Capture de www.woodytoys.lab avec Links
![Capture d'écran 2024-12-15 153743](https://github.com/user-attachments/assets/82b92e6f-f767-4007-b07e-5b49d7973583)
![Capture d'écran 2024-12-15 153753](https://github.com/user-attachments/assets/3ff38c65-80e5-456e-b0e9-e4231d182218)

# Capture de blog.woodytoys.lab avec Links
![Capture d'écran 2024-12-15 153812](https://github.com/user-attachments/assets/ee02d585-7c6f-4ddd-9e03-a98c4738f987)
![Capture d'écran 2024-12-15 153820](https://github.com/user-attachments/assets/7507d2e6-f944-48f6-aae4-9d40035dee78)

## 2. Récupération des symptômes

### Capture de la requête HTTP avec Wireshark
# Je capture les paquets entre le switch et le serveur web pour analyser la requête HTTP vers blog.woodytoys.lab
wireshark -i eth0 -f "host blog.woodytoys.lab" 

# Résultat observé :
# - Le code HTTP 200 OK confirme que la requête a été traitée correctement par le serveur.

![Capture d'écran 2024-12-15 154541](https://github.com/user-attachments/assets/f712a651-799f-4c84-956b-999ee4f5637d)

### Vérification des connexions avec Netstat
# Je vérifie les ports sur lesquels Apache écoute en utilisant la commande netstat
netstat -nltp | grep apache2

# Résultat observé :
# Le serveur Apache écoute sur les ports 80 (HTTP standard) et 8000.

![Capture d'écran 2024-12-15 154738](https://github.com/user-attachments/assets/bd6969f5-0327-4f1c-8ace-035ca921589d)

## 3. Analyse de la configuration Apache

### Vérification des Virtual Hosts avec apache2ctl
# Je vérifie la configuration des Virtual Hosts pour détecter des erreurs de port
apache2ctl -S

# Résultat observé :
# - Le Virtual Host pour www.woodytoys.lab est bien configuré pour écouter sur le port 80.
# - Le Virtual Host pour blog.woodytoys.lab est configuré pour écouter sur le port 8000 (erreur de configuration).

![Capture d'écran 2024-12-15 154912](https://github.com/user-attachments/assets/9c9258cb-3ad2-4321-8449-a2e98a288e5b)

### Test de la connexion sur le port 8000
# Je teste la connexion sur le port 8000 pour voir si blog.woodytoys.lab est accessible sur ce port
curl http://blog.woodytoys.lab:8000

# Résultat observé :
# Le site fonctionne bien sur le port 8000, ce qui confirme que la configuration du Virtual Host est incorrecte (port 8000 au lieu du port 80).

![Capture d'écran 2024-12-15 155038](https://github.com/user-attachments/assets/2f0db615-7e7c-4acb-93ee-2cccdfa5234b)
![Capture d'écran 2024-12-15 155050](https://github.com/user-attachments/assets/3becbf82-f3f9-41ee-9a3e-4b81902a6e34)

## 4. Analyse du fichier de configuration Apache du Virtual Host

### Vérification du fichier de configuration du Virtual Host
# Je consulte la configuration du Virtual Host pour blog.woodytoys.lab
cat /etc/apache2/sites-available/blog-woodytoys-lab.conf

# Résultat observé :
# Le port 8000 est spécifié au lieu du port 80 pour blog.woodytoys.lab.

![Capture d'écran 2024-12-15 155215](https://github.com/user-attachments/assets/c45ce91e-b394-4f4d-aa22-2b20da932842)

## 5. Proposition de solution

### Correction de la configuration du Virtual Host
# Je modifie le fichier de configuration pour remplacer le port 8000 par 80
nano /etc/apache2/sites-available/blog-woodytoys-lab.conf

# Je remplace 8000 par 80 dans le fichier de configuration du Virtual Host.

### Redémarrage d'Apache
# Après modification, je redémarre Apache pour appliquer la nouvelle configuration
apache2ctl restart

## 6. Vérification finale

### Vérification de l'affichage de la page blog.woodytoys.lab
# Je teste à nouveau l'affichage de blog.woodytoys.lab après la modification
links blog.woodytoys.lab

# Résultat attendu :
# La page blog.woodytoys.lab s'affiche correctement avec "blog" au lieu de "WWW".

![Capture d'écran 2024-12-15 155322](https://github.com/user-attachments/assets/44b97e74-6d4c-4c7a-b640-f18111af557f)
![Capture d'écran 2024-12-15 155050](https://github.com/user-attachments/assets/f2d394eb-a28c-456d-be4b-e5aa26540012)
