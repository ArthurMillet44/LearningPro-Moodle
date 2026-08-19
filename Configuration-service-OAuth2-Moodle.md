# Configuration service OAuth2 Moodle

## Pourquoi le SSO ?

Par défaut, Moodle gère ses propres comptes avec ses propres mots de passe, indépendamment du site LearningPro. Sans SSO, un utilisateur aurait deux identités distinctes, une sur le site et une sur Moodle. Il faudrait lui communiquer des identifiants Moodle séparés, ce qui crée une mauvaise expérience utilisateur et un problème de gestion des mots de passe.

Le Single Sign-On permet avec un seul compte de se connecter à deux endroits. L'utilisateur se connecte sur LearningPro, et Moodle lui fait automatiquement confiance sans lui demander de mot de passe supplémentaire.

## Comment ça fonctionne ?

Le protocole utilisé est OAuth2. Dans ce flux, le site LearningPro va jouer le rôle de fournisseur d'identité et Moodle le rôle du client.

Voici le flux complet quand un utilisateur clique sur "Se connecter avec LearningPro" depuis Moodle :

```
1. Moodle redirige le navigateur vers le backend LearningPro
   → /api/oauth/authorize

2. Le backend vérifie que l'utilisateur est connecté sur le site
   (via son cookie de session JWT)
   → Si non connecté : redirigé vers la page de login du site
   → Si connecté mais sans cours acheté : redirigé vers /acces-refuse

3. Le backend génère un code temporaire (valable 5 minutes, usage unique)
   et redirige le navigateur vers Moodle avec ce code

4. Moodle contacte directement le backend :
   → POST /api/oauth/token  échange le code contre un access token
   → GET /api/oauth/userinfo : récupère le profil de l'utilisateur
     (prénom, nom, email)

5. Moodle connecte l'utilisateur automatiquement
   L'utilisateur accède à son compte sans avoir tapé de mot de passe Moodle
```

## Activer plugin OAuth2 sur Moodle

- `Site administration` -\> `Plugins` -\> `Authentication` -\> `Manage Authentication` -\> Vérifier que l'oeil sur `OAuth2` est ouvert.

## Configurer le service

- `Site administration` -\> `Server` -\> `OAuth2 services` -\> `Create New service : Custom`
  - Name : `LearningPro`
  - Client ID: `moodle-client`
  - Client secret : `<un-secret-choisi>`
  - This service will be used: `Login Page and internal services`
  - Name displayed on the login page : `Se connecter avec LearningPro`
  - `Save changes`
- Ensuite retourner ici `Site administration` -\> `Server` -\> `OAuth2 services` et normalement vous verrez apparaitre votre service
- A droite cliquez sur `Configure endpoints`
  - `Create new endpoint for issuer LearningPro` :
    - Name : `authorization_endpoint`
    - URL: `<url-backend/api/oauth/authorize`
  - `Create new endpoint for issuer LearningPro` :
    - Name : `token_endpoint`
    - URL: `<url-backend/api/oauth/token`
  - `Create new endpoint for issuer LearningPro` :
    - Name : `userinfo_endpoint`
    - URL: `<url-backend/api/oauth/userinfo`
- Ensuite retourner ici `Site administration` -\> `Server` -\> `OAuth2 services` puis cliquez sur `Configure user field mapping`
  - `Create new user fiel mapping for issuer LearningPro` :
    - External field name : `email`
    - Internal field name : `email`
  - `Create new user fiel mapping for issuer LearningPro` :
    - External field name : `given_name`
    - Internal field name : `firstname`
  - `Create new user fiel mapping for issuer LearningPro` :
    - External field name : `family_name`
    - Internal field name : `lastname`

Si tout fonctionne correctement, pour un utilisateur ayant un compte créé sur moodle après un paiement, ce dernier devrait pouvoir se connecter à Moodle en se connectant sur le site de LearningPro grâce au bouton `Se connecter avec LearningPro`

Attention, un utilisateur connecté sur le site doit avoir payé un cours pour pouvoir se connecter à Moodle. Il ne pourra pas se connecter tant qu'il n'a pas payé de cours.