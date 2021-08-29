<a name="top"></a>
Afin de sécuriser les requêtes entre le client et le serveur, l'application fais appel aux tokens d'authentifications.
## Table des matières
  * [Authentification avec Token JWT](#authentification-avec-token-jwt)
  * [JWT, qu’est ce c’est ?](#def)
    + [Le Header](#le-header)
    + [Le Payload](#le-payload)
    + [La Signature](#la-signature)
- [Utilisation de JWT](#utilisation-de-jwt)
  * [Installation](#installation)
  * [Authentification dans node.js](#authentification-dans-nodejs)
  * [Récupération du token coté client (ReactJS)](#front)


## Authentification avec Token JWT
- De nombreuses applications Web utilisent un token, très souvent JWT (JSON Web Token) au lieu d’authentification par session.

- Dans l'application basée sur le token, à chaque nouvelle connexion, le serveur contrôle la validité des informations et retourne un token JWT
  avec secret au client.

- Le client stocke le token (généralement dans le stockage local) et inclut le token dans l'en-tête (Header) à chaque demande. Le serveur valide alors le
  JWT à chaque demande de client et envoie une réponse.

![](https://miro.medium.com/max/1260/1*IqAodJn46th31XLkU5Qf1w.jpeg)

<a name="def"></a>

## JWT, qu’est ce c’est ?

[Wikipedia](https://fr.wikipedia.org/wiki/JSON_Web_Token)

- JWT pour JSON Web Token est une méthode sécurisée d’échange d’informations, décrite par la RFC 7519. L’information est échangée sous la forme d’un jeton signé afin de pouvoir en vérifier la légitimité. Ce jeton est compact et peut être inclus dans une URL sans poser de problème.
- Un JWT est composé de trois parties, chacune contenant des informations
  différentes :
  - Header
  - Payload
  - Signature

> Ces trois parties sont chacunes encodées en base64url, puis concaténées en utilisant des points (“.”).  

[⬆️ Haut de la page](#top)  

### Le Header

La première partie, le Header, est un JSON encodé en base64 qui décrit le type de token et l'algorithme utilisé pour la signature.

```js
{
"alg": "HS256",
"typ": "JWT"
}
```

> Ici, le header indique que la signature a été générée en utilisant HMAC-SHA256.

### Le Payload

Le payload est la partie du token qui contient les informations que l’on souhaite transmettre. Ces informations sont appelées “claims”. Il est possible d’ajouter au token les claims que l’on souhaite, mais un certain nombre de claims sont déjà prévus dans les spécifications de JWT.

- Exemple de Payload :

```js
{
"sub": "John Doe",
"exp": "1485968105",
"admin": true
}
```

> Par exemple, sub identifie le sujet du token (qui le token identifie), iss(issuer) va permettre d’identifier l’émetteur du token ou encore exp qui
> indique la date d’expiration du token. Si la date d’expiration est dépassée, le token sera rejeté.

### La Signature

La signature est la dernière partie du token. Elle est créée à partir du header et du payload générés et d’un secret. Une signature invalide implique systématiquement le rejet du token.

Une fois ces 3 éléments générés, on peut assembler notre token JWT.

`signature = HMAC-SHA256(key, header + '.' + payload)`

`token = encodeBase64(header) + '.' + encodeBase64(payload) + '.' + encodeBase64(signature)`

En reprenant les exemples précédents, le token retourné sera :
`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWJqZWN0IjoiSm9obiBkb2UiLCJhZG1pbiI6dHJ1ZSwiaWF0IjoiMTQ4NTk2ODEwNSJ9 .fiSiLFuR4RYuw606Djr2KtQ7y2u-G6OzlHchzklBcd0`

> On peut copier ce token sur https://jwt.io/ pour tester son décodage.  

[⬆️ Haut de la page](#top)  

# Utilisation de JWT

## Installation

```sh
npm install jsonwebtoken
```

## Authentification dans node.js

Lors de la connexion, l'on va vérifier les informations fournies par le client et renvoyer un token d'authentification dans le header de la réponse

> `admin.js`

```js
const { verifyPassword } = require("../services/verify");
const { generateToken } = require("../services/token");

// Utilisation de services à travers des middlewares
router.post("/", verifyPassword, generateToken);
```

> `services/token.js`

```js
const jwt = require("jsonwebtoken");

const generateToken = (req, res) => {
  const token = jwt.sign(
    { id: req.id, pseudo: req.pseudo }, // Payload
    process.env.SECRET, // Secret
    { algorithm: "HS256" } // Header
  );
  res.header("Access-Control-Expose-Headers", "x-access-token");
  res.set("x-access-token", token);
  res.status(200).send({ auth: true });
};

module.exports = {
  generateToken
};
```
[⬆️ Haut de la page](#top)  

<a name="front"></a>
## Récupération du token coté client (ReactJS)

```js
import Axios from 'axios';
import jwt from 'jsonwebtoken';

//
  ...
//

Axios.post('/admins', {email, password})
    .then(res => {

        // Récupération du Token
        const token = res.headers['x-access-token']

        // On efface les données déjà présentes dans le localstorage
        localStorage.clear()

        // Stockage du token dans le localstorage
        localStorage.setItem('token', token)

        // Stockage des informations nécessaires à l'appli dans le stockage local
        localStorage.setItem('pseudo', jwt.decode(token).pseudo)
    })
    .catch(err => console.log(err.response.data.message)
```

[⬆️ Haut de la page](#top)  
