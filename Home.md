Isogeo Help - Development wiki
==============================

# Deploy

## Deploy on QA

Each commit triggers a deployment to QA:

- https://qaisogeohelp.z28.web.core.windows.net/ 
- http://help.qa.isogeo.com/

## Deploy on PROD

Each tagged commit. See: https://git-scm.com/book/en/v2/Git-Basics-Tagging.

`XXXXXX`is the commit reference.

```bash
git tag -a v2018.10 XXXXXXX -m "October 2018"
git push origin v2018.10
```

Published URLs:

- https://prodisogeohelp.z28.web.core.windows.net/ 
- http://help.isogeo.com/

### Tag naming rules

Take care about tag name, which are filtered in CI config:

* `v2018.10`: OK
* `v2018-10` or `v2018.10.1`: won't trigger

To rename a tag:

``` git
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```
