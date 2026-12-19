# TCG Radar – Pokémon & Riftbound (League of Legends)

Site statique : aucune installation. Tout tourne dans le navigateur.

## Mettre en ligne sur GitHub
1. Crée un dépôt GitHub (de préférence **privé** pour ton projet, GitHub Pages privé demande un compte payant ; sinon public).
2. Envoie `index.html` et `README.md`.
3. Settings → Pages → Branch `main` / dossier root → Save.
4. Le site est disponible sur `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.
(Test local : ouvre `index.html` dans le navigateur. La caméra demande HTTPS, donc teste-la sur GitHub Pages.)

## Sources de données
- Pokémon : API pokemontcg.io (images + prix Cardmarket en euros : tendance, moyenne 7 j / 30 j).
- Riftbound : API Riftcodex (cartes et images).
- Rafraîchissement automatique des prix toutes les 15 minutes (les prix source bougent environ une fois par jour).

## Prix Riftbound
Aucune API gratuite sans clé ne donne les prix Riftbound en euros. Options : une clé Scrydex ou TCG API (tcgapi.dev, offre gratuite limitée), ou un scraper Cardmarket. À brancher dans `views.drops` (branche `game==='rb'`).

## Limites à connaître
- Le tirage des boosters est une simulation approximative des taux, pas les taux officiels.
- Le scanner lit le texte (OCR) : fiable sur noms anglais, moins sur cartes françaises ou reflets.
- Les prix sont des moyennes Cardmarket, pas les prix des magasins belges (il n'y a pas d'API de boutique ; ajoute-les dans `views.shops`).
