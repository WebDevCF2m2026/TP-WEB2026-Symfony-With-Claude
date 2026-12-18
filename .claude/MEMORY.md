# Mémoire du projet

Mémoire partagée et versionnée : décisions, préférences, points ouverts. À mettre à jour à la fin de chaque tâche significative.

## Point de reprise

- **2026-12-18** — Branche `feature/01-docker`. Étape 1 de `PLAN.md` terminée : stack Docker de dev créée et démarrée (projet Compose `tambo`, 5 services : `nginx` 1.28, `php` 8.5-fpm, `database` MariaDB 11.4 healthy, `phpmyadmin` 5.2, `mailer` Mailpit) ; documentation dans `docs/devops/docker-setup.md`. Aucun squelette Symfony (port 8000 → 404, attendu), aucun test. Prochaine étape : étape 2 (squelette Symfony 7.4 LTS `--webapp`, agent `dev-symfony`) — voir le point ouvert sur la génération dans un dossier non vide.

## À faire

- [ ] Générer le squelette Symfony 7.4 LTS `--webapp` — agent `dev-symfony`
- [ ] Installer les bundles de la stack (Vich, Liip, EasyAdmin 5, Symfony UX, fixtures + Foundry)
- [ ] Rédiger `docs/architecture/overview.md` — agent `redacteur-docs` (`docs/devops/docker-setup.md` fait à l'étape 1)
- [ ] Mettre en place la CI GitHub Actions (préproduction)

## Décisions

- Fixtures de démo : `doctrine/doctrine-fixtures-bundle` + `zenstruck/foundry` (2026-11-26).
- Poste de dev : PHP 8.4 minimum, Composer et Symfony CLI aussi installés dans WSL pour l'outillage local ; le projet s'exécute toujours dans Docker (commandes via `docker compose exec php`, pas de `symfony serve`) (2026-11-27).
- Traçabilité : la session principale (jamais un sous-agent) rédige une fiche `documentation-dev/` par action ou enchaînement, selon `_modele.md`, à partir des comptes rendus « Fin de mission » normalisés des agents ; `redacteur-docs` se limite à `docs/` et `README.md` (2026-11-30).
- Concept de la boutique (2026-12-18) :
  - Nom : **TAMBO** — slogan : « Le rythme entre vos mains. »
  - Activité : boutique e-commerce fictive spécialisée dans les **percussions du monde**.
  - Instruments : djembés, darboukas, cajóns, bongos, congas, tambourins, bendirs, handpans.
  - Public cible : musiciens débutants et confirmés.
  - Langue principale : français ; traductions futures : anglais et espagnol d'Amérique latine.
  - Identité graphique : noir charbon `#171717`, blanc cassé `#F7F5F0`, terracotta `#C65D36`, sable `#D8C3A5`, brun foncé `#49352A` ; direction artistique moderne, chaleureuse, premium, minimaliste et responsive.
- Stack Docker de dev (2026-12-18) : ports publiés uniquement sur `127.0.0.1` (8000, 8080, 8025, 3306) ; `php` tourne sous l'utilisateur `app` (UID/GID 1000 via `TAMBO_UID` / `TAMBO_GID`) pour que les fichiers générés dans le conteneur appartiennent à l'utilisateur WSL ; variables Compose préfixées `TAMBO_` (identifiants de dev par défaut, jamais de vrai secret) pour éviter tout conflit avec le `.env` Symfony ; surcharge locale par `compose.override.yaml` (non commité) ; `gd` retenu (pas `imagick`) pour LiipImagine ; seul `public/index.php` est exécuté par Nginx.

## Points ouverts

- Catégorie / type d'instrument (entité dédiée ou non, rattachement des 8 instruments) : **à décider à l'étape 4** avec `architecte` — ne pas inventer.
- Étape 2 : `composer create-project` refuse un dossier non vide — générer le squelette dans un répertoire temporaire du conteneur puis le rapatrier sans écraser `README.md`, `.gitignore`, etc. `DATABASE_URL` attendu en dev : `mysql://tambo:tambo_dev@database:3306/tambo?serverVersion=11.4.x-MariaDB&charset=utf8mb4` ; `MAILER_DSN=smtp://mailer:1025`.
