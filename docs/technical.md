# Spécification technique — test archi

## Stack technique
| Couche | Technologie |
|---|---|
| Backend | Node.js 20 |
| Framework backend | Express 4.x |
| Base de données | PostgreSQL 16 |
| Frontend | HTML/CSS/JS vanilla |
| Bibliothèque graphiques | Chart.js 4.4 (CDN) |
| Conteneurisation | Docker |
| Orchestration locale | Docker Compose |

## Modèle de données
### Entité `demande`
| Champ | Type | Nullable | Défaut | Description métier |
|---|---|---|---|---|
| `id` | SERIAL | NON | auto | Identifiant unique |
| `created_at` | TIMESTAMPTZ | NON | `now()` | Date de création |
| `statut` | VARCHAR(50) | NON | `'nouvelle'` | Issue / état de traitement |
| `concerne_arret_travail` | BOOLEAN | OUI | — | La demande concerne un arrêt de travail |
| `urgence` | VARCHAR(20) | OUI | — | `basse`, `normale`, `haute` |
| `sentiment` | VARCHAR(20) | OUI | — | `neutre`, `inquiet`, `urgent`, `confus` |
| `synthese_mail` | TEXT | OUI | — | Synthèse du mail reçu |
| `nom` | VARCHAR(150) | OUI | — | Nom de l'assuré |
| `prenom` | VARCHAR(150) | OUI | — | Prénom de l'assuré |
| `numero_adherent` | VARCHAR(50) | OUI | — | Numéro adhérent |
| `nir` | VARCHAR(20) | OUI | — | Numéro de sécurité sociale |
| `date_naissance` | DATE | OUI | — | Date de naissance |
| `date_arret_travail` | DATE | OUI | — | Date d'arrêt de travail |
| `email` | VARCHAR(255) | OUI | — | Adresse email |
| `telephone` | VARCHAR(30) | OUI | — | Numéro de téléphone |
| `pj_presente` | BOOLEAN | OUI | — | Une PJ est-elle jointe au mail |
| `pj_est_arret_travail` | BOOLEAN | OUI | — | La PJ est-elle un certificat d'arrêt |
| `pj_type_document` | VARCHAR(255) | OUI | — | Exemple : « Certificat médical », « Facture » |
| `pj_reference_cerfa` | VARCHAR(30) | OUI | — | Exemple : `CERFA-10170` |
| `pj_medecin` | VARCHAR(150) | OUI | — | Médecin associé à la PJ |
| `pj_employeur` | VARCHAR(150) | OUI | — | Employeur associé à la PJ |

## API / contrats REST
### Base API
- Base URL : `/api`
- Format : JSON
- Authentification : aucune

### GET `/api/meta`
#### Réponse 200
```json
{
  "statuts": [{ "value": "nouvelle", "label": "Nouvelle" }, "..."],
  "urgences": ["basse", "normale", "haute"],
  "sentiments": ["neutre", "inquiet", "urgent", "confus"]
}
```

### GET `/health`
#### Réponse 200
```json
{ "status": "ok" }
```

#### Réponse 503
```json
{ "status": "error", "message": "..." }
```

### GET `/api/stats`
#### Réponse 200
```json
{
  "total": 5,
  "par_statut": [
    { "statut": "demande_complete_traitee", "label": "...", "count": 1 }
  ],
  "par_urgence": [{ "urgence": "haute", "count": 2 }],
  "par_sentiment": [{ "sentiment": "neutre", "count": 2 }]
}
```

#### Règles
- `par_statut` compte uniquement les demandes hors `nouvelle`.
- `par_statut` retourne les statuts absents avec `count: 0`.
- `par_urgence` et `par_sentiment` incluent toutes les demandes.
- Les valeurs nulles sont regroupées sous « non renseignée » ou « non renseigné ».

