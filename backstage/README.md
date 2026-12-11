# Homelab Backstage

Application [Backstage 1.57.0](https://backstage.io) utilisée par le déploiement GitOps de `talos-02`.

Elle ajoute au socle généré par `@backstage/create-app` :

- l’authentification GitHub OAuth, sans accès invité ;
- la résolution de l’identité par node ID GitHub immuable ;
- la découverte des `catalog-info.yaml` des dépôts `BordetNicolas` ;
- PostgreSQL en production.

Le workflow GitHub Actions `Build Backstage image` vérifie la configuration, le formatage, les types et les tests, construit le backend et publie l’image `linux/amd64` dans GHCR.

## Développement local

Prérequis : Node `^24.15.0` et Yarn 4 via Corepack.

```sh
corepack enable
yarn install
yarn start
```

Le développement local attend `AUTH_GITHUB_CLIENT_ID`, `AUTH_GITHUB_CLIENT_SECRET` et `GITHUB_TOKEN`. La base locale reste SQLite en mémoire ; la production utilise PostgreSQL.

## Vérifications

```sh
yarn backstage-cli config:check --lax --strict \
  --config app-config.yaml --config app-config.production.yaml
yarn prettier:check
yarn tsc
yarn test
yarn build:backend
```

La configuration d’ingress, les secrets et la checklist de déploiement sont dans `../clusters/talos-02/manifests/backstage/`.
