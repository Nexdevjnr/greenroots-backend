# GreenRoots API

> API REST Node.js/Express - Plateforme de vente d'arbres avec suivi de plantation  
> Projet de fin de formation DWWM 2025

**📚 Documentation API :** [Voir API_DOCS.md](./API_DOCS.md)

---

## Stack

- Node.js & Express
- PostgreSQL & Sequelize
- JWT & Argon2
- Stripe (paiements + webhooks)
- Multer & Sharp (images en base64)

## Fonctionnalités

**Utilisateurs**

- Inscription avec vérification email
- Auth JWT sécurisée
- Reset password
- Gestion de profil

**E-commerce**

- Catalogue d'articles (arbres)
- Panier & commandes
- Paiement Stripe avec webhooks

**Suivi plantation**

- Tracking personnalisé de chaque arbre
- Photos de croissance uploadées par admins
- Nicknames personnalisés par utilisateur

**Admin**

- CRUD articles
- Gestion commandes
- Upload images
- Mise à jour du tracking

## Architecture

```
src/
├── controllers/      # Logique métier
├── models/          # Modèles Sequelize
├── routers/         # Routes Express
├── middlewares/     # Auth, validation, etc.
├── services/        # Logique réutilisable
├── utils/           # Helpers
└── migrations/      # Scripts DB
views/               # Templates emails (Handlebars)
```

Architecture MVC avec séparation des responsabilités.

## 🔒 Sécurité

**Protection des headers**

- Helmet.js pour sécuriser les en-têtes HTTP

**Protection contre les abus**

- Rate limiting (100 req/15min par IP)
- API key middleware pour contrôler l'accès

**Protection XSS**

- Sanitisation automatique des inputs (express-xss-sanitizer)

**Session sécurisée**

- Cookies httpOnly, sameSite strict, secure en production
- Store Memcached pour performance
- Secret de session en variable d'environnement

**CORS strict**

- Validation dynamique des origines autorisées
- Credentials activés pour sessions cross-origin sécurisées

**Validation des données**

- Joi pour tous les endpoints
- Limitation de taille des requêtes (5MB)

## Points techniques

- **Images en base64** : Stockage optimisé (Sharp) directement en BDD
- **Relations Many-to-Many** : Tracking individuel des arbres
- **Emails transactionnels** : Templates Handlebars avec Nodemailer
- **Webhooks Stripe** : Confirmation de paiement sécurisée

## Installation

```bash
npm install
cp .env.example .env
# Éditer .env
npm run db:create
npm run db:seed
npm start
```

## Variables d'environnement

Voir `.env.example` pour la liste complète.

---

**Léo Khatchatourian** - Développeur Full-Stack  
📧 contact.leokha@gmail.com | 🔗 [LinkedIn](https://linkedin.com/in/léo-khatchatourian)
