# Configurer un server SMTP Moodle

[[_TOC_]]

### Configuration compte google

- Aller sur le compte google de l'adresse mail envoyant les emails de Learning-Pro : https://myaccount.google.com/
- Aller dans l'onglet `Sécurité` et activer la validation en deux étapes
- Une fois cela fait rendez-vous dans `Mots de passe des applications`
- Ajouter `Moodle` comme nom d'application puis cliquer sur `Créer`
- Copier le mot de passe qui s'affiche

### Configuration Moodle

- Aller dans `Administration du site`-\> `Server` -\> `Outgoing mail configuration`
- Remplir les champs suivants :
  - SMTP hosts: `smtp.gmail.com`
  - SMTP security: `TLS`
  - SMTP Auth Type: `LOGIN`
  - SMTP username: Votre adresse mail google utilisée précedemment
  - SMTP password: Le mot de passe copié précedemment
  - No-reply address: Votre adresse mail google utilisée précedemment
- Aller dans `Administration du site`-\> `Server` -\> `Outgoing mail configuration` -\> `Test outgoing mail configuration`
- Ajouter les champs suivants :
  - To email address: L'adresse du destinataire du mail de test
  - From username or email address: Votre adresse mail
  - Additional subject: Le sujet du mail
  - Cliquer sur `Send a test message`
  - Vérifier que le destinataire a bien reçu le mail