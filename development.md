# Développement

## Environnement de développement

### NodeJS et yarn

Installer :

* une version de NodeJS compatible (cf. `package.json`)
* [yarn](https://yarnpkg.com/fr/)

Installer les dépendances :

```powershell
yarn
```

### Gitbook

Installer Gitbook pour générer le site web :

```powershell
yarn global add gitbook-cli
# ou avec npm
npm install --global --production gitbook-cli
```

----

## Lancer en local

Une fois les prérequis installés, visualiser le site en local :

```powershell
yarn dev
# ou
yarn gitbook serve
```

Ouvrir <http://localhost:4000>.
