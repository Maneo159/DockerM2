# TP2 : Dockerfile et Construction d'Images - Réponses

## Exercice 1 : Dockerfile basique 

### 1.2 Build et test 

Image construite : `eval-app:v1`
- Taille de l'image : 189 MB
- Nombre de layers : 16 layers (voir docker history)

Commande pour voir l'historique des layers :
```
docker history eval-app:v1
```

Test du conteneur :
```
docker run -d -p 3001:3000 --name eval-app-v1 eval-app:v1
curl http://localhost:3001
```

Réponse obtenue :
```
{"message":"Hello from Docker!","timestamp":"2026-02-09T10:50:24.893Z","hostname":"464b923578b2"}
```

Questions répondues :
- Combien de layers l'image contient-elle ?
Il y a 16 layers dans l'image

- Quelle commande permet de voir l'historique des layers ?
 ```
 docker history eval-app:v1
 ```


## Exercice 2 : Optimisation du Dockerfile 

### 2.1 Cache des dépendances 

**Question** : Expliquez pourquoi cette approche est plus efficace.
Cette approche est plus efficace car Docker peut réutiliser le cache des layers tant que package.json ne change pas, évitant de réinstaller les dépendances à chaque modification du code

### 2.2 Multi-stage build 

Image construite : `eval-app:v2`
- Taille de l'image : 183 MB
- Réduction de taille : 6 MB de réduction par rapport à v1 (189 MB → 183 MB)
L’image v2 est plus légère que v1 car elle ne contient pas les dépendances de développement.

### 2.3 Utilisateur non-root 

Modifications :
```
RUN adduser -D -u 1001 appuser
USER appuser
```

**Question :** Pourquoi est-ce important pour la sécurité ?
Exécuter l’application avec un utilisateur non-root limite l’impact d’une compromission et améliore la sécurité du conteneur
---

## Exercice 3 : Arguments et variables 

### 3.1 ARG et ENV 

Variables utilisées dans le Dockerfile :
```
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine


WORKDIR /app


ENV APP_ENV=production
ENV PORT=3000


COPY package.json ./
RUN npm install
COPY app.js ./


EXPOSE 3000
CMD ["npm", "start"]
```

### 3.2 Build avec arguments 

Image construite avec NODE_VERSION=20 : `eval-app:v3-node20`

Commande de build :
```
docker build -f Dockerfile.v3 -t eval-app:v3-node20 --build-arg NODE_VERSION=20 .
```

Test avec override de variable d'environnement :
```
docker run -d -p 3002:3000 -e APP_ENV=development -it eval-app:v3-node20
curl http://localhost:3002
```

Réponse obtenue :
```
{"message": "Hello from Docker!", "environment": "development", "timestamp": "2026-02-09T10:46:24.248Z", "hostname": "86dc215785e7"
}
```

Questions répondues :

Quelle est la différence entre ARG et ENV ?
ARG : Variable de build, utilisée uniquement au moment du build, pas disponible au runtime
ENV : Variable d'environnement, persistante au runtime et peut être modifiée avec "-e" lors du docker run

Comment passer une variable d'environnement au `docker run` ?
  - Avec le flag `-e` ou `--env`
  - Ou depuis un fichier avec `--env-file`


## Exercice 4 : Application Python 

### 4.1 Dockerfile Python 

```
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py ./

EXPOSE 5000


CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]

```

### 4.2 HEALTHCHECK 

Configuration du HEALTHCHECK :
```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1
```

Vérification du status :
```
eval-flask-v1   Up 42 seconds (healthy)
```