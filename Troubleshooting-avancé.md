## Identification du problème
> "Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie `http://www` dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?"

Tentons de recréer la situation. Pour celà, nous tentons d'accéder à la page web comme à l'habitude du directeur sur sa machine avec la commande `links http://www` : 

<a id="id01">![AV ID01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_id01.png)</a>

Nous pouvons voir que la page web n'est pas disponible, car le navigateur web `links` n'arrive pas à trouver un correspondant pour le nom `www`. En tant qu'administrateur, nous savons que lorsque le directeur emploie cette commande, il veut en réalité accéder au serveur web de l'entreprise, qui est `www.woodytoys.lab`. Essayons à présent d'envoyer une requête HTTP vers ce nom exact : 

![AV ID02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_id02.png)

Même en indiquant le nom complet du serveur web, il est impossible de récupérer la page demandée. Cela témoigne de plusieurs problèmes sous-jacents que nous allons traiter.

## Collecte des symptômes - 1
### Configuration réseau du poste du directeur
Commençons par vérifier la configuration de l'interface réseau du poste `direction` en exécutant `ifconfig eth0` : 

![AV COL01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col01.png)

Nous observons que l'interface possède l'adresse `192.168.0.10`, qui correspond effectivement au réseau `192.168.0.0/24` de l'entreprise.

### Vérification de la liaison entre le poste et le serveur web
Maintenant que nous savons que la machine possède une adresse IP correcte, tentons de joindre le serveur `www.woodytoys.lab` grâce à des échos ICMP (`ping`) : 

![AV COL02](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col02.png)

Cette requête démontre qu'il est impossible de joindre le serveur web par son nom de machine. Essayons maintenant de le contacter grâce à son adresse IP `192.168.0.4` : 

![AV COL03](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col03.png)

Nous voyons ici que la tentative a fonctionné, et que le serveur est correctement joignable, mais qu'un problème se situe dans la résolution de nom.

### Fonctionnement du DNS

Essayons d'en apprendre plus sur le fonctionnement du système DNS grâce à l'utilitaire `dig`. Nous effectuons donc une recherche sur le nom de machine `www.woodytoys.lab` : 

<a id="col04">![AV COL04](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col04.png)</a>

Nous observons ici que l'adresse correspondant à ce nom est `192.168.0.7`, ce qui n'est pas l'adresse IP attendue pour le serveur web. Cette information nous est très utile, car elle nous indique que le résolveur a probablement réussi à rediriger la requête vers le serveur `soa`. Dans ce cas, c'est certainement au niveau de dernier que l'erreur se situe.

### Diagnostic de la machine `soa`
Les premières commandes à effectuer pour valider le bon fonctionnement d'un serveur sont `ps -A` et `netstat -lnptu`. Voici leur résultat : 

![AV COL05](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col05.png)

Nous pouvons confirmer que le processus `named` est effectivement actif, et qu'il écoute à juste titre sur son interface du réseau interne `192.168.0.3`, en provenance de n'importe quelle adresse distante, sur le port 53, standardisé pour le protocole DNS.

Pour nous assurer que le Name Server `soa` a bien traité une requête en provenance du résolveur, et adressée à `www.woodytoys.lab`, nous pouvons afficher l'historique des demandes, contenu dans le fichier `/var/log/named/query.log` : 

![AV COL08](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col08.png)

Ce fichier nous permet de confirmer qu'effectivement, le résolveur (`192.168.0.2`) lui a récemment demandé un Resource Record correspondant à une adresse IPv4 ou IPv6 pour le nom `www.woodytoys.lab`. Comme nous avons vu [précédemment](#col04), l'adresse retournée n'était pas celle à laquelle nous nous attendions.

Il peut maintenant être judicieux de valider la syntaxe de la configuration du logiciel `named`, ainsi que celle du fichier de zone de l'intranet, `woodytoys.lab`. Employons à cet usage les utilitaires `named-checkconf` et `named-checkzone` : 

![AV COL06](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col06.png)

La première commande n'a rien retourné (comprendre: n'a pas retourné d'erreur), et la seconde confirme que le fichier de zone `woodytoys.lab`, correspondant à un numéro de série indiquant la date du 19/12/2024, est correctement rédigé. Cela ne confirme cependant pas que les instructions configurées ne sont pas erronées.

Observons maintenant le fichier de zone, situé en `/etc/bind/woodytoys.lab`, en portant notre attention sur l'adressage de la machine `www` : 

<a id="col07">![AV COL07](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col07.png)</a>

Nous remarquons que comme vérifié par le programme `dig`, le nom `www.woodytoys.lab` est assigné à l'adresse IP `192.168.0.7`.

## Description du problème - 1
Le nom de machine `www.woodytoys.lab`, d'habitude assigné à l'adresse `192.168.0.4`, s'est vu attribuer une adresse IP erronée. Il est donc évident que le directeur ne puisse pas joindre le serveur web, car ses requêtes sont dirigées vers une machine inexistante.

## Proposition de solution - 1
Pour réparer ce problème, nous devons modifier le fichier de zone `/etc/bind/woodytoys.lab`, et modifier l'adresse de `www` pour qu'elle devienne `192.168.0.4`. Après avoir redémarré `named` et vidé la cache du résolveur grâce à `rndc flush`, la résolution du nom du serveur web est maintenant rétablie : 

![AV PROP01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_prop01.png)

Réessayons maintenant de récupérer la page web du serveur de l'entreprise en utilisant la commande `links http://www.woodytoys.lab` : 

![AV ID11](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_id11.png)

