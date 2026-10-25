# Architecture des Dossiers & Découpage

Le projet respecte une séparation stricte entre les composants réutilisables, les pages complètes et les mocks de données.

---

## Arborescence Source (`client/src/`)

```text
src/
├── assets/                  # Images statiques et logos
├── components/              # Composants découpés par domaine
│   ├── auth/                # AuthLayout, LoginForm, PhoneInput, etc.
│   ├── landing/             # HeroSection, FeaturesSection, FaqSection, etc.
│   ├── sales/               # Caisse express, CartSheet, sélecteur paiement
│   ├── products/            # Cartes produits, gestionnaire prix de gros/détail
│   └── common/              # Boutons, Modales, Badges génériques
├── pages/                   # Vues routées complètes
│   ├── landing/             # LandingPage.jsx (point d'entrée de /)
│   ├── auth/                # LoginPage, SignupPage, ForgotPasswordPage
│   ├── onboarding/          # Configuration guidée de la boutique (/demarrage)
│   └── app/                 # Dashboard, Produits, Stock, Caisse, Clients
├── mocks/                   # Contrats d'intégration JSON prêts pour les tests
│   └── modules/             # products.json, sales.json, customers.json...
├── App.jsx                  # Routeur principal de l'application
├── main.jsx                 # Point de montage React 19
└── index.css                # Directives Tailwind CSS