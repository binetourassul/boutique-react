# Mini-boutique React

Application web d'une mini-boutique développée avec React et TypeScript permettant de parcourir un catalogue de produits, de filtrer par recherche ou catégorie et de gérer un panier d'achat.

## Installation et lancement

```bash
npm install
npm run dev
```

## Comparaison entre l'atelier 1 (DOM) et l'atelier 2 (React)

### 1. Combien de fois écriviez-vous `afficherPanier()` ou `afficherCatalogue()` dans l'atelier 1 ? Et dans l'atelier 2 ?
- **Dans l'atelier 1 (DOM) :** Il fallait les appeler manuellement **à chaque action** (au chargement initial, après un ajout, après un retrait, après un changement de quantité, après un vidage du panier, et à chaque saisie dans la recherche ou changement de catégorie/tri — soit près d'une dizaine d'appels manuels).
- **Dans l'atelier 2 (React) :** **0 fois**. Ces fonctions n'existent plus : dès que l'on met à jour un état avec `setPanier`, `setRecherche` ou `setCategorie`, React déclenche automatiquement le réaffichage des composants concernés.

### 2. Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?
- Les fichiers **`types.ts`**, **`catalogue.ts`**, **`outils.ts`** et **`panier.ts`** sont identiques (ou réutilisés directement sans modification).
- **Pourquoi :** Parce qu'ils ne contiennent aucune manipulation du DOM (`document.querySelector`, `createElement`, etc.). Ils gèrent uniquement les structures de données, le catalogue et la logique métier pure en TypeScript, ce qui les rend totalement indépendants de la bibliothèque d'affichage.

### 3. Citez un avantage de React que vous avez ressenti, et une difficulté.
- **Avantage :** L'écriture déclarative en TSX et la mise à jour automatique de l'interface dès qu'un état (`useState`) change, ce qui évite les oublis de rafraîchissement et rend le code découpé en composants beaucoup plus lisible et facile à maintenir.
- **Difficulté :** Comprendre comment faire circuler les données et les actions entre composants parents et enfants via les `props` (remonter l'état dans le parent commun `App` et passer les fonctions `onAjouter`, `onRetirer`, `onRechercheChange`).