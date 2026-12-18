# Étape 0 — Décisions du projet : concept TAMBO

<!-- Rédigée par la session principale. -->

- **Date** : 2026-12-18 05:04
- **Branche** : feature/00-concept-tambo

## Agents intervenus

| Agent | Niveau | Rôle / résultat |
|-------|--------|-----------------|
| session principale | opus | lecture des consignes (CLAUDE.md, README, PLAN, cahier des charges, MEMORY, models.md), mise à jour de `PLAN.md` et `.claude/MEMORY.md`, relecture et retouche du README, rédaction de la fiche |
| redacteur-docs | haiku | `README.md` complété (présentation TAMBO, 8 instruments, identité graphique, public cible, langues) ; plus aucun `[VOTRE CHOIX]` |
| verificateur | haiku | verdict « non exécutable » : `compose.yaml` et `bin/console` absents, aucune commande lancée ; aucun fichier PHP modifié |

**Échecs et reprises** : aucun. Deux retouches de forme du README par la session principale après relecture (« dans la famille **percussions du monde** » → « dans les **percussions du monde** » ; point final ajouté à la ligne « Langue du projet »).

## Fichier(s) modifié(s)

- `README.md` — modifié
- `PLAN.md` — modifié
- `.claude/MEMORY.md` — modifié
- `documentation-dev/2026-12-18_05-04_Etape-0-decisions-concept-TAMBO.md` — créé

## Résumé des changements

- `README.md` : présentation de la boutique **TAMBO** (slogan « Le rythme entre vos mains. », percussions du monde, liste des 8 instruments), nouvelle section « Identité graphique » (5 couleurs, direction artistique), lignes Objectif, Public cible et Langue du projet complétées (coquille « mis en dans » corrigée).
- `PLAN.md` : 4 cases de l'étape 0 cochées (famille d'instruments, public cible, langues, report dans `MEMORY.md`).
- `.claude/MEMORY.md` : point de reprise mis à jour, décision « Concept de la boutique » ajoutée, trois points ouverts résolus et retirés, nouveau point ouvert : catégorie / type d'instrument à trancher à l'étape 4.
- Cahier des charges non modifié ; aucune installation Docker ni Symfony.

## Raison

Étape 0 de `PLAN.md` : décisions validées par l'utilisateur (nom, slogan, activité, public cible, instruments, langues, identité graphique), à reporter dans le README et la mémoire avant l'étape 4 (cahier des charges §1).

## Vérification

Non exécutable (attendu : stack Docker et squelette Symfony pas encore créés ; modifications Markdown uniquement). À revérifier dès que la stack existe.

## Mémoire

`.claude/MEMORY.md` mis à jour : « Point de reprise », « Décisions », « Points ouverts ».

## Message de commit proposé

```
docs: consigner les décisions de l'étape 0 (concept TAMBO, percussions du monde)
```
