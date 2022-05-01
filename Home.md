# Routes API

* POST : https://your_domain.com/api/signup -> Création de compte
* POST : https://your_domain.com/api/signin -> Connexion
* GET : https://your_domain.com/api/check_token_validity -> Vérification du token API
* POST : https://your_domain.com/api/project/create -> Création d'un projet

# Évènements WebSocket

| Type d'évènement | Nom de l'évènement | Paramètre 1 | Paramètre 2 | Paramètre 3 | 
|:----------------:|:------------------:|:-----------:|:-----------:|:-----------:|
|        on        |      joinRoom      |  projectId  |     ❌     |      ❌     |
|        on        |  retrieveProjects  |   userId    |     ❌     |      ❌     |
|       emit       |     projectList    |  projects   |     ❌     |      ❌     |
|        on        |   retrieveProject  |  projectId  |     ❌     |      ❌     |
|       emit       |    projectFromId   |   project   |     ❌     |      ❌     |
|        on        | addColumnToProject |  projectId  |newColumnName|      ❌     |
|        on        |  addTaskToColumn   |  projectId  |   columnId  |   taskName  |
|        on        |  modifyWholeProject|   project   |     ❌     |      ❌     |
|        on        |     modifyTask     |  projectId  |    task     |      ❌     |
|        on        |     sendMessage    |  projectId  |   message   |      ❌     |
|        on        |   addUserToProject |  projectId  |  userMail   |      ❌     |


