# Récapitulatif de l'Analyse du Projet R6Tracker

## Présentation du Projet
R6Tracker est une application full-stack permettant de suivre les statistiques et les parties du jeu Rainbow Six Siege. 
- **Backend** : Node.js, Express, Prisma (PostgreSQL).
- **Frontend** : React (Vite), TypeScript, TailwindCSS v4, React Query, React Router v7.

---

## Observations Techniques & Points d'Amélioration

### 1. Backend (`api/`)

#### 🛑 Problèmes Critiques
- **Multiples instances de PrismaClient** : Trouvé dans 14 fichiers différents. Cela peut saturer les connexions à la base de données. 
  - *Action* : Centraliser dans `api/prisma/prismaClient.js` et l'exporter en tant que singleton.
- **Validation des données** : Présence de `zod` dans le `package.json` mais peu utilisé. La validation est faite manuellement ou via `password-validator` uniquement pour les mots de passe.
  - *Action* : Implémenter des schémas Zod pour chaque route (body, params, query) via un middleware de validation.

#### 🛡️ Sécurité & Robustesse
- **Middleware de Sécurité** : Manque de `helmet` (protection des headers HTTP) et `express-rate-limit` (protection contre les attaques brute-force).
- **Gestion des Secrets** : Les configurations de cookies et les durées des tokens sont parfois en dur dans les services/contrôleurs.
- **Journalisation (Logging)** : Utilisation intensive de `console.log` pour le debug. 
  - *Action* : Remplacer par un logger structuré (Pino ou Winston).

#### 🏗️ Architecture
- **Gestion des Cookies** : La logique de définition des cookies est répétée dans les contrôleurs.
  - *Action* : Créer une fonction utilitaire ou un middleware pour centraliser la gestion des cookies d'authentification.
- **Traitement des Erreurs** : Bien qu'un `responseHandler` existe, la capture et le formatage des erreurs pourraient être plus uniformes via un middleware global d'erreur.

---

### 2. Frontend (`app/`)

#### 🎨 Design & Styles
- **Incohérence des styles** : Mélange de CSS natif, SCSS et Tailwind v4.
  - *Action* : Harmoniser vers Tailwind v4 pour profiter pleinement de ses performances et de sa simplicité.
- **Code mort** : Présence importante de code commenté (ex: `gameContext.tsx`).

#### ⚛️ Logique React
- **Context Global** : `gameContext.tsx` gère trop de responsabilités (joueur, partie, round, score).
  - *Action* : Diviser en contextes plus petits ou mieux exploiter React Query pour les données provenant de l'API.
- **TypeScript** : Utilisation de `@ts-ignore` et typages parfois incomplets.

---

### 3. Général

- **Monorepo** : Le projet gagnerait à utiliser les `workspaces` (pnpm ou npm) pour simplifier la gestion des dépendances et les scripts de build.
- **Tests** : Absence totale de tests automatisés (Unitaires, Intégration, E2E).
- **CI/CD** : Pas de configuration pour l'intégration continue (linting, tests, build).

---

## Prochaines Étapes Suggérées

1. **Refactoring Prioritaire** : Centraliser `PrismaClient` pour éviter les fuites de connexion.
2. **Standardisation** : Mettre en place la validation Zod sur les routes d'authentification.
3. **Nettoyage** : Supprimer le code commenté et harmoniser les imports/exports.
4. **Sécurité** : Ajouter `helmet` et un rate-limiter de base sur l'API.

---
*Document généré par Gemini CLI - 10 mai 2026*
