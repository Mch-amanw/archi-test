# Architecture — test archi

## Type de dépôt
- Monorepo applicatif simple.
- Architecture monolithique.

## Structure cible
```text
sinistres-demo/
├── app/
│   ├── db/
│   ├── public/
│   ├── Dockerfile
│   └── docker-compose.yml
├── Makefile
└── README.md
```

## Rôle des composants
| Chemin | Responsabilité |
|---|---|
| `sinistres-demo/` | Racine du projet |
| `app/` | Application Node.js principale |
| `app/db/` | Scripts d'initialisation et données de démonstration |
| `app/public/` | Frontend statique HTML/CSS/JS |
| `app/Dockerfile` | Construction du conteneur applicatif |
| `app/docker-compose.yml` | Orchestration locale application + PostgreSQL |
| `Makefile` | Raccourcis de commandes de développement |
| `README.md` | Documentation du projet |

## Conventions
- Architecture monolithique sans séparation microservices.
- Frontend statique servi directement par Express.
- Absence de build frontend.
- Absence d'ORM.
- Validation métier effectuée au niveau applicatif.
- Initialisation base de données idempotente.
- Commandes racine déléguées vers `app/`.

## Références
- Documentation fonctionnelle et technique issue du document « Spécification — Sinistres Demo ».