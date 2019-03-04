# Développement

## Environnement de développement

Caractéristiques :

* utilisation de l'API en QA (certificat SSL requis + exception navigateur)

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
```

Ouvrir <http://localhost:400>.
