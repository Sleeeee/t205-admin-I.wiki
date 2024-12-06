- Auteur : STAS Justin - 2TM1
- Date : 05/12/2024

# Situation 1
## Identification du problème
> "L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site `www.woodytoys.lab` et le site `blog.woodytoys.lab`.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même! . Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?"

Pour valider ce dysfonctionnement, utilisons le navigateur Links depuis la machine `directeur`. Les commandes exécutées sont consécutivement `links http://www.woodytoys.lab` et `links http://blog.woodytoys.lab`.

![WEB1 ID01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_id01.png)

![WEB1 ID02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_id02.png)

En effet, nous observons que peu importe le nom demandé, c'est la même page web qui est réceptionnée.

## Collecte des symptomes
### Résolution DNS depuis le client
Même si la redirection des pages n'a pas le comportement attendu, aucune erreur n'a été identifiée. Par acquis de conscience, nous allons simplement vérifier que `www.woodytoys.lab` et `blog.woodytoys.lab` pointent correctement vers la même machine en utilisant la commande `dig` depuis le poste `direction` : 

![WEB1 COL07](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col07.png)

Nous observons effectivement que le nom de machine `blog` pointe vers `www`, et correspondent donc tous les deux à `192.168.0.4`. Nous pouvons désormais nous focaliser sur la machine `www`.

### Diagnostic de `www`, partie 1
Bien que nous avons déjà validé que le serveur renvoie des réponses HTTP valides, il peut tout de même être intéressant d'exécuter les programmes `ps` et `netstat`. Voici les résultats affichés : 

![WEB1 COL01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col01.png)

![WEB1 COL02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col02.png)

Ces deux commandes permettent de valider que plusieurs processus Apache sont en train de tourner sur la machine, mais également d'indiquer que le programme est à l'écoute sur deux ports TCP : 80 et 8000.

### Retour au client
Maintenant que nous disposons de l'information que le port 8000 est également réservé au logiciel Apache, nous pouvons retourner du côté du client afin d'observer le résultat d'une requête dirigée vers celui-ci, en exécutant les commandes `links http://www.woodytoys.lab:8000` et `links http://blog.woodytoys.lab:8000`.

![WEB1 COL03](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col03.png)

Le résultat est identique dans les deux cas. C'est bien la page HTML de `blog` qui est affiché même si l'on demande `www`.

### Diagnostic de `www`, partie 2
Puisque les deux pages web sont visiblement disponibles, mais qu'elles ne sont pas envoyées dans les bonnes situations, il est nécessaire de collecter plus d'informations sur le comportement d'Apache. Pour cela, nous exécutons dans un premier temps la commande `apache2ctl -S`, qui nous retourne ce résultat : 

![WEB1 COL04](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col04.png)

Il est dès lors assez évident de remarquer que deux hôtes virtuels sont définis, mais que, contrairement à ce qui serait attendu, `http://blog.woodytoys.lab` est uniquement à l'écoute du port 8000. Cela confirme les doutes levés par l'incohérence des requêtes du client vers ce port.

Maintenant que nous savons que le problème se situe au niveau de la configuration des `VirtualHosts`, nous pouvons afficher les fichiers concernés grâce au programme `cat`. Ces derniers se trouvent dans le répertoire `/etc/apache2/sites-available/`.

![WEB1 COL05](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col05.png)

![WEB1 COL06](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col06.png)

## Description du problème
Apache était correctement configuré pour écouter sur deux ports (80 et 8000), mais les `VirtualHosts` n'écoutaient chacun que sur un seul port. De ce fait, lorsqu'on s'adresse à `http://blog.woodytoys.lab:80`, il n'y a aucun site à renvoyer concernant ce nom sur ce port. Apache renvoie donc `www`, le site par défaut, qui est également le seul à écouter sur le port 80. Idem lorsqu'on demande `http://blog.woodytoys.lab:8000`, Apache ne trouve pas de site correspondant à ce nom, mais ce port dispose tout de même d'un hôte virtuel `www`, qui est renvoyé par défaut.

## Proposition de solution
Pour régler ce dysfonctionnement, il est nécessaire au minimum de modifier l'hôte virtuel `blog.woodytoys.lab` en changeant sa balise ouvrante en `<VirtualHost *:80>`. Néanmoins, étant donné qu'Apache est destiné à écouter sur deux ports dans cette configuration, le port 8000 a été rajouté également sur les deux fichiers de configuration d'hôtes virtuels. Les deux balises ouvrantes sont donc maintenant sous ce format : `<VirtualHost *:80 *:8000>`.

Ces modifications ont pour objectif de rendre les deux sites disponibles sur les deux ports. Ainsi, Apache ne devra plus envoyer le site par défaut car il dispose des deux pages sur chaque port. Il pourra donc envoyer la page la plus pertinente en fonction du nom de domaine demandé.

