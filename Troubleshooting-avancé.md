## Identification du problème
> "Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie `http://www` dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?"

Tentons de recréer la situation. Pour celà, nous tentons d'accéder à la page web comme à l'habitude du directeur sur sa machine avec la commande `links http://www` : 

![AV ID01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_id01.png)

Nous pouvons voir que la page web n'est pas disponible, car le navigateur web `links` n'arrive pas à trouver un correspondant pour le nom `www.`. En tant qu'administrateur, nous savons que lorsque le directeur emploie cette commande, il veut en réalité accéder au serveur web de l'entreprise, qui est `www.woodytoys.lab`. Essayons à présent de faire une requête HTTP vers ce nom exact : 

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

![AV COL04](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col04.png)

Nous observons ici que l'adresse correspondant à ce nom est `192.168.0.7`, ce qui n'est pas l'adresse IP attendue pour le serveur web. Cette information nous est très utile, car elle nous indique non seulement que le résolveur a réussi à rediriger la requête vers le serveur `soa`, mais également que c'est certainement ce dernier qui comporte l'erreur.

### Diagnostic de la machine `soa`
Les premières commandes à effectuer pour valider le bon fonctionnement d'un serveur sont `ps -A` et `netstat -lnptu`. Voici leur résultat : 

![AV COL05](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col05.png)

Nous pouvons confirmer que le processus `named` est effectivement actif, et qu'il écoute à juste titre sur son interface du réseau interne `192.168.0.3`, en provenance de n'importe quelle adresse distante, sur le port 53, standardisé pour le protocole DNS.

Il peut maintenant être judicieux de valider la syntaxe de la configuration du logiciel `named`. Employons à cet usage les utilitaires `named-checkconf` et `named-checkzone` : 

![AV COL06](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col06.png)

La première commande n'a rien retourné (comprendre: n'a pas retourné d'erreur), et la seconde confirme que le fichier de zone `woodytoys.lab`, correspondant à un numéro de série indiquant la date du 19/12/2024, est correctement rédigé. Cela ne confirme cependant pas que les instructions configurées ne sont pas erronées.

Observons maintenant le fichier de zone, situé en `/etc/bind/woodytoys.lab`, en portant notre attention sur l'adressage de la machine `www` : 

![AV COL07](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_col07.png)

Nous remarquons que comme vérifié par le programme `dig`, le nom `www.woodytoys.lab` est assigné à l'adresse IP `192.168.0.7`.

Il est également observable que les postes clients `direction` et `atelier` sont tous les deux sujets au DNS dynamique. Malheureusement, il semblerait que l'adresse du poste de direction indiquée (`192.168.0.12`) ne corresponde pas à la réelle IP de la machine, qui est en réalité `192.168.0.10`. Nous nous tournerons vers cette incohérence dans un second temps.

## Description du problème - 1
Le nom de machine `www.woodytoys.lab`, d'habitude assigné à l'adresse `192.168.0.4`, s'est vu attribuer une adresse IP erronée. Il est donc évident que le directeur ne puisse pas joindre le serveur web, car ses requêtes sont dirigées vers une machine inexistante.

## Proposition de solution - 1
Pour réparer ce problème, nous devons modifier le fichier de zone `/etc/bind/woodytoys.lab`, et modifier l'adresse de `www` pour qu'elle devienne `192.168.0.4`. Après avoir redémarré `named` et vidé la cache du résolveur grâce à `rndc flush`, la résolution du nom du serveur web est maintenant rétablie : 

![AV PROP01](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_prop01.png)

Réessayons maintenant de récupérer la page web du serveur de l'entreprise en utilisant la commande `links http://www.woodytoys.lab` : 

![AV ID11](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_avance/images/av_id11.png)

Nous observons ici un second problème, car le serveur web refuse la connexion avec le poste du directeur (dont l'adresse est toujours `192.168.0.10`).

## Collecte des symptômes - 2