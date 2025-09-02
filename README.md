# FreeLedger-client

---

## Aperçu du projet

Application web standalone Angular conçue pour simplifier la gestion administrative des indépendants et des petites entreprises. Elle centralise la création de devis, la facturation, le suivi des paiements et propose un export comptable complet en un seul clic.

---

## Problématique & Solution

La gestion administrative est chronophage, sujette aux erreurs et stressante en fin d’année.  
FreeLedger-client offre une solution tout-en-un pour couvrir l’ensemble du cycle de facturation, de la création d’un client à l’encaissement du paiement, avec un export prêt à l’emploi pour le comptable (PDF et CSV).

---

## Public cible

- Indépendants / Freelances
- Très Petites Entreprises (TPE)
- Auto-entrepreneurs

---

## MVP – Fonctionnalités essentielles

1. **Gestion du compte et du profil**
  - Inscription, connexion et déconnexion
  - Complétion et modification du profil utilisateur
  - Enregistrement des informations de l’entreprise (nom, adresse, TVA)
  - Gestion du carnet de clients

2. **Cycle de vente**
  - Création de devis manuels ou à partir du catalogue
  - Conversion d’un devis en facture en un clic
  - Création directe de facture
  - Envoi de devis/facture au format PDF par email
  - Consultation de l’historique des devis et factures
  - Enregistrement manuel des paiements et mise à jour du statut

3. **Export comptable**
  - Génération d’une archive ZIP pour une période donnée
  - Contenu de l’archive :
    - PDF de chaque facture
    - Résumé CSV des factures
    - Résumé CSV des paiements

---

## Choix techniques

- **Langage** : TypeScript
- **Framework** : Angular (Standalone Components)
- **Styles** : SCSS modulaire
- **Communications API** : RESTful (authentification JWT)
- **Bundler** : Angular CLI (Webpack)

---

## Architecture du projet

```plaintext
FreeLedger-client/
│
└── src/
    ├── app/
    │   ├── core/
    │   │   ├── guards/
    │   │   ├── interceptors/
    │   │   ├── services/
    │   │   └── themes/
    │   │
    │   ├── features/
    │   │   ├── auth/
    │   │   │   ├── pages/
    │   │   │   ├── services/
    │   │   │   └── auth.routes.ts
    │   │   │
    │   │   ├── companies/
    │   │   │   ├── components/
    │   │   │   ├── pages/
    │   │   │   └── companies.routes.ts
    │   │   │
    │   │   ├── clients/
    │   │   │   ├── components/
    │   │   │   ├── pages/
    │   │   │   └── crm.routes.ts
    │   │   │
    │   │   ├── catalog/
    │   │   │   ├── components/
    │   │   │   ├── pages/
    │   │   │   └── catalog.routes.ts
    │   │   │
    │   │   └── documents/
    │   │       ├── components/
    │   │       ├── pages/
    │   │       └── documents.routes.ts
    │   │
    │   ├── shared/
    │   │   ├── components/
    │   │   ├── pipes/
    │   │   └── directives/
    │   │
    │   ├── app.config.ts
    │   ├── app.component.ts
    │   └── app.routes.ts
    │
    └── environments/
        ├── environment.ts
        └── environment.prod.ts
```

---

## Installation & Démarrage

### Prérequis

- Node.js ≥ 16
- npm ou yarn
- Angular CLI (`npm install -g @angular/cli`)

### Installation des dépendances

```bash
git clone https://github.com/votre-utilisateur/FreeLedger-client.git
cd FreeLedger-client
npm install      # ou yarn install
```

### Lancer l'app

```bash
ng serve
```

Accéder à l’application sur : http://localhost:4200

---

> Prêt à révolutionner votre gestion administrative ?  
> Contribuez, signalez des issues ou proposez des améliorations !
