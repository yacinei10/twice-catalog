# twice-catalog

Catalogue d'albums de l'app **Twinyl** (deux albums par jour : un recto dans un genre que tu écoutes, un verso dans un genre à explorer).

- `catalog.json` : genres et albums (classiques, « à creuser » et pépites), avec pochettes et liens Deezer / Apple Music.
- Textes en français (`pitch`) et en anglais (`pitchEn`). Mis à jour automatiquement par le workflow « Catalogue » du dépôt de l'app.
- L'app le lit via jsDelivr : https://cdn.jsdelivr.net/gh/yacinei10/twice-catalog@main/catalog.json

Ne pas modifier à la main : la source est `data/albums.mjs` et `data/genres.mjs` dans le dépôt de l'app.
