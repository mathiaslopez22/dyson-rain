# Dyson Rain – landing page

Page d'accueil « rupture de stock » avec un bouton pour être prévenu(e) du retour, par e-mail ou par SMS.

## Mettre le site en ligne avec GitHub Pages
1. Sur github.com, crée un nouveau dépôt public (par exemple `dyson-rain`).
2. Clique sur « uploading an existing file » et glisse le contenu de ce dossier : `index.html`, les deux images et ce `README.md`. Valide avec « Commit changes ».
3. Va dans Settings > Pages. Dans « Source », choisis « Deploy from a branch », puis la branche `main` et le dossier `/ (root)`. Enregistre.
4. Au bout d'une à deux minutes, le site est en ligne à l'adresse `https://TON-PSEUDO.github.io/dyson-rain/`.

## Recevoir les inscriptions
GitHub Pages n'héberge que des pages statiques : le site ne peut pas enregistrer les contacts tout seul.
1. Crée un compte gratuit sur https://formspree.io, puis un nouveau formulaire.
2. Copie son adresse, qui ressemble à `https://formspree.io/f/abcdwxyz`.
3. Dans `index.html`, colle-la entre les guillemets de la ligne `const FORM_ENDPOINT = "";`.
Chaque inscription t'arrive alors par e-mail et s'affiche dans ton tableau Formspree, avec le canal (E-mail ou SMS) et le contact.
Tant que cette ligne est vide, le site fonctionne en mode démo : il affiche la confirmation sans rien envoyer.
