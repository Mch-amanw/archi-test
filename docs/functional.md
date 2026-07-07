# Spécification fonctionnelle — test archi

## Contexte et objectifs
**Sinistres Demo** est une application de démonstration ultra simple destinée à illustrer la gestion de demandes sinistres, notamment les arrêts de travail et les pièces jointes, dans un contexte d'assurance complémentaire santé.

### Objectifs
- Proposer une interface web CRUD pour consulter, créer, modifier et supprimer des demandes.
- Afficher un dashboard de répartition statistique issu des traitements, urgences et sentiments.
- Fonctionner localement via Docker.

## Utilisateurs et rôles
| Rôle | Description |
|---|---|
| Utilisateur back-office de démonstration | Consulte, filtre, crée, modifie et supprime des demandes sinistres via l'interface web et le dashboard statistique. |

## Périmètre
### Inclus
- Interface web CRUD.
- Consultation des demandes.
- Création des demandes.
- Modification des demandes.
- Suppression des demandes.
- Filtres dynamiques en temps réel.
- Dashboard KPI.
- Graphiques statistiques.
- API REST JSON.
- Exécution locale Docker.
- Initialisation automatique de la base.
- Seed conditionnel de données de démonstration.
- Health check PostgreSQL.

### Exclus
- Authentification.
- Autorisation.
- Upload réel de pièces jointes.
- Workflow automatisé.
- Envoi de mails.
- Transmission automatique vers la gestion.
- Reconnaissance adhérent.
- Intégration CRM.
- Intégration SI de gestion.
- Intégration systèmes tiers.
- Déploiement cloud/public.

## Fonctionnalités principales
### Gestion des demandes
- Liste des demandes avec filtres dynamiques.
- CRUD complet sur les demandes.
- Consultation détaillée d'une demande.
- Mise à jour partielle des champs.
- Suppression d'une demande.

### Recherche et filtres
- Recherche texte multi-champs.
- Filtre par statut.
- Filtre par urgence.
- Filtre par traitement.
- Filtre par présence de pièce jointe.
- Filtre API par sentiment.
- Filtre API par arrêt de travail.

### Dashboard
- KPI du nombre total de demandes.
- KPI par issue de traitement.
- Donut de répartition par statut.
- Histogramme de répartition par urgence.
- Histogramme de répartition par sentiment.

### Santé applicative
- Endpoint de health check PostgreSQL.

## Parcours utilisateurs clés
### Consultation des demandes
1. L'utilisateur ouvre la liste des demandes.
2. Les demandes sont triées par `created_at DESC, id DESC`.
3. L'utilisateur applique des filtres en temps réel.
4. Le tableau affiche les résultats filtrés.

### Création d'une demande
1. L'utilisateur ouvre le formulaire CRUD.
2. L'utilisateur renseigne les champs du modèle.
3. Si aucun statut n'est fourni, le statut par défaut est `nouvelle`.
4. La demande est créée via l'API.

### Modification d'une demande
1. L'utilisateur ouvre une demande existante.
2. L'utilisateur modifie un sous-ensemble de champs.
3. Seuls les champs envoyés sont modifiés.

### Suppression d'une demande
1. L'utilisateur déclenche la suppression.
2. La demande est supprimée définitivement.

### Consultation du dashboard
1. L'utilisateur accède au dashboard.
2. Les KPI sont affichés.
3. Les graphiques Chart.js présentent les répartitions statistiques.

## Statuts, énumérations et libellés
### Statuts de traitement
| Code | Libellé UI | Rôle / description métier |
|---|---|---|
| `nouvelle` | Nouvelle | Demande en attente — visible en liste/CRUD uniquement |
| `demande_complete_traitee` | Demande complète traitée | Dossier complet, traité |
| `sans_piece` | Traitée sans pièce | Demande sans PJ (ex. question remboursement) |
| `mail_piece_complementaire` | Mail pièce complémentaire | PJ manquante, mail envoyé au client |
| `transmis_gestion` | Transmise à la gestion | Dossier transmis au back-office |
| `adherent_introuvable_gestion` | Adhérent introuvable — gestion | N° adhérent non reconnu, escalade gestion |

### Énumérations
| Champ | Valeurs autorisées |
|---|---|
| `urgence` | `basse`, `normale`, `haute` |
| `sentiment` | `neutre`, `inquiet`, `urgent`, `confus` |

## Règles de gestion
### Gestion des statuts
- À la création, le statut par défaut est `nouvelle` si aucun statut n'est fourni.
- Seuls les statuts listés sont acceptés.
- La validation des statuts est effectuée côté API.

### Filtres de traitement
- `traite=true` exclut les demandes `nouvelle`.
- `traite=false` retourne uniquement les demandes `nouvelle`.

### Gestion des statistiques
- `par_statut` compte uniquement les demandes hors `nouvelle`.
- `par_statut` retourne également les statuts absents avec un compteur `0`.
- `par_urgence` inclut toutes les demandes.
- `par_sentiment` inclut toutes les demandes.
- Les valeurs nulles d'urgence sont regroupées sous « non renseignée ».
- Les valeurs nulles de sentiment sont regroupées sous « non renseigné ».

### Gestion des champs
- Les booléens acceptent `true`, `false`, `"true"`, `"false"`, `"1"`, `"0"`.
- Les chaînes vides sont converties en `NULL`.

### Tri
- Les demandes sont triées par `created_at DESC, id DESC`.

### Initialisation de la base
1. Exécution de l'initialisation de schéma.
2. Si `RUN_SEED !== 'false'` et que la table est vide, insertion automatique du seed.

## Données de référence
### Données de démonstration
5 enregistrements couvrant chaque statut de traitement sauf `nouvelle`.

| Assuré | Description | Statut |
|---|---|---|
| Marie Dupont | arrêt maladie complet | `demande_complete_traitee` |
| Luc Bernard | question sans PJ | `sans_piece` |
| Sophie Moreau | prolongation arrêt, PJ manquante | `mail_piece_complementaire` |
| Jean Petit | adhérent inconnu | `adherent_introuvable_gestion` |
| Claire Lemaire | transmise à la gestion | `transmis_gestion` |

## Contraintes fonctionnelles
- Fonctionnement local uniquement.
- Usage démonstratif uniquement.
- Aucune authentification.
- Pas d'upload réel de fichier.
- Architecture monolithique simplifiée.
- Frontend sans build.
- Validation des énumérations au niveau applicatif uniquement.

## Critères d'acceptation globaux
- API REST opérationnelle avec les codes HTTP attendus.
- CRUD fonctionnel.
- Filtres temps réel actifs.
- Dashboard accessible localement.
- Dashboard affichant KPI et graphiques.
- Health check reflétant l'état PostgreSQL.
- Seed automatique exécuté si table vide.
- Validation des statuts, urgences et sentiments.
- Conversion des chaînes vides en `NULL`.

## Limites connues et hors périmètre
- Pas de pagination sur `GET /api/demandes`.
- Pas de contraintes base de données sur les énumérations.
- Validation des énumérations uniquement côté application.
- Le KPI « Total demandes traitées » affiche en réalité le total de toutes les demandes (`stats.total`).
- Chart.js est chargé depuis un CDN et nécessite une connexion internet pour le dashboard.
- Pas d'authentification.
- Pas de gestion des rôles.
- Pas d'intégrations tierces.
- Pas de workflow automatisé.