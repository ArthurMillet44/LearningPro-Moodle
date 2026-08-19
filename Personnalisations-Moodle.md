---
title: Personnalisations Moodle
---
# Personnalisations Moodle

Ce fichier recense toutes les modifications apportées au code Moodle par rapport au core. Les fichiers core ne sont jamais modifiés directement, les surcharges passent par le thème ou des plugins.

---

## Thème Boost

### Ouverture du bouton SSO dans un nouvel onglet

**Fichier** : `theme/boost/templates/core/loginform.mustache`

**Core surchargé** : `lib/templates/loginform.mustache`

Ajout de `target="_blank" rel="noopener noreferrer"` sur le lien du fournisseur d'identité OAuth2, afin que le bouton "Se connecter avec LearningPro" s'ouvre dans un nouvel onglet sans quitter Moodle.

### Reconnexion automatique après SSO

**Fichier** : `theme/boost/templates/core/loginform.mustache`

**Core surchargé** : `lib/templates/loginform.mustache`

Ajout d'un script dans le bloc `{{#js}}` du template de login. Lorsque l'utilisateur clique sur le bouton SSO, l'URL OAuth2 est mémorisée. Au retour sur l'onglet Moodle (événement `visibilitychange`), le flux OAuth2 est relancé automatiquement vers cette URL. LearningPro reconnaît alors la session active et redirige vers le callback Moodle, qui crée la session et redirige vers le dashboard.

Ce mécanisme évite que l'utilisateur ait à recliquer manuellement sur le bouton SSO après s'être connecté sur LearningPro.