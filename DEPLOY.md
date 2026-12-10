# Publication GitHub Pages

Le dépôt contient déjà le workflow GitHub Actions `.github/workflows/deploy-pages.yml`.

Après avoir envoyé les fichiers sur la branche `main` :

1. Ouvrir **Settings** dans le dépôt GitHub.
2. Ouvrir **Pages** dans la barre latérale.
3. Dans **Build and deployment**, choisir **GitHub Actions** comme source.
4. Vérifier l'onglet **Actions** : le workflow doit terminer avec succès.
5. L'adresse publique apparaît dans **Settings → Pages**.

Chaque nouveau push sur `main` relance automatiquement la publication.
