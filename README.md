# boutique-react

Mini-boutique en React et TypeScript : catalogue, recherche, filtre et panier.

npm install
npm run dev

## Comparaison des deux ateliers

1. Appels d'affichage
Atelier 1 (partie 1) : j'écrivais afficherPanier() 3 fois et afficherCatalogue() 1 fois, en plus de deux écouteurs qui l'appelaient. Atelier 2 : 0 fois, React réaffiche quand l'état change.

2. Fichiers identiques
types.ts, catalogue.ts, outils.ts et panier.ts : ils contiennent des données et des calculs, sans manipulation de la page.

3. Un avantage et une difficulté
Avantage : je n'ai plus à mettre l'écran à jour moi-même.
Difficulté : comprendre comment les fonctions passent de App aux composants avec les props.
