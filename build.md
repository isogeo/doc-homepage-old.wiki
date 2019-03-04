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
- `v2018-10` : ne déclenchera pas de msie en production

En cas d'erreur, il est possible de renommer une étiquette :

``` git
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```
