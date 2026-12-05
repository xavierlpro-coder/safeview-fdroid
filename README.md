# safeview-fdroid

Dépôt F-Droid personnel de **SafeView** (`com.safeview`), distinct de celui de SafeTracks — voir l'ADR-0005 du dépôt SafeView.

## Ajouter le dépôt dans le client F-Droid

URL du dépôt : `https://xavierlpro-coder.github.io/safeview-fdroid/repo`

À la première publication, vérifier l'empreinte de la clé du dépôt (affichée par `fdroid update` dans le log du workflow) et l'ajouter à l'URL : `…/repo?fingerprint=<SHA-256>`.

## Fonctionnement

1. Un tag `vX.Y.Z` sur SafeView lance son workflow `release.yml` : APK release signé, GitHub Release, puis copie de l'APK dans `fdroid/repo/` de ce dépôt (commit sur `main`).
2. Ce push déclenche `publish.yml` ici : `fdroid update` régénère et signe l'index, puis le dossier `repo/` est déployé sur GitHub Pages.

Seuls les APK, `fdroid/config.yml` et `fdroid/metadata/` sont versionnés ; l'index est régénéré à chaque publication.

| Fichier | Rôle |
|---|---|
| `fdroid/config.yml` | nom, URL, description du dépôt ; mots de passe lus dans l'environnement |
| `fdroid/metadata/com.safeview.yml` | fiche de l'app (résumé, description, catégories, liens) |
| `fdroid/repo/*.apk` | APK publiés (poussés par la release SafeView) |
| `.github/workflows/publish.yml` | index signé + déploiement Pages |

## Mise en place (une seule fois)

1. **Clé de signature du dépôt** (différente de la clé de l'app), sur le poste :
   ```
   keytool -genkeypair -storetype PKCS12 -keystore safeview-fdroid-repo.p12 -alias safeview-repo -keyalg RSA -keysize 4096 -validity 10000 -dname "CN=SafeView F-Droid repo"
   ```
   La sauvegarder hors du poste : la perdre oblige les utilisateurs à réajouter le dépôt.
2. **Secrets de ce dépôt** : `FDROID_KEYSTORE_BASE64` (`base64 -w0 safeview-fdroid-repo.p12`), `FDROID_KEYSTORE_PASS`, `FDROID_KEY_ALIAS` (`safeview-repo`), `FDROID_KEY_PASS` (= mot de passe du keystore en PKCS12).
3. **GitHub Pages** : Settings → Pages → Source : *GitHub Actions*. Pages sur un dépôt **privé** exige un abonnement GitHub payant ; sinon rendre ce dépôt public (il ne contient que des APK déjà publics).
4. **Côté SafeView** : secret `FDROID_REPO_TOKEN` = PAT à grain fin, *Contents: read and write* sur ce dépôt uniquement.

Le premier `publish.yml` réussi a besoin d'au moins un APK ; on peut le lancer à la main (*Run workflow*) pour vérifier les secrets.

## Licence

GPL-3.0-or-later, comme SafeView (`LICENSE`).