### GET `/api/demandes`
#### Paramètres de filtre
| Paramètre | Type | Description |
|---|---|---|
| `statut` | string | Filtre exact sur le statut |
| `q` | string | Recherche ILIKE sur nom, prénom, n° adhérent, email, synthèse mail |
| `urgence` | string | Filtre exact |
| `sentiment` | string | Filtre exact (API uniquement, non exposé dans l'UI liste) |
| `traite` | `true`/`false` | Traitées vs en attente |
| `pj_presente` | `true`/`false` | Présence de pièce jointe |
| `concerne_arret_travail` | `true`/`false` | Filtre arrêt travail (API uniquement, non exposé dans l'UI) |

#### Tri
- `created_at DESC, id DESC`

### GET `/api/demandes/:id`
#### Réponse 200
- Objet `demande`

#### Réponse 404
```json
{ "error": "Demande introuvable." }
```

### POST `/api/demandes`
#### Headers
```http
Content-Type: application/json
```

#### Corps accepté
```text
statut, concerne_arret_travail, urgence, sentiment, synthese_mail,
nom, prenom, numero_adherent, nir, date_naissance, date_arret_travail,
email, telephone, pj_presente, pj_est_arret_travail, pj_type_document,
pj_reference_cerfa, pj_medecin, pj_employeur
```

#### Réponses
| Code HTTP | Description |
|---|---|
| `201` | Demande créée |
| `400` | Statut invalide ou erreur de validation |

### PUT `/api/demandes/:id`
#### Headers
```http
Content-Type: application/json
```

#### Règles
- Mise à jour partielle.
- Seuls les champs envoyés sont modifiés.

#### Réponses
| Code HTTP | Description |
|---|---|
| `200` | Demande mise à jour |
| `400` | Erreur de validation |
| `404` | Demande introuvable |

### DELETE `/api/demandes/:id`
#### Réponses
| Code HTTP | Description |
|---|---|
| `204` | Demande supprimée |
| `404` | Demande introuvable |

## Filtres et requêtes
| Paramètre technique | Type | Portée |
|---|---|---|
| `statut` | string | API et UI |
| `q` | string | API et UI |
| `urgence` | string | API et UI |
| `sentiment` | string | API uniquement |
| `traite` | boolean | API et UI |
| `pj_presente` | boolean | API et UI |
| `concerne_arret_travail` | boolean | API uniquement |

## Authentification et sécurité
- Aucune authentification.
- Aucune autorisation.
- Usage démonstratif uniquement.
- Validation des énumérations réalisée côté application.
- Pas de contraintes DB sur les valeurs d'énumération.

## Intégrations externes
| Intégration | Usage |
|---|---|
| Chart.js CDN | Affichage des graphiques dashboard |

## Configuration et déploiement
### Variables d'environnement
| Variable | Valeur par défaut | Description |
|---|---|---|
| `PORT` | `3080` | Port HTTP de l'application |
| `DATABASE_URL` | — | Connection string PostgreSQL prioritaire |
| `POSTGRES_HOST` | `localhost` | Hôte PostgreSQL |
| `POSTGRES_PORT` | `5432` | Port PostgreSQL |
| `POSTGRES_USER` | `postgres` | Utilisateur PostgreSQL |
| `POSTGRES_PASSWORD` | `postgres` | Mot de passe PostgreSQL |
| `POSTGRES_DB` | `sinistres` | Base PostgreSQL |
| `POSTGRES_SSL` | `false` | Active SSL pour base distante |
| `RUN_SEED` | `true` | Insère le seed si table vide |

### Ports
| Service | Port |
|---|---|
| Application HTTP | `3080` |
| PostgreSQL exposé Docker | `5436` |

### Initialisation base de données
1. Création de table via initialisation idempotente.
2. Insertion du seed si `RUN_SEED !== 'false'` et table vide.

### Commandes disponibles
| Commande | Description |
|---|---|
| `make up` | Démarrer application et PostgreSQL |
| `make down` | Arrêter les conteneurs |
| `make reset` | Supprimer les volumes et redémarrer |
| `make db` | Ouvrir un shell `psql` |
| `make logs` | Afficher les logs des conteneurs |
| `make shell` | Ouvrir un shell dans le conteneur application |
| `make local` | Délégation depuis la racine vers `app/` |

### URLs locales
| Service | URL |
|---|---|
| Application | `http://localhost:3080` |
| Dashboard | `http://localhost:3080/dashboard` |

## CI/CD et environnements
### Environnements
| Environnement | Description |
|---|---|
| Local | Exécution Docker Compose locale uniquement |

- Aucun environnement staging.
- Aucun environnement production.
- Aucun pipeline CI/CD spécifié.

## Performance, volumétrie et contraintes non fonctionnelles
| Aspect | Comportement |
|---|---|
| Simplicité | Architecture monolithique |
| Frontend | Aucun build frontend |
| ORM | Aucun ORM |
| Pagination | Non implémentée sur `GET /api/demandes` |
| Seed | Conditionnel et idempotent |
| Validation | Applicative uniquement |

## Observabilité
| Élément | Description |
|---|---|
| Logs | Logs stdout du conteneur application |
| Health check | Endpoint `GET /health` |

## Sauvegarde, PRA et continuité
- Aucun mécanisme de sauvegarde spécifié.
- Aucun PRA spécifié.
- Aucun dispositif de haute disponibilité spécifié.