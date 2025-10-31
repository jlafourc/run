# Calculatrice d'allure (front-only)

Application statique (HTML + Tailwind via CDN) pour calculer votre allure, distance ou durée de course à pied en ne renseignant que deux valeurs.

## Utilisation

1. Ouvrez `index.html` dans votre navigateur (double-clic depuis votre explorateur de fichiers).
2. Choisissez ce que vous souhaitez calculer (allure, distance ou durée).
3. Renseignez les deux valeurs connues.
4. Cliquez sur **Calculer** pour obtenir le résultat (avec vitesse moyenne ou conversion en mètres/minutes selon le mode).

Vous pouvez enregistrer la page sur votre téléphone pour l'utiliser hors ligne.
Les styles proviennent de Tailwind CSS chargé dynamiquement ; aucune étape de build n'est nécessaire.

## Déploiement GitHub Pages

1. Assurez-vous que la branche par défaut du dépôt est `main` (sinon, adaptez le workflow `.github/workflows/deploy.yml`).
2. Dans **Settings → Pages**, sélectionnez **Source = GitHub Actions**.
3. Poussez les fichiers (dont le workflow) sur GitHub : à chaque `push` sur `main`, la page sera construite et déployée automatiquement.
4. L'URL publique est indiquée dans l’onglet **Actions**, job “Déployer sur GitHub Pages”.
