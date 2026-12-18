# Étape 1 — Stack Docker de dev

<!-- Rédigée par la session principale. -->

- **Date** : 2026-12-18 05:20
- **Branche** : feature/01-docker

## Agents intervenus

| Agent | Niveau | Rôle / résultat |
|-------|--------|-----------------|
| session principale | opus | contrôle préalable (branche, Docker 29.10.2, Compose v5.8.1, ports libres), consigne à `devops` (constat M4 de l'audit n° 3 inclus), relecture des fichiers, contre-vérification de la stack, mise à jour de `PLAN.md` et `.claude/MEMORY.md`, rédaction de la fiche |
| devops | sonnet | création de la stack (5 services, projet Compose `tambo`), du dossier `docker/`, de `.dockerignore` et de `docs/devops/docker-setup.md`, compléments au `.gitignore` ; build et démarrage réels, tous les contrôles OK |
| verificateur | haiku | verdict « non exécutable » : `compose.yaml` présent mais `bin/console` absent ; aucun fichier PHP modifié |

**Échecs et reprises** : aucun

## Fichier(s) modifié(s)

- `compose.yaml` — créé
- `docker/php/Dockerfile` — créé
- `docker/php/conf.d/app.ini` — créé
- `docker/nginx/default.conf` — créé
- `.dockerignore` — créé
- `.gitignore` — modifié
- `docs/devops/docker-setup.md` — créé
- `PLAN.md` — modifié
- `.claude/MEMORY.md` — modifié
- `documentation-dev/2026-12-18_05-20_Etape-1-stack-Docker-dev.md` — créé

## Résumé des changements

- **Services** : `nginx:1.28-alpine` (8000), `php` construit sur `php:8.5-fpm`, `mariadb:11.4` (3306, volume `database_data`, healthcheck, utf8mb4), `phpmyadmin:5.2` (8080) et `axllent/mailpit:v1.21` (8025 ; le SMTP 1025 reste sur le réseau interne).
- **Ports** : tous publiés uniquement sur `127.0.0.1` (constat M4 de l'audit n° 3).
- **Image PHP** :
  - extensions intl, pdo_mysql, gd (JPEG, WebP, FreeType) et zip ; OPcache intégré à PHP 8.5, activé via `app.ini` ;
  - Composer 2.11, git et unzip ; aucun Node.js ;
  - utilisateur non-root `app` (UID/GID 1000, réglables par `TAMBO_UID` / `TAMBO_GID`).
- **Nginx** : n'exécute que `public/index.php` (tout autre `.php` renvoie 404) et sert `public/uploads/products/` directement. Le projet est monté en lecture seule.
- **Identifiants** : valeurs de dev par défaut, en variables `TAMBO_*` (pas de conflit avec le futur `.env` Symfony). Surcharge locale par `compose.override.yaml`.
- **`.gitignore`** : ajout de `compose.override.yaml`, de la clé de déchiffrement des secrets prod, de `/assets/vendor/`, des dumps SQL, des clés et certificats et de `*:Zone.Identifier` (constats M2 et M3 de l'audit n° 3, plus le constat bas Zone.Identifier).
- **Contrôles réels** :
  - `docker compose config -q` OK ;
  - `up -d --build` OK ;
  - `ps` : database et mailer healthy, les autres services Up ;
  - PHP 8.5.14, `id` → `uid=1000(app)` ;
  - HTTP 8080 → 200, 8025 → 200, 8000 → 404 (attendu sans `public/`).
- La stack est laissée démarrée ; aucune commande destructrice n'a été lancée.

## Raison

Étape 1 de `PLAN.md` : fournir l'environnement d'exécution isolé (nginx / php-fpm séparés, sans Node.js) dans lequel le squelette Symfony sera généré à l'étape 2, avec des fichiers appartenant à l'utilisateur WSL.

## Vérification

Non exécutable (attendu : `bin/console` absent tant que le squelette Symfony n'est pas généré). À revérifier dès l'étape 2. La stack elle-même a été vérifiée par `devops` et contre-vérifiée par la session principale (`docker compose ps`, `id`, curl).

## Mémoire

`.claude/MEMORY.md` mis à jour : « Point de reprise », « À faire », « Décisions » (stack Docker), « Points ouverts » (génération du squelette dans un dossier non vide, `DATABASE_URL` et `MAILER_DSN` attendus).

## Message de commit proposé

```
feat: ajouter la stack Docker de dev (nginx, php 8.5-fpm, MariaDB 11.4, phpMyAdmin, Mailpit)
```
