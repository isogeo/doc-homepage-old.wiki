# Build and deploy

## Build

```powershell
yarn build
# ou
yarn gitbook build
```

Le dossier final est `_book`.

----

## Déploiement

Le déploiement est assuré par [Azure DevOps](https://dev.azure.com/isogeo/Documentations/_build). La configuration se fait via les fichiers `azure-pipelines.yml` contenus dans chaque dépôt.

> Voir [un exemple de configuration de CircleCI](https://github.com/isogeo/doc-admin/blob/master/azure-pipelines.yml).

Il pointe sur des stockages Azure configurés pour faire de l'hébergement.

> Consulter [la documentation sur l'hébergement de contenus statiques via le stockage Azure](https://docs.microsoft.com/fr-fr/azure/storage/blobs/storage-blob-static-website).

### Déploiement en QA

Chaque commit publié sur la branche `master` de chaque dépôt déclenche un déploiement en QA :

- <https://qaisogeohelp.z28.web.core.windows.net/>
- <http://help.qa.isogeo.com/>

### Déploiement en PROD

Le déploiement en production suit les [Development Guidelines d'Isogeo](http://help.isogeo.com/development-guidelines/git/workflow/#publication-mise-en-production).

URLs finales :

- <https://prodisogeohelp.z28.web.core.windows.net/>
- <http://help.isogeo.com/>
