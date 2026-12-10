# SoloFoot ⚽

**Ton terrain. Ta progression.** Une application de préparation individuelle au football, en français, pensée pour les joueurs qui veulent progresser entre les entraînements en club.

## Démarrer

SoloFoot est une application web statique : aucun abonnement Forge, aucun serveur et aucune dépendance à installer.

- **Sur ordinateur :** ouvre `index.html` dans un navigateur.
- **Pour tester le mode PWA / hors-ligne :** lance un serveur local depuis ce dossier :

  ```bash
  python3 -m http.server 8000
  ```

  Puis ouvre `http://localhost:8000`.

## Fonctionnalités

- Tableau de bord et objectif de trois séances par semaine.
- 8 séances guidées : maîtrise du ballon, vitesse et appuis, dribbles, finition, passes, renforcement, jongles, coordination.
- Filtres par catégorie.
- 3 programmes de progression sur 7 jours.
- Minuteur intégré à chaque séance.
- Validation et historique des séances.
- Statistiques : séances, minutes et série de jours.
- Profil joueur personnalisable.
- Export des données personnelles au format JSON.
- Sauvegarde locale dans le navigateur (`localStorage`).
- Mise en cache pour un usage hors connexion après la première visite.

## Installer sur téléphone

Une fois le site publié en HTTPS :

- **iPhone :** ouvrir l'adresse dans Safari → Partager → Ajouter à l'écran d'accueil.
- **Android :** ouvrir l'adresse dans Chrome → menu → Installer l'application / Ajouter à l'écran d'accueil.

L'application s'adapte aux écrans mobiles et ordinateurs. Cette version est une **PWA**, pas encore une application native publiée sur l'App Store ou Google Play.

## Publier gratuitement avec GitHub Pages

1. Crée un dépôt GitHub nommé `solofoot`.
2. Envoie tous les fichiers de ce dossier à la racine du dépôt, sur la branche `main`.
3. Dans GitHub : **Settings → Pages → Build and deployment → Source : GitHub Actions**.
4. Le workflow `.github/workflows/deploy-pages.yml` publiera automatiquement le site à chaque mise à jour de `main`.
5. L'adresse sera généralement `https://TON-PSEUDO.github.io/solofoot/`.

Le service worker et le manifeste utilisent des chemins relatifs pour fonctionner dans un sous-dossier GitHub Pages.

## Structure

```text
.
├── .github/workflows/deploy-pages.yml
├── .gitignore
├── LICENSE
├── README.md
├── DEPLOY.md
├── app.js
├── icon.svg
├── index.html
├── manifest.webmanifest
├── styles.css
└── sw.js
```

## Données et confidentialité

Aucun compte n'est créé et aucune donnée n'est envoyée à un serveur dans cette version. Le profil et l'historique restent dans le stockage local du navigateur. Ils ne se synchronisent pas automatiquement entre plusieurs appareils. Utilise l'export JSON pour sauvegarder tes données.

## Limites actuelles

- Pas encore de comptes utilisateurs ni de synchronisation cloud.
- Pas de paiement ou d'abonnement intégré.
- Pas de publication native sur les stores.
- Les contenus d'entraînement sont des conseils généraux : adapte l'intensité à ton niveau, échauffe-toi et arrête en cas de douleur.

## Licence

MIT — voir `LICENSE`.
