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

Chaque commit étiqueté (*tagged*) publié sur la branche *master* déclenche un déploiement en production. Le commit doit être étiqueté par un membre ayant les droits Github de publication sur le dépôt correspondant.

> Pour comprendre l'étiquetage des commits, voir <https://git-scm.com/book/en/v2/Git-Basics-Tagging>.

Commande exemple dans un terminal *git*, où `XXXXXX` est la signature (hash) du commit :

```git
git tag -a 2019.09 XXXXXXX -m "September 2019"
git push origin 2019.09
```

URLs finales :

- <https://prodisogeohelp.z28.web.core.windows.net/>
- <http://help.isogeo.com/>

#### Règles d'étiquetage

Les étiquettes des commits doivent respecter un certain formalisme. Les aides en ligne n'étant que du contenu, elles ne respectent pas Semver mais un numéro de version basé sur l'année et le mois. Exemples :

* 2019.09 : version publiée en septembre 2019
* 2019.09.1 pour une version correctrice de la version publiée en septembre 2019

En cas d'erreur, il est possible de renommer une étiquette :

``` git
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```
