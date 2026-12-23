# Swift Catalog — versions

Ce dépôt ne contient pas le code source du module : il sert uniquement à
distribuer les versions publiées.

- `latest.json` — la dernière version disponible, et l'adresse de son zip.
- `dist/` — les zips, un par version.

Le bouton **Outils → Mise à jour** de Swift Catalog lit `latest.json`,
compare avec la version installée sur la boutique, et installe le zip
annoncé si elle est plus récente.

Pour publier une version : déposer le zip dans `dist/`, puis mettre à jour
`version`, `date`, `notes` et `zip` dans `latest.json`.
