# twice-catalog

Catalogue d'albums de l'app **Twice** (deux albums par jour : une Face A dans un genre que tu écoutes, une Face B dans un genre à découvrir).

- `catalog.json` : genres et albums (classiques, « à creuser » et pépites), avec pochettes et liens Deezer / Apple Music.
- Mis à jour automatiquement chaque lundi par le workflow « Catalogue » du dépôt de l'app.
- L'app le lit via jsDelivr : https://cdn.jsdelivr.net/gh/yacinei10/twice-catalog@main/catalog.json

Ne pas modifier à la main : la source est `data/albums.mjs` et `data/genres.mjs` dans le dépôt de l'app.
