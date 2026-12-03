# Les Plats de Anna

Site vitrine du restaurant **Les Plats de Anna** (Abomey-Calavi, Bénin).

- Page statique unique : `index.html` (HTML, CSS et JavaScript sans dépendance, polices Google Fonts).
- Illustrations vectorielles animées (SVG + CSS), sans WebGL : fluide sur les téléphones modestes.
- Carte avec prix en FCFA, panier qui prépare un message WhatsApp, avis Google, infos pratiques.
- Respecte `prefers-reduced-motion` et le thème clair/sombre du système.

## Modifier le contenu

Les plats, prix, jus et avis se trouvent dans les tableaux `DISHES`, `JUICES` et `REVIEWS` au début du script.
Le numéro WhatsApp est la constante `PHONE_INTL` (format international, sans `+`).

## Déploiement

Site statique : aucun build. Sur Vercel, importer le dépôt avec les réglages par défaut (Framework : Other).
