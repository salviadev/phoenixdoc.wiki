# Utilisation

## Authentification et autorisation
Une authentification est nécessaire pour utiliser les différents services qui nécessite une authentification en passant par le BUS.

Pour s'authentifier, il faut faire un POST sur le service `*/authentif/api/session` qui crée une session

```

POST http://phenix.salviadeveloppement.com/bus/{namespace}/authentif/api/session
Content-Type: application/json

{"login":"hlm","password":"hlm"}
 
```

Si tout se passe bien, la réponse du POST `*/authentif/api/session` nous retourne dans les headers l'id de la session créée (SET-COOKIE) et dans le body le token : 

```
201 Created
Content-Type:  application/json; charset=utf-8
Set-Cookie:  connect.sid=s%3A013a49b8-38af-4e59-885c-4cdfea10b052.UqIF1AfXRKd0oNOwO77WFRxSboAxgu1MsnXfNHPt12s; Path=/; Expires=Mon, 30 Jan 2017 13:04:24 GMT; HttpOnly
Date:  Mon, 30 Jan 2017 11:04:24 GMT

{
   "token":"013a49b8-38af-4e59-885c-4cdfea10b052",
   ...
}

```

Une fois que l'authentification a réussi, on peut utiliser les services de différentes méthodes supportées par le BUS pour lui permettre de vérifier les autorisations : 
* Bearer authentification (Recommandé)
* Cookie (Recommandé)
* Token en paramètre
* Basic authentification

#### [Bearer authentification](http://www.bubblecode.net/fr/2016/01/22/comprendre-oauth2)
Ajouter dans les headers de la requête `Authorization: Bearer xxx` (xxx => token)

```
GET http://phenix.salviadeveloppement.com/bus/{namespace}/odata/{Entity}
Authorization: Bearer 013a49b8-38af-4e59-885c-4cdfea10b052
```

#### [Cookie]()
`Cookie xxx` automatiquement ajouté par le navigateur dans les headers de la requête. (xxx => valeur de Set-Cookie de la requête d'authentification). Rien à faire sur ce cas.

```
GET http://phenix.salviadeveloppement.com/bus/{namespace}/odata/{Entity}
Cookie: connect.sid=s%3A013a49b8-38af-4e59-885c-4cdfea10b052.UqIF1AfXRKd0oNOwO77WFRxSboAxgu1MsnXfNHPt12s
```

#### [Token en paramètre]()
Ajouter dans le querystring de la requête `token=xxx` (xxx => token)

```
GET http://phenix.salviadeveloppement.com/bus/{namespace}/odata/{Entity}?token=013a49b8-38af-4e59-885c-4cdfea10b052
```

#### [Basic authentification](https://en.wikipedia.org/wiki/Basic_access_authentication)
Ajouter dans les headers de la requête `Authorization: Basic xxx` (xxx => `login:password` encodé en base64). Ne nécessite pas une authentification préalable. L'authentification est fait sur la requête.

```
GET http://phenix.salviadeveloppement.com/bus/{namespace}/odata/{Entity}
Authorization: Basic QWxhZGRpbjpPcGVuU2VzYW1l
```



*******
[Back to BUS](./BUS)