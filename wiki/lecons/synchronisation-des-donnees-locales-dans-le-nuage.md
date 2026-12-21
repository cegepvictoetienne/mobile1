# Synchronisation des données locales dans le nuage

## Approches possibles pour la synchronisation

Si votre application mobile utilise une base de données locale, il faut prévoir un mécanisme pour que les données soient reproduites dans l'infonuagique afin de limiter les risques de pertes en cas de problème ou lors d'un changement d'appareil mobile.

Selon les besoins de votre application et vos aptitudes en programmation, vous pouvez opter pour différentes approches.

### Copie du fichier SQLite

Dans sa forme la plus simple, la synchronisation peut consister à copier le fichier SQLite sur un serveur distant.

Ceci assure qu'en cas de problème local, les données pourront être retrouvées à partir d'un serveur distant.

Par contre, SQLite n'est pas conçu pour un accès à distance alors cette solution ne sert que pour la sauvegarde des données.

### Synchronisation dans un sens

Une solution plus flexible consiste à [créer une base de données sur un serveur distant – par exemple une base de données MySQL – puis à y recopier les modifications en appelant un service Web](synchronisation-des-donnees-locales-dans-le-nuage.md#service-web-pour-synchroniser-les-donnees).

De cette façon, les données pourront être accessibles à distance.

Avec cette approche, l'unique source de vérité pour les données est la base de données locale. Si des modifications sont faites à distance, elle seront écrasées lors de la prochaine synchronisation.

### Synchronisation dans deux sens

La synchronisation dans les deux sens est une solution encore plus intéressante mais également plus complexe à mettre en oeuvre.

Les concepts pour développer une telle synchronisation sont exposées dans la fiche « [Synchronisation dans les deux sens](synchronisation-des-donnees-locales-dans-le-nuage.md#synchronisation-dans-les-deux-sens) ».

### Outils spécialisés

Il existe des outils spécialisés qui se chargent de toute la poutine pour synchroniser une base de données locale dans le nuage.

Avec SwiftData, [la synchronisation dans iCloud est relativement facile à mettre en place](synchronisation-des-donnees-locales-dans-le-nuage.md#synchroniser-les-donnees-dans-icloud-avec-swiftdata).

Voici quelques autres outils qui sont généralement efficaces. Cependant, pour la plupart, la version gratuite offre une quantité de données limitée.

L'outil privilégié dans le monde Apple avant la venue de SwiftData était CloudKit : [https://developer.apple.com/icloud/cloudkit](https://developer.apple.com/icloud/cloudkit/).

Au moment d'écrire ces lignes, la version gratuite de CloudKit permettait 10Go de stockage pour les ressources (**assets**), 100Mo pour les bases de données, 2Go de transfert et 40 requêtes/seconde.

Parse est un autre outil intéressant : [https://parseplatform.org](https://parseplatform.org/).

Au moment d'écrire ces lignes, la version gratuite de Parse permettait 1 000 000 requêtes et 1 000 000 modifications par mois ainsi qu'un espace de stockage de 1Go.

??? info "Pour plus d'information"

    « Determining If CloudKit Is Right for Your App ». Apple. <https://developer.apple.com/documentation/cloudkit/determining_if_cloudkit_is_right_for_your_app>

    « Data Synchronization ». objc. <https://www.objc.io/issues/10-syncing-data/data-synchronization/>

    « A Guide to CloudKit: How to Sync User Data Across iOS Devices ». Toptal. <https://www.toptal.com/ios/sync-data-across-devices-with-cloudkit>

## Service Web pour synchroniser les données

Je vous démontre ici comment écrire un service Web en Python, avec [Flask](https://flask.palletsprojects.com/), qui interagit avec une base de données MySQL afin de recopier des données locales dans une base de données distante.

Ce service peut être utilisé avec une application mobile pour iOS ou pour Android de même qu'avec tout autre type d'application qui utilise des données locales.

### Synchronisation vs enregistrement au fur et à mesure dans la base de données distante

Quand on travaille avec une base de données locale et une base de données distante, il faut distinguer deux figures de cas :

- les modifications sont effectuées sur la base de données locale et sur la base de données distante au fur et à mesure
- les modifications sont effectuées seulement sur la base de données locales puis, à un moment précis, les données locales sont synchronisées avec les données distantes.

Ces deux figures de cas sont complémentaires.

En temps normal, l'application utilisera la première approche : chacune des opérations sera effectuée avec la base de données locales ET avec la base de données distante.

Mais dans le cas où l'application roule alors qu'elle n'a pas accès à Internet, seules les données locales pourront être modifiées.

C'est là qu'entre en jeu la synchronisation. Elle permet de comparer les données locales et les données distantes afin d'effectuer les opérations d'ajout, de modification et de suppression qui n'ont pas encore été effectuées sur les données distantes.

Ici, je vous montre comment développer un service Web qui permettra d'effectuer cette synchronisation.

### Serveurs de développement

Pour effectuer la copie des données locales, il faut que l'application mobile ait accès à un service Web qui interagira avec la base de données distante.

Pendant la phase de développement de votre application, le service Web peut tourner localement. Vous aurez besoin d'un serveur HTTP et d'un serveur de bases de données.

Ces serveurs peuvent être installés sur votre ordinateur à l'aide des [services Docker du cours](../complements/docker-services.md).

Quand vous aurez terminé le développement et la phase de tests de votre service Web, vous pourrez le mettre en ligne chez un hébergeur, comme vous le feriez pour un site Web.

### Structure des informations envoyées au service Web puis retournées par le service Web

Le format JSON est très utilisé pour échanger des données entre applications.

L'application mobile doit fournir au service Web une représentation JSON des données à synchroniser.

De son côté, le service Web recevra ces données et il s'en servira dans son traitement.

Il remplira un dictionnaire avec les informations qu'il souhaite fournir en retour à l'application mobile.

À la fin du traitement, le service convertira ce dictionnaire au format JSON à l'aide de `jsonify()`. C'est le `return` de la fonction qui déterminera la valeur de retour du service Web.

L'application mobile pourra lire l'information retournée et réagir en conséquence.

```python title="app/app.py"
...
app.json.ensure_ascii = False   # conserve les caractères accentués


@app.route("/synchro-clients", methods=["POST"])
def synchro_clients():
    retour = {"erreurs": [], ...}

    # Retrouve les données envoyées par l'application mobile.
    # Avec silent=True, on obtient None si les données sont absentes ou si le JSON n'est pas valide.
    donnees = request.get_json(silent=True)

    if donnees is None:
        retour["erreurs"].append({"code": 5, "message": "Aucune donnée locale à synchroniser n'a été reçue."})
    else:
        ...

    # Retourne les informations à l'application mobile.
    return jsonify(retour)
```

### Sécurité et autorisations

Tout service Web qui manipule des données doit se soucier des problèmes de sécurité.

Entre autres, il faut mettre en place un mécanisme d'authentification auprès du service Web qui assurera que seules les applications autorisées peuvent faire appel au service Web.

Les concepts de l'authentifications auprès d'un service Web sont expliqués dans la fiche « [L'authentification auprès du service Web](consommer-un-service-web-avec-swiftui.md#lauthentification-aupres-du-service-web) ».

### Branchement à la base de données

Le service Web doit réussir à se brancher à la base de données.

En cas d'erreur, il se chargera d'initialiser un élément du dictionnaire afin de laisser savoir qu'il y a eu un problème.

Important : les informations d'authentification pour la BD ne doivent pas être inscrites dans le code du service Web ni être ajoutées à Git.

Je vous propose de les placer dans le fichier `.env` des [services Docker du cours](../complements/docker-services.md). Le fichier `docker-compose.yml` les transmet au service Web sous forme de variables d'environnement (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` et `DB_PASSWORD`).

```text title=".env (ne doit pas être ajouté à Git)"
MYSQL_DATABASE=mabd
MYSQL_USER=usagerbd
MYSQL_PASSWORD=motdepasseenclair
```

```python title="app/app.py"
import os

import pymysql
...


def get_connection():
    return pymysql.connect(
        host=os.environ["DB_HOST"],
        port=int(os.environ.get("DB_PORT", 3306)),
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        database=os.environ["DB_NAME"],
        charset="utf8mb4",
        cursorclass=pymysql.cursors.DictCursor,   # chaque enregistrement sera un dictionnaire
        autocommit=True,
    )


@app.route("/synchro-clients", methods=["POST"])
def synchro_clients():
    ...
    # Branchement à la base de données.
    try:
        conn = get_connection()
    except pymysql.MySQLError:
        retour["erreurs"].append({"code": 2, "message": "Échec lors de la connexion à la base de données."})
        return jsonify(retour)

    with conn:   # la connexion sera fermée automatiquement à la fin du bloc
        ...
```

### Comparer les enregistrements des BD locale et distante

Il faut distinguer trois figures de cas :

- ajout : l'enregistrement n'est pas encore dans la BD distante. Il est seulement dans la BD locale.
- modification : l'enregistrement est dans la BD distante mais ses données sont différentes de celles de la BD locale.
- suppression : l'enregistrement est encore dans la BD distante alors qu'il a été supprimé de la BD locale.

À première vue, on pourrait utiliser l'identifiant d'un enregistrement pour comparer sa présence dans la BD locale et dans la BD distante.

Le problème, c'est qu'en cas d'ajout, il faudrait forcer l'identifiant afin d'assurer que les deux bases de données puissent demeurer synchronisées. Ceci empêcherait la synchronisation à partir de plusieurs applications différentes puisque chacune pourrait faire un ajout local avec le même identifiant.

#### UUID ou ULID

Pour permettre la synchronisation à partir de plusieurs sources, il est possible d'utiliser un [identifiant unique universel](le-modele.md#generer-un-identifiant-unique) (**Universally unique identifier**, UUID) comme valeur de base pour la synchronisation.

L'utilisation d'un [ULID](le-modele.md#generer-un-identifiant-unique) (**Universally Unique Lexicographically sortable IDentifier**) est également possible.

Ici, le UUID a été utilisé.

Le UUID est une chaîne hexadécimale au format aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee.

Il faut donc ajouter un champ à chacune des tables et s'assurer de le remplir adéquatement.

Plusieurs langages et SGBD permettent de générer un UUID par programmation :

- Swift : [UUID().uuidString](https://developer.apple.com/documentation/foundation/uuid/1779712-uuidstring)
- Kotlin :  [UUID.randomUUID()](https://www.uuidgenerator.net/dev-corner/kotlin)
- MySQL : [UUID()](https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html#function_uuid)

Pour remplir manuellement ce champ dans une base de données existante, je vous propose trois techniques simples.

##### Terminal

Il est très simple de générer un UUID dans le Terminal macOS à l'aide de la commande [uuidgen](https://man7.org/linux/man-pages/man1/uuidgen.1.html).

```text title="Terminal"
uuidgen
```

##### Site Web générateur de UUID

Vous pouvez également travailler à partir d'un site générateur de UUID, par exemple [https://www.uuidgenerator.net](https://www.uuidgenerator.net/).

##### Avec MySQL

Ouvrez un éditeur MySQL, par exemple phpMyAdmin, puis exécutez la requête :

```sql title="MySQL"
SELECT UUID();
```

### Une bonne base pour votre service Web

Je vous propose ici une première version du service Web que vous pouvez adapter pour vos besoins.

Cette version est perfectible et se veut un simple départ pour éviter de tout construire à partir de zéro.

```python title="app/app.py"
"""
Synchronisation à sens unique des données locales vers MySQL.

L'application qui consomme ce service Web doit fournir des données par POST au format :
[
    {"uuid": "...", "prenom": "...", "nomfamille": "..."},
    {"uuid": "...", "prenom": "...", "nomfamille": "..."}
]

Le service retourne une chaîne JSON au format :
{
    "erreurs" : [
        {"code" : 99, "message" : "..."},
        {"code" : 99, "uuid" : "...", "message" : "..."}
    ],
    "ajouts" : ["UUID1", "UUID2", ...],
    "modifications" : ["UUID3", "UUID4", ...],
    "suppressions" : ["UUID5", "UUID6", ...],
    "jwt" : "..."
}

Les codes d'erreurs sont décrits dans le dictionnaire MESSAGES_ERREUR.

Adapté en Python à partir du service Web PHP de Christiane Lagacé <christianelagace.com>
"""
import logging
import os
from pathlib import Path

import pymysql
from flask import Flask, jsonify, request

ERREUR_ACCES_REFUSE = 1
ERREUR_CONNEXION = 2
ERREUR_VERIFIER_AUTHENTIFICATION = 3
ERREUR_INFORMATIONS_AUTHENTIFICATION = 4
ERREUR_POST = 5
ERREUR_SYNCHRO_AJOUT = 6
ERREUR_SYNCHRO_SUPPRESSION = 7
ERREUR_AJOUT = 8
ERREUR_MISE_A_JOUR = 9
ERREUR_SUPPRESSION = 10

MESSAGES_ERREUR = {
    ERREUR_ACCES_REFUSE: "Accès refusé.",
    ERREUR_CONNEXION: "Échec lors de la connexion à la base de données.",
    ERREUR_VERIFIER_AUTHENTIFICATION: "Un problème empêche de vérifier les informations d'authentification.",
    ERREUR_INFORMATIONS_AUTHENTIFICATION: "Les informations d'authentification ne sont pas valides ou le jeton est expiré.",
    ERREUR_POST: "Aucune donnée locale à synchroniser n'a été reçue.",
    ERREUR_SYNCHRO_AJOUT: "Il n'est pas possible de synchroniser les ajouts et les modifications.",
    ERREUR_SYNCHRO_SUPPRESSION: "Il n'est pas possible de vérifier s'il y a des enregistrements à supprimer dans la base de données distante.",
    ERREUR_AJOUT: "L'ajout d'un enregistrement a échoué.",
    ERREUR_MISE_A_JOUR: "La mise à jour d'un enregistrement a échoué.",
    ERREUR_SUPPRESSION: "La suppression d'un enregistrement a échoué.",
}

app = Flask(__name__)
app.json.ensure_ascii = False   # conserve les caractères accentués
app.json.sort_keys = False      # conserve l'ordre des clés

# Fichier journal (log)
# *****************************************************************
FICHIER_JOURNAL = Path(__file__).parent / "log" / "monservice.log"
FICHIER_JOURNAL.parent.mkdir(exist_ok=True)
journal = logging.FileHandler(FICHIER_JOURNAL, encoding="utf-8")
journal.setFormatter(logging.Formatter("%(asctime)s - %(levelname)s: %(message)s"))
app.logger.addHandler(journal)
app.logger.setLevel(logging.INFO)


def get_connection():
    """Ouvre une connexion à la base de données."""
    return pymysql.connect(
        host=os.environ["DB_HOST"],
        port=int(os.environ.get("DB_PORT", 3306)),
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
        database=os.environ["DB_NAME"],
        charset="utf8mb4",
        cursorclass=pymysql.cursors.DictCursor,
        autocommit=True,   # sans quoi il faudrait appeler conn.commit() après chaque modification
    )


@app.route("/synchro-clients", methods=["POST"])
def synchro_clients():
    retour = {
        "erreurs": [],
        "ajouts": [],
        "modifications": [],
        "suppressions": [],
        "jwt": "",
    }

    # Branchement à la base de données
    # *****************************************************************
    try:
        conn = get_connection()
    except pymysql.MySQLError as e:
        ajouter_erreur(retour, ERREUR_CONNEXION, e)
        return jsonify(retour)

    with conn:   # la connexion sera fermée automatiquement à la fin du bloc

        # Récupération des données envoyées par l'application mobile
        # *****************************************************************
        # Avec silent=True, on obtient None si les données sont absentes ou si le JSON n'est pas valide.
        clients_sqlite = request.get_json(silent=True)   # liste des clients dans la BD SQLite

        if not isinstance(clients_sqlite, list):
            ajouter_erreur(retour, ERREUR_POST)
            return jsonify(retour)

        # app.logger.info("Données reçues : %s", clients_sqlite)

        # Vérification des droits
        # *****************************************************************
        # ...
        retour["jwt"] = "..."

        supprimer_clients_absents(conn, clients_sqlite, retour)
        ajouter_ou_modifier_clients(conn, clients_sqlite, retour)

    # app.logger.info("Informations retournées : %s", retour)

    # Retour des informations à l'application mobile
    # *****************************************************************
    return jsonify(retour)


def supprimer_clients_absents(conn, clients_sqlite, retour):
    """Supprime de la BD distante les clients qui ne sont plus dans la BD locale."""
    uuids_sqlite = {client["uuid"] for client in clients_sqlite}

    try:
        with conn.cursor() as cur:
            cur.execute("SELECT uuid, nomfamille, prenom FROM clients")
            clients_distants = cur.fetchall()
    except pymysql.MySQLError as e:
        ajouter_erreur(retour, ERREUR_SYNCHRO_SUPPRESSION, e)
        return

    for client in clients_distants:
        # L'enregistrement n'est pas dans SQLite : on le supprime.
        if client["uuid"] not in uuids_sqlite:
            if suppression_client(conn, client, retour):
                retour["suppressions"].append(client["uuid"])


def ajouter_ou_modifier_clients(conn, clients_sqlite, retour):
    """Ajoute ou met à jour, dans la BD distante, les clients de la BD locale."""
    for client in clients_sqlite:
        try:
            with conn.cursor() as cur:
                cur.execute("SELECT prenom, nomfamille FROM clients WHERE uuid = %s", (client["uuid"],))
                client_distant = cur.fetchone()   # None si l'enregistrement n'existe pas
        except pymysql.MySQLError as e:
            ajouter_erreur(retour, ERREUR_SYNCHRO_AJOUT, e, client)
            continue

        if client_distant is None:
            # L'enregistrement n'existait pas : on l'ajoute.
            if ajout_client(conn, client, retour):
                retour["ajouts"].append(client["uuid"])
        elif (client_distant["prenom"] != client["prenom"]
              or client_distant["nomfamille"] != client["nomfamille"]):
            # L'enregistrement est différent : on fait la mise à jour.
            if mise_a_jour_client(conn, client, retour):
                retour["modifications"].append(client["uuid"])


def ajout_client(conn, client, retour):
    """Ajoute un client dans la BD distante. Retourne True si l'opération a réussi."""
    requete = "INSERT INTO clients (uuid, prenom, nomfamille) VALUES (%s, %s, %s)"
    valeurs = (client["uuid"], client["prenom"], client["nomfamille"])
    return executer(conn, requete, valeurs, ERREUR_AJOUT, client, retour)


def mise_a_jour_client(conn, client, retour):
    """Met à jour un client selon son UUID. Retourne True si l'opération a réussi."""
    requete = "UPDATE clients SET prenom = %s, nomfamille = %s WHERE uuid = %s"
    valeurs = (client["prenom"], client["nomfamille"], client["uuid"])
    return executer(conn, requete, valeurs, ERREUR_MISE_A_JOUR, client, retour)


def suppression_client(conn, client, retour):
    """Supprime un client selon son UUID. Retourne True si l'opération a réussi."""
    requete = "DELETE FROM clients WHERE uuid = %s"
    return executer(conn, requete, (client["uuid"],), ERREUR_SUPPRESSION, client, retour)


def executer(conn, requete, valeurs, code_erreur, client, retour):
    """
    Exécute une requête qui modifie la BD distante.

    Les valeurs sont transmises séparément de la requête, ce qui protège contre les injections SQL.
    Retourne True si l'opération a réussi. Sinon, ajoute l'erreur aux informations retournées.
    """
    try:
        with conn.cursor() as cur:
            cur.execute(requete, valeurs)
        return True
    except pymysql.MySQLError as e:
        ajouter_erreur(retour, code_erreur, e, client)
        return False


def ajouter_erreur(retour, code, exception=None, client=None):
    """
    Ajoute une erreur aux informations retournées et l'inscrit dans le fichier journal.

    Les détails techniques (exception) sont inscrits seulement dans le journal :
    ils ne doivent pas être transmis à l'application mobile.
    """
    message = MESSAGES_ERREUR[code]
    erreur = {"code": code}
    if client is not None:
        erreur["uuid"] = client["uuid"]
    erreur["message"] = message
    retour["erreurs"].append(erreur)
    app.logger.error("%s - client: %s - %s", message, client, exception)
```

### Tester le service Web manuellement

Avant de tenter de consommer le service Web dans une application mobile, il est bon de tester son fonctionnement de façon manuelle.

La technique pour effectuer un tel test est expliquée dans la fiche « [Tester un service Web (API) manuellement avec Postman](synchronisation-des-donnees-locales-dans-le-nuage.md#tester-un-service-web-api-manuellement-avec-postman) ».

### Consommer le service Web

Une fois le service Web écrit et testé, vous êtes prêts à le consommer dans votre application.

- avec SwiftUI

??? info "Pour plus d'information"

    « How to Test and Play with Web APIs the Easy Way with Postman ». Free Code Camp. [https://www.freecodecamp.org/news/how-to-test-and-play-with-web-apis-the-easy-way-with-postman](https://www.freecodecamp.org/news/how-to-test-and-play-with-web-apis-the-easy-way-with-postman/)

    « Quickstart ». Flask. <https://flask.palletsprojects.com/en/stable/quickstart/>

    « PyMySQL Examples ». PyMySQL. <https://pymysql.readthedocs.io/en/latest/user/examples.html>

## Synchronisation dans les deux sens

Si vous avez bien compris comment développer un service Web pour effectuer une [synchronisation dans un sens](synchronisation-des-donnees-locales-dans-le-nuage.md#service-web-pour-synchroniser-les-donnees), vous êtes maintenant prêts pour l'étape suivante : la synchronisation dans deux sens.

L'avantage de cette technique, c'est que si les données sont modifiées directement en ligne ou encore si la synchronisation provient de plusieurs appareils mobiles, les données présentes dans la base de données distante seront également disponibles dans chacune des bases de données locales.

Je vous expose ici les grands principes qui permettent de développer l'algorithme qui effectuera la synchronisation.

### Caractéristiques de la base de données

Pour faciliter la synchronisation dans les deux sens, chaque table de la base de données locale et de la base de données distante doit avoir un identifiant qui n'est pas auto-incrémenté, par exemple un [UUID](le-modele.md#generer-un-identifiant-unique) ou un [ULID](le-modele.md#generer-un-identifiant-unique). Il y aura en plus un champ `date_modification`.

### Opération de synchronisation bidirectionnelle

C'est grâce aux valeurs du champ `date_modification` que le service Web saura si la modification la plus récente, donc celle qu'il faut copier, est dans la base de données locale ou dans la base de données distante.

Il devra en tout temps connaître la date et l'heure de la dernière synchronisation. Ceci pourrait être stocké par exemple dans une table de la BD distante.

Ajout/Suppression : si un enregistrement est dans la BD locale mais pas dans la distante, ou vice-versa, il vérifiera si la date de l'enregistrement est avant ou après la dernière synchronisation.

Si elle est après, il fera l'ajout dans l'autre BD.

Si elle est avant, il supprimera l'enregistrement.

Modification : si un enregistrement est dans les deux bases de données mais que les données sont différentes, il prendra l'enregistrement qui a été modifié en dernier et il copiera les valeurs dans l'autre.

Il terminera par une mise à jour de la date de dernière synchronisation.

## Tester un service Web (API) manuellement avec Postman

Avant de tester un service Web à l'aide d'une application, c'est une bonne idée de le tester manuellement.

### Service Web GET

Lorsqu'un service Web REST travaille avec le verbe GET, il est facile de le tester directement dans le navigateur.

Il suffit d'entrer l'URL dans le navigateur et de le faire suivre par les paramètres dont le service Web a besoin.

La réponse du service apparaîtra directement dans la fenêtre du navigateur.

![Réponse GET](images/ServiceWeb-ReponseGet.png)

### Service Web POST

Il est également possible de tester un service Web qui utilise le verbe POST. Il faut à ce moment installer une application spécialisée.

Cette technique permet de fournir des données dans le corps du message (**body**, **payload**) de même que dans l'en-tête (**header**).

Je vais vous faire une démonstration ici avec Postman. Vous pouvez télécharger cette application ici : <https://www.postman.com/downloads/>

Il serait possible de faire le même travail avec tout autre testeur de requêtes REST, par exemple [Bruno](https://www.usebruno.com/) ou [curl](https://curl.se/).

Notez que Postman existe également en version en ligne mais seule la version de bureau permet de faire des tests sur un serveur local.

Une fois votre compte Postman créé, cliquez sur **Create New** dans la zone **Start with something new**.

![Postman - accueil](images/Postman-Accueil.png)

Dans la fenêtre **My Workspace**, clquez sur **Create a request** dans la zone **Get Started**.

![Postman - My Workspace](images/Postman-MyWorkspace.png)

Dans la zone d'URL, choisissez **POST** puis spécifiez l'URL de votre service Web.

Sous l'URL, cliquez sur **Body** pour simuler les valeurs JSON que l'application mobile pourrait passer.

Choisissez le type **raw** puis, à droite complètement, sélectionnez **JSON**.

Entrez au format JSON les données que vous désirez envoyer dans le corps de la requête HTTP.

Si vous avez besoin d'ajouter des informations dans l'en-tête du message, par exemple un jeton JWT, cliquez sur **Headers** puis ajoutez la clé et la valeur à envoyer.

Cliquez ensuite sur **Send**.

La valeur de retour du service Web apparaît au bas de l'écran.

![Test de l'API dans Postman](images/Postman-TestAPIFactures.png)

## Synchroniser les données dans iCloud avec SwiftData

Avec un compte développeur Apple, il est possible de synchroniser la base de données locale directement dans iCloud.

En plus d'assurer que les données ne seront pas perdues en cas de problème avec l'appareil, cette technique permet de répliquer les données entre différents appareils, par exemple entre un iPhone et un iPad.

Nous n'irons pas plus loin dans cette avenue car cette technique, qui nécessite un compte payant, dépasse ce qui est couvert dans cette formation.

??? info "Pour plus d'information"

    « Syncing SwiftData with iCloud: A Step-by-Step Guide to Setting Up Cloud Sync in Your SwiftUI App ». DevFright. <https://www.devfright.com/syncing-swiftdata-with-icloud-a-step-by-step-guide-to-setting-up-cloud-sync-in-your-swiftui-app/>

    « How to sync SwiftData with iCloud ». Hacking with Swift. <https://www.hackingwithswift.com/quick-start/swiftdata/how-to-sync-swiftdata-with-icloud>
