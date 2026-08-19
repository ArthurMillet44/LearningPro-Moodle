# Configuration API Moodle

## Table des matières

- [Configuration API Moodle](#configuration-api-moodle)
  - [Activer webservices](#activer-webservices)
  - [Activer Protocole Rest](#activer-protocole-rest)
  - [Créer un service externe](#creer-un-service-externe)
  - [Créer le token](#creer-le-token)
- [Tester API](#tester-api)

### Activer webservices

- `Administration du site` -\> `Server` -\> `Web services` -\> `Overview`
- Vérifier que les webservices sont activés :
  - `Enable Web Services` -\> `Yes` -\> `Web services must be enabled in Advanced features.`

### Activer Protocole Rest

- `Administration du site` -\> `Server` -\> `Web services` -\> `Manage protocols`
- Vérifier que le protocol Rest est activé :
  - `REST protocol` -\> `2024100700` -\> Oeil ouvert

### Créer un service externe

- `Administration du site` -\> `Server` -\> `Web services` -\> `External services` -\> `Add`
- Remplisser les champs suivants :
  - Name : `API`
  - Shortname : `api`
  - Enabled : `true`
  - Authorized users only : `true`
  - Cliquez sur `Add services`
- Ajouter des fonctions
  - `core_course_get_categories`
  - `core_course_get_contents`
  - `core_course_get_courses`
  - `core_course_get_courses_by_field`
  - `core_enrol_get_enrolled_users`
  - `core_user_create_users`
  - `enrol_manual_enrol_users`
  - `core_user_get_users_by_field`
- Ajouter l'utilisateur autorisé
  - `Administration du site` -\> `Server` -\> `Web services` -\> `External services`
  - Trouver le service `API` puis `Authorized users`
  - Ajouter l'admin

### Créer le token

- `Administration du site` -\> `Server` -\> `Web services` -\> `Manage tokens` -\> `Create token`
- Remplir les champs suivants :
  - Name: `API_token`
  - User: Le user précédemment ajouté dans les `Authorized users`
  - Service: `API`
  - Cliquer sur `Save changes`
- Copier le token (copiable uniquement à ce moment)

# Tester API

### Créer un utilisateur

```bash
curl -X POST "${URL}" \ 
  -d "${TOKEN}" \   
  -d "wsfunction=core_user_create_users" \  
  -d "moodlewsrestformat=json" \   
  -d "users[0][username]=testuser" \   
  -d "users[0][password]=TestPassword123!" \   
  -d "users[0][firstname]=Jean" \   
  -d "users[0][lastname]=Dupont" \   
  -d "users[0][email]=jean.dupont@example.com"
```

### Récupérer l'ID d'un utilisateur créé

```bash
curl "${URL}" \
  -d "${TOKEN}" \
  -d "wsfunction=core_user_get_users_by_field" \
  -d "moodlewsrestformat=json" \
  -d "field=username" \
  -d "values[0]=testuser"
```

### Lister tous les cours disponibles

```bash
curl "${URL}" \
  -d "${TOKEN}" \
  -d "wsfunction=core_course_get_courses" \
  -d "moodlewsrestformat=json"
```

### Récupérer un cours spécifique par l'ID

```bash
curl "${URL}" \
  -d "${TOKEN}" \
  -d "wsfunction=core_course_get_courses_by_field" \
  -d "moodlewsrestformat=json" \
  -d "field=id" \
  -d "value=${COURSE_ID}"
```

### Inscrire l'utilisateur a un cours

```bash
curl "${URL}" \
  -d "wstoken=${TOKEN}" \
  -d "wsfunction=enrol_manual_enrol_users" \
  -d "moodlewsrestformat=json" \
  -d "enrolments[0][roleid]=5" \
  -d "enrolments[0][userid]=${USER_ID}" \
  -d "enrolments[0][courseid]=${COURSE_ID}"
```

### Inscrire l'utilisateur à plusieurs cours

```bash
  curl -X POST "${URL}" \
  -d "wstoken=${TOKEN}" \
  -d "wsfunction=enrol_manual_enrol_users" \
  -d "moodlewsrestformat=json" \
  -d "enrolments[0][roleid]=5" \
  -d "enrolments[0][userid]=${USER_ID}" \
  -d "enrolments[0][courseid]=${COURSE_ID}" \
  -d "enrolments[1][roleid]=5" \
  -d "enrolments[1][userid]=${USER_ID}" \
  -d "enrolments[1][courseid]=${COURSE_ID_2}"
```

### Vérifier l'inscription d'un utilisateur à un cours

```bash
curl "${URL}" \
  -d "wstoken=${TOKEN}" \
  -d "wsfunction=core_enrol_get_enrolled_users" \
  -d "moodlewsrestformat=json" \
  -d "courseid=${COURSE_ID}"
```

### Récupérer le contenu du cours

```bash
curl "${URL}" \
  -d "wstoken=${TOKEN}" \
  -d "wsfunction=core_course_get_contents" \
  -d "moodlewsrestformat=json" \
  -d "courseid=${COURSE_ID}"
```

### Récupérer tous les cours d'un utilisateur

```bash
curl "${URL}" \
  -d "wstoken=${TOKEN}" \
  -d "wsfunction=core_enrol_get_users_courses" \
  -d "moodlewsrestformat=json" \
  -d "userid=${USER_ID}"
```