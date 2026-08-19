# Hébergement Moodle Clever Cloud

## Table des matières – Hébergement Moodle sur Clever Cloud

- [Étape 1 : Téléchargement et configuration initiale de Moodle 4.5](#%C3%A9tape-1--t%C3%A9l%C3%A9chargement-et-configuration-initiale-de-moodle-45)
- [Étape 2 : Création de l’application PHP moodle-server](#%C3%A9tape-2--cr%C3%A9ation-de-lapplication-php-moodle-server)
- [Étape 3 : Création de la base de données moodle-database](#%C3%A9tape-3--cr%C3%A9ation-de-la-base-de-donn%C3%A9es-moodle-database)
- [Étape 4 : Configuration des variables d’environnement de l’application PHP](#%C3%A9tape-4--configuration-des-variables-denvironnement-de-lapplication-php)
- [Étape 5 : Création du FS-Bucket moodle-bucket](#%C3%A9tape-5--cr%C3%A9ation-du-fs-bucket-moodle-bucket)
- [Étape 6 : Liaison du FS-Bucket et configuration du domaine](#%C3%A9tape-6--liaison-du-fs-bucket-et-configuration-du-domaine)
- [Étape 7 : Ajout du remote Git Clever Cloud et déploiement](#%C3%A9tape-7--ajout-du-remote-git-clever-cloud-et-d%C3%A9ploiement)
- [Étape 8 : Vérification du bon fonctionnement de Moodle](#%C3%A9tape-8--v%C3%A9rification-du-bon-fonctionnement-de-moodle) \`

## Étape 1 : Téléchargement et configuration initiale de Moodle 4.5

- Télécharger Moodle 4.5
- Extraire l'archive

  ```
  cd moodle/
  git init
  cp config-dist.php config.php
  ```
- Supprimer le contenu de `config.php` puis coller le contenu suivant :

```
<?php
unset($CFG);
global $CFG;
$CFG = new stdClass();

$CFG->dbtype    = 'mysqli';
$CFG->dblibrary = 'native';
$CFG->dbhost    = getenv("MYSQL_ADDON_HOST");
$CFG->dbname    = getenv("MYSQL_ADDON_DB");
$CFG->dbuser    = getenv("MYSQL_ADDON_USER");
$CFG->dbpass    = getenv("MYSQL_ADDON_PASSWORD");
$CFG->prefix    = 'mdl_';
$CFG->dboptions = array (
  'dbpersist' => 0,
  'dbport' => getenv("MYSQL_ADDON_PORT"),
  'dbsocket' => '',
  'dbcollation' => 'utf8mb4_0900_ai_ci',
);

$CFG->wwwroot   = getenv("URL");
$CFG->dataroot  = '/app/moodledata';
$CFG->admin     = 'admin';

$CFG->directorypermissions = 0777;

$CFG->sslproxy = true;

require_once(__DIR__ . '/lib/setup.php');
```

- Puis faites les commandes suivantes :

```
git add .
git commit -m "Configure Moodle for Clever Cloud"
```

## Étape 2 : Création de l’application PHP moodle-server

- Aller dans l'interface CleverCloud et faites les actions suivantes :
- `Create` -\> `An application`
- Type d'application : `PHP`
- Moyen de déploiement : `Git`

## Étape 3 : Création de la base de données moodle-database

- `Create` -\> `an add-on` -\> `MySql`

## Étape 4 : Configuration des variables d’environnement de l’application PHP

- Dans les variables d'environnement de l'app php :
  - Mettez `CC_PHP_VERSION` à `8.1`
  - Ajouter une variable `MAX_INPUT_VARS` à `5000`
  - Ajouter une variable `URL` à `https://exemple.com`
  - Cliquez sur `Update changes`

## Étape 5 : Création du FS-Bucket moodle-bucket

- Créer le FS-Bucket
  - `Create` -\> `an add-on`
  - Choisir `File System Bucket`
  - Choisir `link`
  - Valider

## Étape 6 : Liaison du FS-Bucket et configuration du domaine

- Retourner dans les variables d'environnement de l'app Php
  - Ajouter la variable `CC_FS_BUCKET`
  - Aller dans le `Addon dashboard` du FS-Bucket et copier la valeur de `CC_FS_BUCKET`
  - Modifier `/some/empty/folder` par `moodledata`
- Configurer le nom de domaine :
  - Aller dans `Domain names`
  - Soit ajouter un nom de domaine ou copier le nom de domaine dans `Domain names linked to this application`
  - Aller dans les variables d'environnement et changer la valeur de `URL` par le nom de domaine copier en rajoutant devant `https://`

## Étape 7 : Ajout du remote Git Clever Cloud et déploiement

- Sur votre ordinateur faites les commandes suivantes:

```
git remote add clever <URL>
git push clever master
```

## Étape 8 : Vérification du bon fonctionnement de Moodle

Pour vérifier que cela fonctionne, dans les logs de l'application php moodle-server, vous devriez avoir ces messages :

```
Build succeeded
Successfully deployed
```

En allant sur votre nom de domain vous devriez voir apparaitre la page des mentions légales de Moodle. Vous pouvez maintenant passer au paramétrage du site Moodle.