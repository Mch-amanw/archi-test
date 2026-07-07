# test archi

## Contexte et objectifs

Le projet « test archi » correspond à une application de démonstration de gestion de demandes sinistres santé, centrée sur les arrêts de travail et les informations associées aux pièces jointes. L’objectif principal est de fournir une plateforme locale simple permettant :

- la consultation et la gestion CRUD des demandes ;
- la recherche et le filtrage dynamique des dossiers ;
- l’affichage d’indicateurs statistiques via un dashboard ;
- l’exposition d’une API REST JSON ;
- l’exécution complète en environnement local via Docker et Docker Compose.

Le périmètre reste volontairement limité afin de conserver une architecture lisible et démonstrative :

- aucune authentification ni gestion des rôles avancée ;
- aucun upload réel de fichiers ;
- aucune intégration avec des systèmes tiers ;
- aucun déploiement cloud.

L’application repose sur une stack légère :

- Backend Node.js 20 avec Express 4.x ;
- PostgreSQL 16 ;
- Frontend HTML/CSS/JavaScript vanilla ;
- Chart.js via CDN pour les graphiques ;
- Docker et Docker Compose pour l’exécution locale.

## Architecture globale du système

L’architecture du système est organisée autour de trois couches principales :

- Frontend web en JavaScript vanilla ;
- API REST Express ;
- Base PostgreSQL.

Le frontend communique exclusivement avec l’API REST JSON. L’API centralise :

- la validation métier ;
- les opérations CRUD ;
- les recherches et filtres ;
- les agrégations statistiques ;
- les endpoints de santé applicative.

La persistance est assurée par PostgreSQL sans ORM, avec des requêtes SQL explicites pour :

- les opérations CRUD ;
- les filtres dynamiques ;
- les statistiques du dashboard.

L’exécution locale et l’initialisation technique sont assurées via Docker Compose, incluant :

- le démarrage des services ;
- l’initialisation automatique de la base ;
- le chargement conditionnel des données de démonstration ;
- le health check PostgreSQL.

Les spécifications détaillées de chaque module seront produites ultérieurement lors des validations de conception module par module.

## Inventaire des modules validés

| Module | Description | Statut conception |
|---|---|---|
| M-01 — Configuration et exécution locale | Configuration technique, variables d’environnement, Docker et Docker Compose, démarrage local reproductible. | En attente de détail |
| M-02 — Persistance PostgreSQL | Gestion PostgreSQL, schéma SQL, CRUD, filtres et statistiques sans ORM. | En attente de détail |
| M-03 — Initialisation et données de démonstration | Initialisation automatique de la base et injection conditionnelle des données de démonstration. | En attente de détail |
| M-04 — Validation métier et normalisation des données | Validation des règles métier, normalisation des entrées et gestion des formats de données. | En attente de détail |
| M-05 — Gestion des demandes sinistres | Gestion CRUD complète des demandes sinistres via API et interface web. | En attente de détail |
| M-06 — Recherche et filtrage des demandes | Recherche multi-champs et filtres dynamiques des demandes. | En attente de détail |
| M-07 — Dashboard statistique | KPI et visualisations statistiques via Chart.js. | En attente de détail |
| M-08 — Santé applicative et observabilité | Endpoint de health check et centralisation des logs applicatifs. | En attente de détail |
| M-09 — API REST JSON | Exposition des endpoints REST, contrats JSON et gestion des réponses HTTP. | En attente de détail |
| M-10 — Interface web frontend | Interface utilisateur HTML/CSS/JS vanilla pour CRUD et dashboard. | En attente de détail |

## État d'avancement de la conception

- Modules détaillés : 0 / 10
- Modules validés (squelette uniquement) : 10 / 10

Prochaines actions prévues :

1. Produire les spécifications détaillées du module M-01.
2. Définir les contrats techniques et conventions transverses.
3. Détailler progressivement chaque module validé.
4. Structurer ensuite les futures hiérarchies feature/ticket à partir des modules détaillés.
5. Consolider les dépendances techniques et les flux inter-modules.

## Ordre de développement préliminaire

| # | Réf | Module | Chemin | Pourquoi cet ordre |
|---|---|---|---|---|
| 1 | M-01 | Configuration et exécution locale | `/modules/configuration-et-execution-locale/` | Fournit l’environnement de développement et d’exécution nécessaire au reste du projet. |
| 2 | M-02 | Persistance PostgreSQL | `/modules/persistance-postgresql/` | Met en place le schéma de données et les accès SQL utilisés par les autres modules. |
| 3 | M-03 | Initialisation et données de démonstration | `/modules/initialisation-et-donnees-de-demonstration/` | Permet de disposer automatiquement d’une base exploitable pour les développements suivants. |
| 4 | M-04 | Validation métier et normalisation des données | `/modules/validation-metier-et-normalisation-des-donnees/` | Centralise les règles métier avant l’exposition des fonctionnalités applicatives. |
| 5 | M-09 | API REST JSON | `/modules/api-rest-json/` | Structure les endpoints et les contrats d’échange nécessaires au frontend et aux tests. |
| 6 | M-05 | Gestion des demandes sinistres | `/modules/gestion-des-demandes-sinistres/` | Implémente le cœur métier CRUD sur les demandes. |
| 7 | M-06 | Recherche et filtrage des demandes | `/modules/recherche-et-filtrage-des-demandes/` | Ajoute les capacités de recherche et de filtrage avancé sur les données existantes. |
| 8 | M-07 | Dashboard statistique | `/modules/dashboard-statistique/` | Exploite les données consolidées pour produire les indicateurs et graphiques. |
| 9 | M-08 | Santé applicative et observabilité | `/modules/sante-applicative-et-observabilite/` | Complète l’exploitation locale avec les mécanismes de supervision minimale. |
| 10 | M-10 | Interface web frontend | `/modules/interface-web-frontend/` | Intègre les fonctionnalités API et statistiques dans l’interface utilisateur finale. |

## Comment lire cette documentation

Ce document sert de point d’entrée global de conception du projet.

Principes de lecture :

- chaque module possède une référence stable de type `M-XX` ;
- l’ordre réel de développement est indiqué dans la colonne `#` du tableau d’ordre de développement ;
- les chemins indiquent l’emplacement cible de la documentation module ;
- les spécifications détaillées des modules seront ajoutées progressivement après validation de conception ;
- la hiérarchie feature/ticket n’est pas encore définie à ce stade.

## Suivi documentaire

Ce document est un document vivant amené à être enrichi progressivement à chaque validation de module et à chaque évolution de la conception globale du projet.