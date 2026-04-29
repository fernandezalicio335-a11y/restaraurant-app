# TSARALAZA

Application web interne de gestion de restaurant pour les roles `admin`, `staff` et `cuisine`.

## Structure

```text
restaurant-app/
├── frontend/
├── backend/
├── database/
└── docs/
```

## Comptes de test

- Admin : `admin@tsaralaza.mg` / `Tsaralaza123!`
- Staff : `miora@tsaralaza.mg` / `Tsaralaza123!`
- Staff : `hasina@tsaralaza.mg` / `Tsaralaza123!`
- Cuisine : `cuisine@tsaralaza.mg` / `Tsaralaza123!`
- Invitation demo : `/invitation/invitation-staff-rija-2026`

## Base de donnees

1. Creer la base via [database/init.sql](C:\Users\ferna\Desktop\restaurant\restaurant-app\database\init.sql)
2. Configurer les variables dans `backend/.env`

## Variables d'environnement backend

Copier [backend/.env.example](C:\Users\ferna\Desktop\restaurant\restaurant-app\backend\.env.example) vers `.env`.

Variables :
- `PORT`
- `FRONTEND_URL`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `JWT_SECRET`
- `JWT_EXPIRES_IN`
- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_USER`
- `SMTP_PASS`
- `SMTP_FROM`

## Demarrage

Backend :

```bash
cd backend
npm install
npm run dev
```

Frontend :

```bash
cd frontend
npm install
npm run dev
```

Copier `frontend/.env.example` vers `.env` si vous souhaitez changer l'URL API.

## Notes

- L'analyse visuelle de la maquette est consignée dans [docs/figma-analysis.md](C:\Users\ferna\Desktop\restaurant\restaurant-app\docs\figma-analysis.md).
- Les seeds SQL gardent des mots de passe de demonstration en clair pour simplifier l'initialisation rapide locale ; le backend re-hashe automatiquement les mots de passe crees ou actives depuis l'application.
