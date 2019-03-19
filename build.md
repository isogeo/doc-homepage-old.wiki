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

Le déploiement est assuré par [CircleCI](https://circleci.com/gh/isogeo). La configuration se fait via les fichiers `.circleci/config.yml` contenus dans chaque dépôt.

> Voir [un exemple de configuration de CircleCI](https://github.com/isogeo/doc-admin/blob/master/.circleci/config.yml).

Il pointe sur des stockages Azure configurés pour faire de l'hébergement.

> Consulter [la documentation sur l'hébergement de contenus statiques via le stockage Azure](https://docs.microsoft.com/fr-fr/azure/storage/blobs/storage-blob-static-website).

### Déploiement en QA

Chaque commit publié sur la branche `master`de chaque dépôt déclenche un déploiement en QA :

- <https://qaisogeohelp.z28.web.core.windows.net/>
- <http://help.qa.isogeo.com/>

### Déploiement en PROD

Chaque commit étiqueté (*tagged*) publié sur la branche *master* déclenche un déploiement en production.

> Pour comprendre l'étiquetage des commits, voir <https://git-scm.com/book/en/v2/Git-Basics-Tagging>.

Commande exemple dans un terminal *git*, où `XXXXXX` est la signature (hash) du commit :

```git
git tag -a v2018.10 XXXXXXX -m "October 2018"
git push origin v2018.10
```

URLs finales :

- <https://prodisogeohelp.z28.web.core.windows.net/>
- <http://help.isogeo.com/>

#### Règles d'étiquetage

Les étiquettes des commits doivent respecter un certain formalisme, qui est filtré par la configuration de CircleCI :

- `v2018.10` ou `v2018.10.1`: OK
- `v2018-10` ou `2018.10` (sans le *v*) : ne déclencheront pas de mise en production

En cas d'erreur, il est possible de renommer une étiquette :

``` git
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```
