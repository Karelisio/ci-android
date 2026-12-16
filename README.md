# ci-android

Workflow réutilisable : tests, lint et APK signé en parallèle sur chaque PR, puis release sur `main` sans rebuild (l'APK vert de la PR est repris via l'empreinte du tree git).

## Brancher une appli

1. L'appli a un fichier `VERSION` (X.Y.Z), un `CHANGELOG.md` (sections `## X.Y.Z`), un module `app`, et lit `versionCode` dans `GITHUB_RUN_NUMBER`.
2. Garder son fichier de workflow actuel (le `run_number` continue) et remplacer ses jobs par celui de Bulle : [`build.yml`](https://github.com/Karelisio/Bulle/blob/main/.github/workflows/build.yml).
3. Y adapter `apk-name` (préfixe de `Nom-vX.Y.Z.apk` et du titre de release), `gradle-args` (facultatif), et les noms des quatre secrets de signature.
4. La signature est injectée (`android.injected.signing.*`) : aucun `signingConfig` n'est requis dans Gradle.
5. Garder les déclencheurs `push` sur main, `pull_request`, `workflow_dispatch` et `schedule` (cache), ainsi que les permissions `contents: write`, `actions: read` et `pull-requests: read`.
6. Réglages du dépôt : autoriser la fusion automatique, et ajouter une règle sur `main` qui exige le check `android / valide` et une branche à jour.
7. Incrémenter `VERSION` et `CHANGELOG.md` dans la PR : à la fusion, la release `vVERSION` est publiée si le tag n'existe pas.
8. Seuls README, `docs/` et `.claude/` sont considérés comme de la doc (pas de build, check vert).
