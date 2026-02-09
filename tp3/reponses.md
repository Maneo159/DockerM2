# TP3 : Architecture Multi-Services - Réponses

## Exercice 1 : Compose basique

Lancez la stack :
```
docker compose up -d
```

Vérifiez les services :
```
docker compose ps
```

Connectez-vous à Adminer : ouvrir http://localhost:8080 (DB: evaldb, user: evaluser, password: evalpass)

Questions :

**Comment voir les logs des deux services en temps réel ?**
```
docker compose logs -f
```

**Comment accéder au CLI PostgreSQL depuis l'extérieur ?**
```
docker exec -it eval-db psql -U evaluser -d evaldb
```

## Exercice 2 : Application multi-tiers


**Quel est l'avantage d'un réseau personnalisé par rapport au réseau par défaut ?**

Un réseau personnalisé permet de mieux organiser les conteneurs, d’éviter les conflits de noms et d’améliorer l’isolation entre les services.


## Exercice 3 : Reverse Proxy Nginx

**Comment vérifier que Redis met bien en cache les données ?**

Appeler plusieurs fois /api/stats et vérifier le champ "source" retourné

**Que se passe-t-il si vous arrêtez le service Redis ?**

Les requêtes /api/stats vont toujours fonctionner mais seront servies à partir de la base de données (pas de cache)


## Exercice 4 : Environnements

```
version: "3.8"

services:
  db:
    image: postgres:15-alpine
    container_name: eval-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - eval-network

  adminer:
    image: adminer:latest
    container_name: eval-adminer
    ports:
      - "8080:8080"
    depends_on:
      - db
    networks:
      - eval-network

  redis:
    image: redis:7-alpine
    container_name: eval-redis
    volumes:
      - redis-data:/data
    networks:
      - eval-network

  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    container_name: eval-api
    environment:
      DB_HOST: db
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      DB_NAME: ${POSTGRES_DB}
      REDIS_HOST: redis
      PORT: ${API_PORT}
    depends_on:
      - db
      - redis
    ports:
      - "3000:3000"
    networks:
      - eval-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    container_name: eval-nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/index.html:/usr/share/nginx/html/index.html:ro
    depends_on:
      - api
    networks:
      - eval-network

volumes:
  db-data:
  redis-data:

networks:
  eval-network:
    driver: bridge
```
