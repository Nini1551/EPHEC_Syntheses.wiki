# TP1

## 1. Premier container

### 1.1 Hello World

`docker run hello-world`  
* Pouvez-vous expliquer avec vos mots ce qui s’est passé suite à l’exécution de cette commande?  
_La commande essaye de lancer un container sur base de l'image 'hello-world' sur le repository Docker. Puisque celui-ci n'existe pas, il est créé._

### 1.2 Observer un container

`docker container ls -a`

* Retrouvez les informations suivantes sur le container lancé précédemment :
  * Quel est son identifiant ?  _3bcfedc38ab5_
  * Quel est son nom ?  _competent_mestorf_
  * Quel est son état ?  _Exited (0)_
  * Quel est le nom de son image? Avez-vous vu au point 1.1. d’‘où cette image provenait?  _hello-world. Elle provient du repository Docker._
  * Quelle commande le container a-t-il exécuté?  /hello
* Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l’interface graphique?
_Oui, elles peuvent tout être retrouvées avec d'autres._

### 1.3 Les images

`docker images ls`

* Quelles informations voyez-vous? Quel est le lien avec ce que vous avez observé auparavant?
_La liste des images téléchargées. Il s'agit de la base utilisée par le container pour se lancer._
* Comparez l’output de cette commande avec la vue correspondante de l’interface graphique.
_On y voit l'image hello-world (son nom, son tag, son id, quand elle a été créée, sa taille)_
* Essayez de trouver la commande qui vous permettra de supprimer cette image. C’est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l’espace sur le disque!
_`docker images rm <nom/id>` / `docker rmi <nom/id>`  Il faut d'abord supprimer les containers qui se base sur l'image qu'on souhaite supprimer._

## 2. Utiliser un container

### 2.1 Interagir avec un container

`docker run -it ubuntu bash`

* A quoi servent les options i et t dans la commande ci-dessus? 
Elles permettent d'afficher et d'interagir avec le shell émuler.
* Chaque container Docker est destiné à exécuter une commande unique. Quelle est-elle dans ce cas-ci?
_Elle exécute la commande 'bash'_
* Dans le container, quels sont les processus présents? Et leurs PIDs?
_ 1 bash_
_11 ps_
* Avec quel utilisateur êtes-vous loggé?
_root_
* Votre container a-t’il accès à Internet? Qui est son résolveur? 
_Il a accès à Internet. Le résolveur est 192.168.65.7._

### 2.2 Inspecter un container
* Chaque container dispose d’une interface réseau. Quelle est l’adresse IP de l’interface de votre container?
_172.17.0.1_
* Votre container a-t’il des ports ouverts?
_Non ('HostConfig': {"PortBindings": {}})_

### 2.3. Faire tourner un service dans un container

`docker run -p80:80 --name=mon-serveur-web nginx`

* Examinez à présent le container ainsi lancé, soit depuis l’interface graphique, soit depuis la console. Que voyez-vous, au niveau des “ports” ?
_Pas de ports ouverts_
* Analysez le container et comparez les informations relatives aux ports ouverts avec celles obtenues deux étapes plus tôt. Quelle est la différence ?
_Ici, le port 80 est ouvert en tcp._

## 3. Construire des images

### 3.1. Figer un container
`docker exec -it <nom-du-container> /bin/bash`
Modifier `/usr/share/nginx/html/index.html`

Pour sauvegarder l'image :  
`docker container commit <nom-du-container> <nom-image>`  

### 3.2. Créer une image sur base d'un Dockerfile
Dockerfile configuration : 
`FROM nginx:latest`
`RUN apt update`
`RUN apt install -y nano net-tools`
`COPY index.html /usr/share/nginx/html`  
  
`index.html` : page d'accueil personnalisée du site  
  
`docker build -t <nom de l'image>` dans le répertoire pour créer une nouvelle image sur base de l'image `nginx` 

## 4. Exercices récapitulatifs

### 4.1. Démarrer un serveur Web Apache

* Trouvez une image Apache sur le Docker Hub  _httpd_
* Démarrez un container sur base de cette image et vérifiez qu’il fonctionne sur localhost via votre navigateur. _/usr/local/apache2/htdocs/index.html_
* Créez un second virtualhost sur le port 8080. `docker run -p80:80 -p8080:8080 --name=mon-apache httpd` **A CORRIGER / NE MARCHE PAS** 
* Personnalisez la page d’accueil des deux virtual hosts.
* Créez un Dockerfile permettant d’obtenir une image avec votre configuration Apache personnalisée.

### 4.2. Lancer un résolveur Bind dans un container Docker

**A COMPLETER**

### 4.3. Container avec script Python 

Placer le Dockerfile dans le même répertoire que le script (qui sera appelé _script.py_).  
  
Dockerfile :  
`FROM python:latest`  
`COPY script.py /usr/src/app/script.py`  
`CMD ["python", "/usr/src/app/script.py"]`