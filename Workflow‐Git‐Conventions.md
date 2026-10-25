# Workflow Git & Conventions d'Équipe

Pour maintenir un code propre et éviter tout conflit ou régression sur le projet, chaque contributeur doit suivre cette méthodologie.

---

## 1. Règle Absolue sur les Branches

- **Interdiction formelle de pousser directement sur `main` ou `developp`.**
- Toute modification doit être réalisée dans une branche dédiée créée depuis `developp` :
  ```bash
  git checkout developp
  git pull origin developp
  git checkout -b feature/nom-de-la-tache



---

## 📝 2. Conventions de Commit

Tous les messages de commit sont rédigés en français, préfixés par convention :

* **`feat:`** ... : Ajout d'une nouvelle fonctionnalité ou écran.
* **`fix:`** ... : Correction d'un bug ou d'un affichage.
* **`refactor:`** ... : Remaniement de code sans changement de comportement.
* **`style:`** ... : Ajustement cosmétique de styles ou de mise en page.
* **`docs:`** ... : Modification de la documentation ou du Wiki.
* **`chore:`** ... : Mise à jour de dépendances ou configuration d'outils.

---

## ✅ 3. Checklist avant d'ouvrir une Pull Request (Definition of Done)

Avant de soumettre votre PR vers `developp` :

* [ ] Le code compile avec succès en production : `npm run build` passe sans aucune erreur.
* [ ] L'écran est testé et lisible sur viewport mobile (360px - 390px).
* [ ] Aucun émoji brut n'est présent (remplacés par `lucide-react`).
* [ ] Aucune couleur en dur (uniquement les tokens `vendix-*`).
* [ ] Les hauteurs tactiles font au moins 48px (`h-12`).

```

```