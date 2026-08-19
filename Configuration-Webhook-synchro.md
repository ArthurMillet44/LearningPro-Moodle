# 1 - Télécharger le plugin

* Rendez-vous sur : https://moodle.org/plugins/local_webhooks/versions
* Télécharger la version 3.0.5 qui fonctionne toujours pour Moodle 4.5.8 même si ce n'est pas précisé

# 2 - Installer le plugin

* Rendez-vous dans `Administration du site -> Plugin -> Install Plugins`
* Drag & Drop le zip téléchargé à l'étape 1
* Cliquez sur `Install -> Continue -> Upgrade database now`

# 3 -  Ajouter un service

* Rendez-vous dans `Administration du site -> Server -> WebHooks -> Add Service`
* Remplissez les champs suivants :  
  * Name : `LinkMoodleAndWebsiteDatabase`
  * URL : [\<url-backend\>/api/webhook/moodle](https://app-0878fa57-b652-432f-ae1d-e875b8528b1a.cleverapps.io/api/webhook/moodle)
  * token : `<un token choisi>`
* Enfin cochez les `events` suivants :  
  * `\core\event\course_created`
  * `\core\event\course_deleted`
  * `\core\event\course_updated`
* Puis cliquez sur `Save Changes`