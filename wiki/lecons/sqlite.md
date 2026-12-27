# SQLite

## Qu'est-ce que SQLite ?

SQLite est un SGBD relationnel léger conçu spécifiquement pour le stockage local de données. Il ne nécessite pas l'installation d'un serveur de base de données.

SQLite fonctionne dans différents environnements, notamment Linux, Windows, macOS, Android et iOS.

### Forces et limitations

Moins puissant que d'autres SGBDR comme MySQL ou MS SQL, SQLite supporte néanmoins de nombreuses fonctionnalités :

- jointures internes et externes
- requêtes imbriquées
- transactions
- contraintes d'intégrité référentielle
- fonctions d'aggrégation
- etc.

Parmi ses limites, notons :

- ne supporte que quatre types de données : INTEGER, REAL, TEXT, BLOB (dans les faits, les types de données sont dynamiques et tout est stocké à l'interne en tant que texte), mais est-ce que c'est vraiment une limite ?
- ne supporte pas les jointures externes vers la droite (RIGHT OUTER JOIN)
- ne supporte pas les procédures et fonctions stockées
- possibilités de modification d'une table avec ALTER TABLE limitées
- gestion des droits d'accès aux données limitée aux droits conférés par le système d'exploitation au fichier de la base de données
- etc.

### Dans quels types d'applications est-ce que je peux utiliser SQLite ?

Si vous développez une **application native**, par exemple une application mobile, une application embarquée ou une application de bureau, SQLite est un choix intéressant pour stocker des données localement.

Il n'est cependant pas adapté pour les applications Web car la plupart des navigateurs ne le supportent plus depuis 2010.

### Où sont stockées les données ?

Une base de données SQLite est en fait un simple fichier dans lequel les informations sont encodées de façon particulière. Toutes les tables et leurs données sont stockées dans ce même fichier.

Les bases de données SQLite sont locales, c'est-à-dire que leurs fichiers sont enregistrés sur le poste de l'usager ou sur son appareil mobile.

Si la base de données est utilisée par une application native, son fichier sera généralement stocké au même endroit que l'application, à moins que le développeur en ait décidé autrement.

??? info "Pour plus d'information"

    « SQLite ». Wikipédia. <https://fr.wikipedia.org/wiki/SQLite>

    « Appropriate Uses For SQLite ». SQLite. <https://sqlite.org/whentouse.html>

    « SQLite Tutorial ». SQLite Tutorial. <http://www.sqlitetutorial.net/>

    « Distinctive Features Of SQLite ». SQLite. <https://www.sqlite.org/different.html>

    « Limits In SQLite ». SQLite. <https://sqlite.org/limits.html>

    « SQL Features That SQLite Does Not Implement ». SQLite. <https://www.sqlite.org/omitted.html>

## Installation de SQLite

Pour travailler avec une base de données SQLite, il n'y a aucun serveur à installer. Tout se déroule localement.

Il faut par contre que le service et les outils pour SQLite soient installés afin que le système d'exploitation sache comment interagir avec une base de données SQLite.

### Installation sous macOS

Sous Mac, SQLite est installé de base.

Pour le vérifier :

- Ouvrez le Terminal.
  - Lancez la commande `sqlite3` :

    ```text title="Terminal"
    sqlite3
    ```

    Vous obtiendrez l'invite SQLite.

    ![Ligne de commande SQLite sous Mac](images/SQLite-LigneDeCommandeSousMac-TransientInMemoryDatabase.png)

    Notez que le message « Connected to a transient in-memory database » indique qu'aucune base de données n'est ouverte alors les opérations seront effectuées en mémoire vive et seront perdues lors de la fermeture de la ligne de commande.

    Pour travailler avec une vraie base de données, il faudra soit créer une nouvelle base de données, soit ouvrir une base de données existante.

    Mais pour l'instant, nous pouvons travailler en mémoire vive pour effectuer ces vérifications.  
    
- Pour voir si SQLite fonctionne, entrez la commande suivante :

  ```sql title="Ligne de commande SQLite"
  .database
  ```

  SQLite devrait répondre qu'il est présentement branché sur une base de données nommée `main` (il s'agit de la base de données en mémoire vive).  
  
- Pour sortir de SQLite, entrez la commande suivante :

  ```sql title="Ligne de commande SQLite"
  .exit
  ```