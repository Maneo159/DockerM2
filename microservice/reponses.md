# TP Microservices - Réponses

## Architecture

Stack avec 6 containers:
- **ui** (nginx): Frontend React build - port 80 interne
- **catalog-service** (Node.js): GET /products - port 3000
- **order-service** (Node.js): POST/GET /orders + PostgreSQL - port 3001
- **shop-db** (PostgreSQL 15): Database avec table orders
- **gateway** (nginx): Reverse proxy - port 8080 externe

Réseau: shop-net (bridge)

## Démarrage

```
cd evaluation-docker/microservice
docker compose up -d --build
docker compose ps
```

Tous les services doivent être healthy.

## Tests des endpoints

Frontend React:
```
curl http://localhost:8080/ui/
```

Produits (via gateway):
```
curl http://localhost:8080/catalog/products
```

Commandes (via gateway):
```
curl -X POST http://localhost:8080/orders/orders \
  -H "Content-Type: application/json" \
  -d '{"product": "Laptop", "quantity": 1, "price": 999}'

curl http://localhost:8080/orders/orders
```

## Solution du problème MIME type

**Problème initial:** Frontend React affichait "page blanche" avec erreur "Expected a JavaScript module but got text/plain"

**Cause:** nginx.conf manquait la configuration des types MIME pour les assets Vite (.js, .css, etc.)

**Solution:** Ajouter dans gateway/nginx.conf et frontend/nginx.conf:
```
include /etc/nginx/mime.types;
default_type application/octet-stream;
```

**Résultat:** Content-Type correct (application/javascript), React se charge et affiche "ShopLite"

## Structure des fichiers

```
microservice/
├── docker-compose.yml
├── .env
├── services/
│   ├── catalog-service/
│   ├── order-service/
│   └── (plus db.js pour PostgreSQL)
├── frontend/
│   ├── Dockerfile (multi-stage)
│   ├── nginx.conf (avec MIME types)
│   ├── vite.config.js (base: /ui/)
│   └── src/
├── gateway/
│   └── nginx.conf (avec routes /catalog/, /orders/, /ui/)
└── infra/
    └── postgres/
        └── init.sql

```

## Vérification finale

```
docker compose ps
docker compose logs gateway | tail -20
curl -I http://localhost:8080/ui/assets/index-*.js
```

Vérifier Content-Type: application/javascript
