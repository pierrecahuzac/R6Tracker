# R6Tracker — Full Stack

Résumé
- R6Tracker est une application full-stack pour suivre des parties et statistiques de Rainbow Six Siege.
- Repo structuré en deux apps : backend (`api/`) et frontend (`app/`).

Structure
- `api/` — backend Node/Express + Prisma + PostgreSQL
- `app/` — frontend React + Vite + TypeScript

Exécution locale rapide
1. Lancer la base de données & backend (depuis `api/`) :
```bash
cd api
cp .env.example .env
# remplir .env (DATABASE_URL, JWT_SECRET ...)
npm install
npm run api:dev:up
```
2. Lancer le frontend (depuis `app/`) :
```bash
cd ../app
npm install
npm run dev
```

Notes de déploiement
- Frontend: prévu pour Vercel (voir `app/vercel.json`).
- Backend: Dockerfile.prod et `docker-compose.yml` fournis; veillez à exécuter les migrations Prisma avant mise en production.

Workflow git
- `dev` = branche de développement (tout le travail se fait ici).
- `master` = production : merge via PR depuis `dev` (l'API Docker et Vercel se déploient sur `master`).

Déploiement
- Frontend : Vercel, build automatique sur push `master`, répertoire racine du projet = `app/` (https://r6tracker.vercel.app).
- Backend : Docker (`Dockerfile.prod` + compose profile `production`) derrière Caddy sur https://api-r6tracker.partagetacollection.eu — voir `api/commands.md`.
- Après une modif de schéma Prisma : `npx prisma migrate deploy` puis `npx prisma db seed` dans le conteneur API.

Fichiers de docs
- Backend README: `api/README.md`
- Backend détaillé: `api/project.md`
- Analyse du projet (mai 2026): `recap.md`

Historique
- Ce monorepo regroupe les anciens dépôts `R6Tracker_api` et `R6Tracker_web` (fusés le 14 déc. 2026, histoires conservées).
- L'essai initial React Native/Expo d'octobre 2025 est conservé dans la branche `legacy/react-native-2025`.

Prochaines recommandations
- Ajouter CI (lint/test/build), OpenAPI pour l'API, tests d'intégration et sécurité (helmet, rate-limiter).
