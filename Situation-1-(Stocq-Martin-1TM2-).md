# Résolution du Problème de Configuration d'Apache pour blog.woodytoys.lab

## 1. Constatation du Problème

### Liens
Nous avons deux liens à tester :  
- **[www.woodytoys.lab](http://www.woodytoys.lab)**
- **[blog.woodytoys.lab](http://blog.woodytoys.lab)**

#### Vérification de la page **www.woodytoys.lab**
La page **www.woodytoys.lab** fonctionne parfaitement.

![Capture d'écran 2024-12-15 153743](https://github.com/user-attachments/assets/82b92e6f-f767-4007-b07e-5b49d7973583)  
![Capture d'écran 2024-12-15 153753](https://github.com/user-attachments/assets/3ff38c65-80e5-456e-b0e9-e4231d182218)

#### Vérification de la page **blog.woodytoys.lab**
La page **blog.woodytoys.lab** est accessible, mais elle ne s'affiche pas correctement. Au lieu de voir le mot "blog", on voit "WWW", ce qui indique un problème de configuration.

![Capture d'écran 2024-12-15 153812](https://github.com/user-attachments/assets/ee02d585-7c6f-4ddd-9e03-a98c4738f987)  
![Capture d'écran 2024-12-15 153820](https://github.com/user-attachments/assets/7507d2e6-f944-48f6-aae4-9d40035dee78)

## 2. Récupération des Symptômes

### Capture Wireshark
Une capture Wireshark montre que la requête HTTP pour **blog.woodytoys.lab** est correctement envoyée et reçoit un code **200 OK**, ce qui signifie que la requête est traitée sans erreur.

![Capture d'écran 2024-12-15 154541](https://github.com/user-attachments/assets/f712a651-799f-4c84-956b-999ee4f5637d)

### Commande `netstat` sur le serveur web
Sur le serveur web, la commande `netstat -nltp` montre que le serveur Apache est à l'écoute sur les ports **80** (HTTP) et **8000**.

![Capture d'écran 2024-12-15 154738](https://github.com/user-attachments/assets/bd6969f5-0327-4f1c-8ace-035ca921589d)

Cela suggère que **blog.woodytoys.lab** pourrait être configuré pour écouter sur le mauvais port (8000 au lieu de 80).

### Commande `apache2ctl -S`
Pour confirmer cette hypothèse, nous avons utilisé la commande `apache2ctl -S`, qui montre que **www.woodytoys.lab** écoute bien sur le port **80**, mais **blog.woodytoys.lab** est configuré sur le port **8000**.

![Capture d'écran 2024-12-15 154912](https://github.com/user-attachments/assets/9c9258cb-3ad2-4321-8449-a2e98a288e5b)

### Test sur le port 8000
En testant l'accès à **blog.woodytoys.lab** sur le port 8000, la page fonctionne bien, ce qui confirme que le contenu est servi via ce port.

![Capture d'écran 2024-12-15 155038](https://github.com/user-attachments/assets/2f0db615-7c7c-4acb-93ee-2cccdfa5234b)  
![Capture d'écran 2024-12-15 155050](https://github.com/user-attachments/assets/3becbf82-f3f9-41ee-9a3e-4b81902a6e34)

## 3. Analyse et Diagnostic

Le problème vient de la configuration du Virtual Host pour **blog.woodytoys.lab**. Actuellement, le port 8000 est spécifié dans le fichier de configuration, alors que le port standard **80** devrait être utilisé pour ce domaine.

### Vérification du fichier de configuration du Virtual Host
Le fichier de configuration du Virtual Host pour **blog.woodytoys.lab** indique que le port **8000** est configuré, ce qui explique pourquoi la page ne s'affiche pas correctement lorsque le port **80** est utilisé.

```bash
cat /etc/apache2/sites-available/blog-woodytoys-lab.conf