Nous observons ici un second problème, car le serveur web refuse la connexion avec le poste du directeur (dont l'adresse est toujours `192.168.0.10`).

## Collecte des symptômes - 2
### Diagnostic du serveur web
Puisque nous parvenons à joindre la machine `www` via `ping`, mais pas par `links`, le problème se situe probablement au niveau du port 80 destiné à HTTP, ou bien à la configuration du logiciel Apache. Nous allons donc effectuer les vérifications suivantes sur `www`. Commençons tout d'abord par les vérifications usuelles en exécutant les commandes `ps -A` et `netstat -nltp` (rappel: la version d'HTTP employée ne tourne pas sur UDP) : 

![AV COL11](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col11.png)

Nous pouvons observer que plusieurs processus Apache sont en cours d'exécution, mais que le logiciel n'est à l'écoute que sur l'interface de bouclage, ce qui est inattendu. Pour identifier la source de ce dysfonctionnement, exécutons `apache2ctl -S`, permettant de nous donner un aperçu de la configuration d'Apache : 

![AV COL12](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col12.png)

En observant les configurations des hôtes virtuels, nous détectons qu'en effet, le site `www.woodytoys.lab` n'est qu'à l'écoute sur l'interface `127.0.0.1`. Les fichiers susceptibles de comporter des erreurs sont `/etc/apache2/ports.conf`, responsable des ports sur lesquels le serveur web écoute, et `/etc/apache2/sites-available/www-woodytoys-lab.conf` qui définit la configuration du `VirtualHost` : 

![AV COL14](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col14.png)

![AV COL13](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col13.png)

## Description du problème - 2
Le problème réside dans le fait qu'Apache a été configuré uniquement pour traiter les requêtes reçues sur son interface `127.0.0.1`. Puisque le logiciel serveur n'écoute pas sur l'interface de la machine connectée au réseau, une tentative de récupération du site par le biais de son adresse `192.168.0.4:80` est refusée, et il est donc impossible d'afficher la page web.

## Proposition de solution - 2
Pour résourdre le problème, nous pouvons modifier la balise ouvrante de l'hôte virtuel en `<VirtualHost *:80>`, et altérer la directive `Listen` de `ports.conf` en `Listen 80`. Ces modifications ont pour but de ne pas limiter l'écoute sur l'interface de loopback, et à permettre les requêtes sur toutes les interfaces réseau (ici uniquement 192.168.0.4). En redémarrant Apache grâce à `apache2ctl restart`, nous observons que le poste de direction arrive à récupérer la page web désirée grâce à `links http://www.woodytoys.lab` : 

<a id="prop11">![AV PROP11](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_prop11.png)</a>

Rappelons nous qu'initialement, le directeur se connecte en demandant simplement `http://www`. Lorsque nous tentons de récupérer la même page web en exécutant `links http://www`, nous obtenons le même résultat qu'[initialement](#id01).

## Collecte des symptômes - 3
### Capture du traffic réseau
Pour observer le comportement du réseau lors d'une demande visant le nom d'hôte `www.`, effectuons une [capture](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/captures/links_www.pcapng) Wireshark au niveau du résolveur lors de l'exécution de la commande `links http://www` : 

![AV COL21](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col21.png)

La trace Wireshark nous montre que le client, `192.168.0.10`, demande un A/AAAA record pour le nom `www.woodytoys.tab`. Nous remarquons que le résolveur, `192.168.0.2` se tourne immédiatement vers les Root Servers pour la résolution du nom. Ce n'est pas ce que nous souhaitons, car normalement, nous aurions espéré que le client envoie une requête pour `www.woodytoys.lab.`, et que cette demande soit transférée au Name Server de l'entreprise plutôt qu'être redirigée vers Internet.

### Diagnostic du poste `direction`
Pour améliorer l'expérience utilisateur du directeur, sa machine lui permet d'accéder aux serveurs de l'entreprise sans entrer leur FQDN, et plutôt introduire uniquement le nom de machine, et que le nom de domaine de l'entreprise soit rajouté par défaut. Cependant, la trace Wireshark nous a indiqué que le domaine `woodytoys.tab` a été incorrectement ajouté. Nous pouvons dans ce cas vérifier le comportement DNS du client en consultant le fichier `/etc/resolv.conf` : 

![AV COL22](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col22.png)

Comme attendu, le résolveur est correctement configuré, mais nous observons également les autres directives, indiquant le nom de domaine et le domaine de recherche, qui ont une valeur correspondant à `woodytoys.tab`.

## Description du problème - 3
La configuration du DNS du poste client était erronée. En effet, le domaine de recherche permet d'ajouter par défaut un domaine aux requêtes portant sur des noms de machine dont le nom de domaine n'a pas été indiqué. Dans notre cas, le domaine de recherche correspond à `woodytoys.tab`, ce qui veut dire qu'une requête portée vers `www` sera traduite en `www.woodytoys.tab`. Cette erreur implique que lorsqu'adressé au résolveur, ce nom ne sera pas redirigé vers la zone `woodytoys.lab` (et donc transféré à `soa`), mais plutôt vers la zone `.`, et donc recherché sur Internet via les Root Servers.

## Proposition de solution - 3
En modifiant les valeurs `woodytoys.tab` en `woodytoys.lab` dans le fichier `/etc/resolv.conf` du poste du directeur, on peut à présent joindre `www.woodytoys.lab` en demandant uniquement le nom de machine `www` : 

![AV PROP21](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_prop21.png)

Nous pouvons également obtenir la [page web](#prop11) du serveur de l'entreprise avec la commande `links http://www`.
