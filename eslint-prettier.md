<a name="top"></a>
# Configuration d'un formateur et d'un linter pour node.js
## Table des matières
+ [Installation](#installation)
+ [configuration de eslint](#configuration-de-eslint)
+ [Configuration de prettier](#configuration-de-prettier)
+ [Ajout de scripts dans `package.json` :](#scripts)

### Installation
```sh
npm i -D eslint eslint-plugin-prettier prettier eslint-config-prettier
```

### configuration de eslint
```sh
npx eslint --init
```
> Choisir la configuration `standard` et l'environnement `node.js` et confirmer l'installation des dépendances nécessaires

#### `.eslintrc.json`
```json
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true
    },
    "extends": [
        "standard"
    ],
    "parserOptions": {
        "ecmaVersion": 12
    },
    "rules": {
        "semi": [
            "error",
            "always"
        ]
    }
}
```
[⬆️ Haut de la page](#top)  

### Configuration de prettier
#### `.prettierc.json`
```json
{
  "tabWidth": 2,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "none"
}

```

<a name="scripts"></a>
### Ajout de scripts dans `package.json` :
```json
"lint": "eslint --fix *.js routes/ services/", 
"format": "prettier --write *.js routes/ services/"
```
[⬆️ Haut de la page](#top)  