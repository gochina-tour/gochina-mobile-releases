# gochina-mobile-releases

Canal de distribution sideload de l'app Android **gochina-mobile** pendant la phase pré-publication (avant Google Play Store et TestFlight).

**Ce repo n'est PAS le source.** Le source Flutter de l'app vit sur le repo privé [`gochina-tour/gochina-mobile`](https://github.com/gochina-tour/gochina-mobile). Ce repo-ci sert uniquement à héberger les binaires APK pour permettre aux testeurs de mettre à jour l'app en quelques taps.

## Conventions

- **Tag** : `vMAJOR.MINOR.PATCH` (3 composantes semver, match exact le `versionName` de `pubspec.yaml` strippé du `+buildNumber`)
- **Asset APK** : `gochina-mobile-MAJOR.MINOR.PATCH.apk` (un seul fichier par release)
- **Notes** : un court résumé des changements user-facing pour le dialog in-app

## Process de release

Documenté dans le repo source : [`gochina-mobile/RELEASE.md`](https://github.com/gochina-tour/gochina-mobile/blob/main/RELEASE.md).

## Comment l'app détecte les mises à jour

L'app interroge l'API publique GitHub :

```
GET https://api.github.com/repos/gochina-tour/gochina-mobile-releases/releases/latest
```

Compare le `tag_name` avec sa propre version installée (via `package_info_plus`). Si plus récente, ouvre un dialog avec les release notes + bouton "Télécharger" qui lance le navigateur sur `assets[].browser_download_url`. L'utilisateur termine l'install à la main via l'installeur Android natif.
