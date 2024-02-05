# CLI Docker

* `docker <type d'objet> <opération>` : Exécuter une opération sur un type d'objet précis. Les types d'objets vus sont **container**, **image**, **network**, **volume**. (exception usuelle possible)

## Container

* `docker run <nom-image> [/bin/bash]` : Créer un container au départ d’une image en indiquant le nom de l’image (si cette image n’existe pas sur l’hôte, elle sera automatiquement téléchargée depuis le registre Docker Hub). Pour lancer un shell sur le container, il faut ajouter **/bin/bash** comme commande supplémentaire.
  * `-d` : Lancer le container en mode daemon, ce qui permet de récupérer le prompt de la console après son démarrage. Ce paramètre est utile lorsqu’on lance un container de service, qui va tourner en arrière-plan et ne nécessitera pas d’interaction.
  * `--name <nom>` : Assigner un nom personnalisé au container, pour l’identifier et le  référencer plus facilement par la suite. 
  * `-it` : Interagir avec le conteneur via un shell (nécessite l'utilisation de la commande supplémentaire **/bin/bash**)
  * `-p <host port>:<container port>[/udp]` : Réalise la publication du port qui va relier un port (tcp ou udp) sur l’hôte et un port (éventuellement différent) sur le container. Par défaut, le port du container sera ouvert en tcp.
* `docker ps` / `docker container ls` : Donner un certain nombre d’informations précieuses, comme l’identifiant du container, son nom (soit généré automatiquement, soit spécifié par l’utilisateur), et des informations concernant les ports, réseaux, volumes associés au container.
  * `-a` : Etendre l’affichage aux containers arrêtés : cela permet parfois de retrouver la trace d’un container qui devrait tourner mais qui s’est crashé.
* `docker start <nom/id>` : Démarrer l’exécution d’un container déjà créé
* `docker stop <nom/id>` : Arrêter l’exécution d’un container déjà créé
* `docker exec -it <nom container> /bin/bash` : Ouvrir un shell sur un container démarré en arrière plan (mode daemon)
* `docker (container) inspect <nom/id>` : Récupérer toutes les informations systèmes liées à un container (dont par exemple l’adresse IP)
* `docker logs <nom/id>` : récupérer tous les logs qui ont été générés par l’exécution de la commande de démarrage sur le stdout et le stderr du processus correspondant

## Images

* `docker images` / `docker images ls` : Lister les images disponibles sur un hôte
* `docker (image) pull <nom de l'image>` : Pour récupérer une image depuis un repository distant (Docker Hub par défaut). Lorsqu’un docker run est effectué sur une image absente, Docker s’occupait de la télécharger depuis le Docker Hub.  En pratique, il a effectué l’équivalent d’un **docker pull nginx**.
* `docker (image) push <nom de l'image>` : Pour envoyer une image sur le DockerHub
* `docker commit` : Enregistrer l'état actuel d'un container (couche supérieure inscriptible) par dessus  les couches de l’image d’origine du conteneur pour en faire une nouvelle image.
* `docker build -t <tag> <chemin du Dockerfile>` : Construire une image sur base d’un Dockerfile. Le tag sera utilisé comme identifiant de l’image. 

# Dockerfile
Un fichier Dockerfile est un simple fichier texte listant des commandes.  
  
* `FROM <image>` : Indique l’image de base par dessus laquelle la nouvelle image sera construite.  
* `MAINTAINER <nom>` : Documente le nom du responsable du fichier
* `RUN <commande>` : Indique une commande à exécuter dans la nouvelle couche à rajouter sur le système de fichiers. 
* `COPY <src> <dst>` : Copie un fichier depuis l’hôte (au départ du répertoire source) vers la destination, à savoir le système de fichiers de l’image
* `ENV <key> <value>` : Définit une variable d’environnement pour l’image
* `EXPOSE <port>` : Indique que l’application qui tournera dans le container écoutera sur le port indiqué. Cette instruction ne modifie pas le comportement du container ni ne rend le port accessible de l’extérieur. Il s’agit juste d’une documentation de l’existence de cette ouverture de port pour le futur utilisateur de l’image.  
* `VOLUME <point de montage>` : Indique un répertoire de montage pour un volume.  Le nom du volume sera spécifié lors du lancement du container.  
* `CMD [<commande>]` : Indique quelle commande exécuter au démarrage du container, si aucune commande n’a été indiquée dans le “docker run”
* `ENTRYPOINT [<commande>]` : Indique également la commande de démarrage du container. Contrairement à CMD, lorsque ENTRYPOINT est utilisé, le dernier paramètre du ‘docker run’ ne va pas écraser la commande ENTRYPOINT mais y être concaténé. 