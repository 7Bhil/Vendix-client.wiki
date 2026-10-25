# Design System & Directives UI/UX

Tous les composants de Vendix doivent impérativement respecter les tokens configurés dans `tailwind.config.js`. Aucune couleur hexadécimale arbitraire ne doit être codée en dur dans les balises JSX.

---

## 1. Palette Institutionnelle Vendix

Cette palette s'applique au site public, aux flux d'authentification (`/connexion`, `/inscription`) et à l'espace vendeur :

| Usage Métier | Classe Tailwind | Valeur Hex | Rôle & Signification |
| :--- | :--- | :--- | :--- |
| **Couleur Marque** | `bg-vendix-brand` / `text-vendix-brand` | `#1e40af` | Bleu banque profond (sécurité, confiance, rigueur financière). Boutons principaux. |
| **Marque Sombre** | `hover:bg-vendix-brand-dark` | `#1e3a8a` | État hover/actif des boutons principaux. |
| **Accent Marchand** | `bg-vendix-accent` / `text-vendix-accent` | `#f59e0b` | Ambre marchand (commerce, prospérité, alertes légères). |
| **Action WhatsApp** | `bg-vendix-whatsapp` | `#16a34a` | Vert officiel réservé exclusivement aux actions liées à `wa.me`. |
| **Surfaces / Fond** | `bg-vendix-surface` | `#f8fafc` | Arrière-plan reposant pour les yeux sous forte luminosité ambiante. |
| **Textes / Encre** | `text-vendix-ink` | `#0f172a` | Noir d'encre contrasté (respect strict WCAG 2.2 AA). |

---

## 2. Palette Dynamique Boutique (Vitrine Publique)

Chaque commerçant choisit 2 couleurs lors de son onboarding (`/demarrage`). Ces couleurs alimentent des variables CSS :
- `var(--shop-primary)` : Classe Tailwind `bg-shop-primary` (par défaut `#15803d`).
- `var(--shop-secondary)` : Classe Tailwind `bg-shop-secondary` (par défaut `#ca8a04`).

---

## 3. Règles Ergonomiques Incompressibles

1. **Mobile-First strict :** L'interface doit être d'abord testée et fluide sur une largeur de **360px à 390px** (smartphones Android d'entrée de gamme).
2. **Cibles tactiles de 48px minimum (`h-12`) :** Tous les champs de formulaire (`input`), boutons de validation et steppers (`+ / -`) doivent faire au moins 48px de hauteur pour éviter les erreurs de manipulation d'une seule main au comptoir.
3. **Claviers mobiles adaptés :**
   - Téléphone : `type="tel"` et `inputMode="tel"`.
   - Montants FCFA : `type="number"` ou `inputMode="numeric"`.
4. **Zéro émoji brut :** Utiliser exclusivement les icônes de la librairie `lucide-react`.