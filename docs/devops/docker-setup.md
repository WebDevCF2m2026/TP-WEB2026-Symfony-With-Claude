# Stack Docker de développement

Stack définie dans `compose.yaml` (projet Compose `tambo`). Configuration des images dans `docker/`.

## Services et ports

Tous les ports publiés sont liés à `127.0.0.1` (non exposés au réseau local).

| Service | Image | Accès |
|---|---|---|
| `nginx` | `nginx:1.28-alpine` | http://localhost:8000 |
| `php` | build `docker/php/Dockerfile` (`php:8.5-fpm`) | FPM sur `php:9000` (interne) |
| `database` | `mariadb:11.4` | `127.0.0.1:3306` |
| `phpmyadmin` | `phpmyadmin:5.2` | http://localhost:8080 |
| `mailer` | `axllent/mailpit:v1.21` | http://localhost:8025 (SMTP `mailer:1025`, réseau interne uniquement) |

- Séparation stricte nginx / php-fpm ; aucun Node.js (AssetMapper).
- Extensions PHP : `intl`, `pdo_mysql`, `gd` (jpeg, webp, freetype), `zip`, OPcache (compilé d'office en PHP 8.5, activé dans `docker/php/conf.d/app.ini`). Composer 2, `git` et `unzip` présents.
- `nginx` sert directement `public/uploads/products/` ; seul `public/index.php` est exécuté, tout autre `.php` renvoie 404.
- `php` démarre après `database` (healthcheck `healthcheck.sh --connect --innodb_initialized`).
- Base : volume nommé `database_data`, charset `utf8mb4`.

## Commandes

```bash
docker compose up -d --build        # démarrer (et construire)
docker compose ps                   # état des services
docker compose logs -f nginx        # journaux d'un service
docker compose exec php bash        # shell dans le conteneur php
docker compose exec php composer --version
docker compose down                 # arrêter (la base est conservée)
```

**Attention : `docker compose down -v` supprime le volume `database_data` et donc toute la base.** À ne l'utiliser que pour repartir de zéro volontairement.

## Variables et surcharge locale

Valeurs par défaut de DEV (aucun vrai secret), surchargeables par variable d'environnement :
`TAMBO_UID`, `TAMBO_GID` (1000), `TAMBO_DB_ROOT_PASSWORD`, `TAMBO_DB_NAME`, `TAMBO_DB_USER`, `TAMBO_DB_PASSWORD`.

Le préfixe `TAMBO_` évite tout conflit avec le `.env` Symfony (créé à l'étape 2 et commité), que `docker compose` lit aussi pour l'interpolation. Pour une surcharge personnelle, créer `compose.override.yaml` (ignoré par git, chargé automatiquement) ou un fichier non commité `.env.local` passé via `--env-file`. Ne jamais commiter de secret.

## UID/GID et WSL

`php` s'exécute sous l'utilisateur non-root `app` dont l'UID/GID sont fixés au build (défaut 1000, celui de l'utilisateur WSL) : les fichiers créés par Composer ou `make:*` appartiennent donc à l'utilisateur WSL. Si `id -u` diffère de 1000 :

```bash
TAMBO_UID=$(id -u) TAMBO_GID=$(id -g) docker compose up -d --build
```

Travailler dans le système de fichiers Linux (`/home/...`) et non dans `/mnt/c/...` (performances et droits).

## Étape 2 (squelette Symfony)

Le squelette se génère dans le conteneur `php`. Tant qu'il n'existe pas (pas de `public/index.php`), nginx renvoie une erreur 404/403/502 sur http://localhost:8000 : c'est attendu.
