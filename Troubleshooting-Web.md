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
Même si la redirection des pages n'a pas le comportement attendu, aucune erreur n'a été identifiée. Par acquis de conscience, nous allons simplement vérifier que `www.woodytoys.lab' et `blog.woodytoys.lab` pointent correctement vers la même machine en utilisant la commande `dig` depuis le poste `direction` : 

![WEB1 COL07](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col07.png)

Nous observons effectivement que le nom de machine `blog` pointe vers `www`, et correspondent donc tous les deux à `192.168.0.4`. Nous pouvons désormais nous focaliser sur la machine `www`.

### Diagnostic de `www`
Bien que nous avons déjà validé que le serveur renvoie des réponses HTTP valides, il peut tout de même être intéressant d'exécuter les programmes `ps` et `netstat`. Voici les résultats affichés : 

![WEB1 COL01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col01.png)

![WEB1 COL02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col02.png)

Ces deux commandes permettent de valider que plusieurs processus sont en train de tourner sur la machine, mais également d'indiquer qu'Apache est à l'écoute sur deux ports : 80 et 8000.

### Retour au client
Maintenant que nous disposons de l'information que le port 8000 est également réservé au logiciel Apache, nous pouvons retourner du côté du client afin d'observer le résultat d'une requête dirigée vers celui-ci, en exécutant les commandes `links http://www.woodytoys.lab:8000` et `links http://blog.woodytoys.lab:8000`.

![WEB1 COL03](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col03.png)

Le résultat est identique dans les deux cas. C'est bien la page HTML du blog qui est affiché même si l'on demande `www`.

### Diagnostic d'Apache
Puisque les deux pages web sont visiblement disponibles, mais qu'elles ne sont pas envoyées dans les bonnes situations, il est nécessaire de collecter plus d'informations sur le comportement d'Apache. Pour cela, nous exécutons dans un premier temps la commande `apache2ctl -S`, qui nous retourne ce résultat : 

![WEB1 COL04](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col04.png)

Il est dès lors assez évident de remarquer que deux hôtes virtuels sont définis, mais que, contrairement à ce qui serait attendu, `http://blog.woodytoys.lab` est uniquement à l'écoute du port 8000. Cela confirme les doutes levés par l'incohérence des requêtes du client vers ce port.

Maintenant que nous savons que le problème se situe au niveau de la configuration des `VirtualHosts`, nous pouvons afficher les fichiers concernés grâce au programme `cat`. Ces derniers se trouvent dans le répertoire `/etc/apache2/sites-available/`.

![WEB1 COL05](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col05.png)

![WEB1 COL06](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_web/web1_col06.png)

## Description du problème
Apache était correctement configuré pour écouter sur deux ports (80 et 8000), mais les `VirtualHosts` n'écoutaient chacun que sur un seul port. De ce fait, lorsqu'on s'adresse à `http://blog.woodytoys.lab:80`, il n'y a aucun site à renvoyer concernant ce nom sur ce port. Apache renvoie donc `www`, le site par défaut, qui est également le seul à écouter sur le port 80. Idem lorsqu'on demande `http://blog.woodytoys.lab:8000`, Apache ne trouve pas de site correspondant à ce nom, mais ce port dispose tout de même d'un `VirtualHost`, qui est renvoyé par défaut.

## Proposition de solution
Pour régler ce dysfonctionnement, il est nécessaire au minimum de modifier l'hôte virtuel `blog.woodytoys.lab` en changeant sa balise ouvrante en `<VirtualHost *:80>`. Néanmoins, étant donné qu'Apache est destiné à écouter sur deux ports dans cette configuration, le port 8000 a été rajouté également sur les deux fichiers de configuration d'hôtes virtuels. Les deux balises ouvrantes sont donc maintenant sous ce format : `<VirtualHost *:80 *:8000>`.

Ces modifications ont pour objectif de rendre les deux sites disponibles sur les deux ports. Ainsi, Apache ne devra plus envoyer le site par défaut car il dispose des deux pages sur chaque port. Il pourra donc envoyer la page la plus pertinente en fonction du nom de domaine demandé.

Après avoir relancé le serveur web avec `apache2ctl restart`, on peut constater que la page `www` est désormais disponible via `http://www.woodytoys.lab` et la page `blog' via `http://blog.woodytoys.lab`, et ce, sur les deux ports.

# Situation 2
## Identification du problème
> "L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment.  Le serveur gère toujours deux sites : le site `www.woodytoys.lab` et le site `blog.woodytoys.lab`.  
>
> Aujourd'hui, le site `http://www.woodytoys.lab` refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via `http://www.woodytoys.lab/index.html`.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.
>
> Pouvez-vous résoudre ce problème ? "

## Collecte des symptomes
## Description du problème
## Proposition de solution
