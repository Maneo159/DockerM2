## Exercice 1 : Premiers pas

### 1.1 Vérification de l'installation 


**Commande attendue :**

```
docker --version
```
Version : Docker version 29.0.1, build eedd969

### 1.2 Téléchargement d'images 

```
docker pull nginx:alpine
docker pull redis:7-alpine
```

Taille des images :

nginx:alpine = 26MB
redis:7-alpine = 17.2MB

Pourquoi alpine?

Les images Alpine sont très légères car basées sur une distribution minimale


### 1.3 Liste des images 

```
docker images
```
J'ai deux images : 

nginx:alpine
redis:7-alpine

## Exercice 2 : Gestion des conteneurs 

### 2.1 Lancer un conteneur Nginx 

```
docker run -d --name web-eval -p 8080:80 nginx:alpine
```


### 2.2 Inspection du conteneur 

Informations :

Adresse IP : 172.17.0.2

Statut : running

Date de création :2026-02-09T09:27:40.797549332Z

### 2.3 Logs et processus 

Logs (10 dernières lignes) :
```
docker logs --tail 10 web-eval
```

Processus en cours :
````
docker top web-eval
```

### 2.4 Exécution de commandes

Ouverture d’un shell :

```
docker exec -it web-eval sh
```

Dans le conteneur :
```
echo "Manéo" > /tmp/evaluation.txt
ls /tmp/evaluation.txt
exit
```

## Exercice 3 : Cycle de vie 

### 3.1 Arrêt et redémarrage 

```
docker stop web-eval
docker ps -a
docker start web-eval
```

Vérification du fichier :
```
docker exec web-eval cat /tmp/evaluation.txt
```

**Question :** Le fichier existe-t-il toujours ? Pourquoi ?

Oui, le fichier existe toujours car le conteneur a été arrêté puis redémarré, mais pas supprimé. Le fichier est donc conservé

### 3.2 Création d'un conteneur Redis 

```
docker run -d --name cache-eval redis:7-alpine
```


Connexion au CLI Redis :
```
docker exec -it cache-eval redis-cli
SET evaluation "reussie"
GET evaluation
```

### 3.3 Gestion multiple 

Lister les conteneurs 

```
docker ps -a
```

Arrêter les conteneurs

```
docker stop $(docker ps -q)
```

Supprimer les dockers arrêtés 

```
docker rm $(docker ps -aq)
```

**Question :**
- Quelle est la différence entre `docker stop` et `docker rm` ?

docker stop est utilisé pour arrêter un conteneur en cours d’exécution.

docker rm pour supprimer un conteneur (il doit être arrêté).


## Exercice 4 : Volumes et persistance 

### 4.1 Création d'un volume 

```
docker volume create data-eval
```

### 4.2 Utilisation du volume

```
docker run --rm -v data-eval:/data alpine sh -c "echo 'contenu persistant' > /data/persistant.txt"
```

### 4.3 Vérification de la persistance

```
docker run --rm -v data-eval:/data alpine cat /data/persistant.txt
```

**Question :** Expliquez pourquoi les données persistent entre les conteneurs.

Les données persistent car elles sont stockées dans un volume Docker, donc indépendant des conteneurs

## Nettoyage

```
docker rm -f web-eval cache-eval
docker volume rm data-eval
```