Après avoir relancé le serveur web avec `apache2ctl restart`, on peut constater que la page `www` est désormais disponible via `http://www.woodytoys.lab` et la page `blog` via `http://blog.woodytoys.lab`, et ce, sur les deux ports.

# Situation 2
## Identification du problème
> "L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site `www.woodytoys.lab` et le site `blog.woodytoys.lab`.  
>
> Aujourd'hui, le site `http://www.woodytoys.lab` refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via `http://www.woodytoys.lab/index.html`.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.
>
> Pouvez-vous résoudre ce problème ? "

Pour reproduire l'incident, nous exécutons la commande `links http://www.woodytoys.lab` : 

![WEB2 ID01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_id01.png)

Nous observons effectivement la réception d'une erreur 404 indiquant que la ressource n'a pas été trouvée. La prochaine étape est de confirmer la bonne réception d'une page web en exécutant `links http://www.woodytoys.lab/index.html` : 

![WEB2 ID03](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_id03.png)

Le résultat récupéré correspond effectivement à ce à quoi nous nous attendions. Vérifions maintenant le comportement des réponses récupérées lors des requêtes de `http://blog.woodytoys.lab` et `http://blog.woodytoys.lab/index.html` : 

![WEB2 ID02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_id02.png)

Le résultat est le même dans les deux cas, il s'agit effectivement de la page du blog. Le dysfonctionnement ne concerne donc à priori que les requêtes adressées à `www.woodytoys.lab`.

## Collecte des symptomes
Puisque nous sommes certains que le problème vient du résultat renvoyé par le serveur, nous n'allons pas nous focaliser sur les interactions au niveau du réseau, mais plutôt sur le comportement du serveur `www`.

### Diagnostic de `www`
Pour débuter, il est toujours intéressant d'employer les programmes `netstat` et `ps` afin de s'assurer que les processus Apache soient bien en train de tourner et d'écouter sur le port TCP 80 (et éventuellement d'autres ports). Voici les résultats reçus : 

![WEB2 COL01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_col01.png)

Il n'y a à priori aucune incohérence ici, il a à juste titre plusieurs processus Apache, qui écoutent correctement les requêtes destinées au port TCP 80.

Étant donné qu'aucun problème n'est à déclarer du côté de `http://blog.woodytoys.lab`, nous allons chercher un problème lié à l'hôte virtuel `www.woodytoys.lab`. Commençons d'abord par s'assurer qu'il existe effectivement plusieurs `VirtualHosts` existants dans `/etc/apache2/sites-available` et que des liens symboliques sont correctement répertoriés dans `/etc/apache2/sites-enabled` : 

![WEB2 COL02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_col02.png)

On remarque que, pour respectivement `www.woodytoys.lab` et `blog.woodytoys.lab`, non seulement des hôtes sont configurés, mais ils sont également activés. Notons ici que bien qu'ils soient configurés, cela ne veut pas dire qu'ils sont corrects.

Le problème initial concernait la page `index.html` de l'hôte virtuel `www.woodytoys.lab` et son incapacité à être chargée par défaut. Nous allons donc afficher la configuration du `VirtualHost` en portant notre attention sur des directives concernant des chemins permettant de localiser les ressources distribuées.

![WEB2 COL03](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_col03.png)

L'instruction `DocumentRoot` nous indique que le dossier racine de l'hôte virtuel se situe en `/var/www/html/www/`, et `DirectoryIndex` précise que le document à charger par défaut se nomme `home.html`. 

Pour confirmer nos doutes, listons le contenu du répertoire `/var/www/html/www/` : 

![WEB2 COL04](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web2_col04.png)

Nous observons que le dossier ne contient qu'un seul fichier visible : `index.html`. C'est le contenu de ce dernier qui devrait être renvoyé par défaut lors d'une requête HTTP.

## Description du problème
L'erreur à l'origine du problème se trouvait dans la configuration de l'hôte virtuel `www.woodytoys.lab`. En effet, lorsqu'on lui envoie une requête HTTP, il essaye de renvoyer un fichier se trouvant en `/var/www/html/www/home.html`. Cependant, aucun fichier ne correspond à ce chemin, et le serveur ne peut pas trouver de ressource correspondante, ce qui résulte en une erreur 404.

## Proposition de solution
Pour résoudre le problème, on peut modifier la configuration du fichier `/etc/apache2/sites-available/www-woodytoys-lab`, en remplaçant la valeur de l'instruction `DirectoryIndex` par `index.html`.

Cette directive sert à rectifier le nom de la ressource recherchée par défaut en un nom de fichier existant, et ainsi d'éviter l'erreur 404 renvoyée lorsqu'on s'adresse au nom de domaine sans spécifier la ressource dans la requête.

Après un redémarrage du programme avec `apache2ctl restart`, nous pouvons à présent récupérer la page web `index.html` avec la commande `links http://www.woodytoys.lab` conformément à nos attentes initiales.
