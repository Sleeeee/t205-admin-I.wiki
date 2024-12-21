## Identification du problème
> "Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie `http://www` dans son navigateur.  Depuis peu, cela ne fonctionne plus.  
Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.  
Pourrez-vous faire en sorte que le directeur puisse à nouveau accéder à l'intranet selon ses habitudes?"

Tentons de recréer la situation. Pour celà, nous tentons d'accéder à la page web comme à l'habitude du directeur sur sa machine avec la commande `links http://www` : 

![AV ID01]()

## Collecte des symptômes - 1
### Configuration réseau du poste du directeur
Commençons par vérifier la configuration de l'interface réseau du poste `direction` en exécutant `ifconfig eth0` : 

![AV COL01]()

Nous observons que l'interface possède l'adresse `192.168.0.10`, qui correspond effectivement au réseau `192.168.0.0/24` de l'entreprise.

### Vérification de la liaison entre le poste et le serveur web
Maintenant que nous savons que la machine possède une adresse IP correcte, tentons de joindre le serveur `www.woodytoys.lab` grâce à des échos ICMP (`ping`) : 

![AV COL02]()

Cette requête démontre qu'il est impossible de joindre le serveur web par son nom de machine. Essayons maintenant de le contacter grâce à son adresse IP `192.168.0.4` : 

![AV COL03]()

Nous voyons ici que la tentative a fonctionné, et que le serveur est correctement joignable, mais qu'un problème se situe dans la résolution de nom.

### Fonctionnement du DNS

Essayons d'en apprendre plus sur le fonctionnement du système DNS grâce à l'utilitaire `dig`. Nous effectuons donc une recherche sur le nom de machine `www.woodytoys.lab` : 

![AV COL04]()

Nous observons ici que l'adresse correspondant à ce nom est `192.168.0.7`, ce qui n'est pas l'adresse IP attendue pour le serveur web. Cette information nous est très utile, car elle nous indique non seulement que le résolveur a réussi à rediriger la requête vers le serveur `soa`, mais également que c'est certainement ce dernier qui comporte l'erreur.

### Diagnostic de la machine `soa`

## Description du problème - 1

## Proposition de solution - 1

## Collecte des symptômes - 2