# Stride (SoleStyle) - Static Site Mirror

Version statique complète prête pour l'hébergement sur **GitHub Pages** ou tout serveur web statique.

## Structure
- `index.html` : Page d'accueil
- `products/`, `categories/`, `about/`, `cart/`, `wishlist/`, `size-guide/` : Toutes les sous-pages du site (29 pages HTML au total)
- `_astro/` : Feuille de style principale (`Base.JnIPZxPi.css`)
- `assets/` : Polices `.woff2` (Inter & Outfit) et images locales
- `solestyle.html` : Version mono-fichier autonome de la page d'accueil (CSS, polices et images intégrés en base64)
- `.nojekyll` : Indique à GitHub Pages de servir le dossier `_astro/` sans filtrage Jekyll

## Déploiement sur GitHub Pages
1. Uploadez le contenu de ce dossier à la racine de votre dépôt GitHub.
2. Dans **Settings → Pages**, sélectionnez la branche `main` et le dossier `/ (root)`.
