- Auteur : STAS Justin - 2TM1
- Date : 20/11/2024

# Situation 1
## Identification du problème
Les clients n'arrivent pas à joindre des domaines sur base de leurs noms, que ce soit en interne ou sur Internet.

![DNS1 ID01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_id01.png)

## Collecte des symptômes
### Vérification de l'IP client
Voici le résultat obtenu par l'exécution de la commande `ifconfig eth0` depuis l'hôte `direction`

![DNS1 COL01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col01.png)

On remarque que l'interface `eth0` possède bien une adresse IPv4, à savoir `192.168.0.10`.

### Vérification du fonctionnement de requêtes DNS internes
Voici le résultat obtenu par l'exécution de la commande `dig @192.168.0.2 www.woodytoys.lab` depuis l'hôte `direction`.

![DNS1 COL02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col02.png)

La requête adressée au résolveur de l'entreprise ne porte pas de fruits. Prenons connaissance de la ligne 7 : `WARNING: recursion requested but not available`. Cela indique que le résolveur n'autorise pas le client à effectuer de recherche récursive, ce qui devrait pourtant fonctionner pour les machines du réseau interne.

Ensuite, il peut être intéressant de vérifier le résultat de cette même commande si on l'adresse directement au serveur de noms de la zone interne : `dig @192.168.0.3 www.woodytoys.lab`, toujours depuis l'hôte `direction`.

![DNS1 COL03](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col03.png)

Le serveur de noms renvoie ici l'adresse IPv4 correspondant à la machine demandée. Il n'y a donc à priori pas de problème à déclarer au niveau du server `soa`, et nous pouvons nous concentrer nos recherches sur le résolveur.

### Diagnostic du résolveur
Les premières analyses à effectuer sur la machine `resolver` sont les commandes `ps -A` ainsi que `netstat -lnptu`. Voici les résultats obtenus : 

![DNS1 COL04](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col04.png)

![DNS1 COL05](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col05.png)

`ps` nous indique que `named` est actif, et `netstat` qu'il écoute bien sur le port 53.

Maintenant que les vérifications rudimentaires sont effectuées, nous pouvons observer la configuration du processus se trouvant dans le fichier situé à l'emplacement `/etc/bind/named.conf`.

![DNS1 COL06](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col06.png)

En observant le fichier de configuration, et particulièrement dans le bloc `allow-recursion`, on détecte que le résolveur n'autorise la récursion que pour lui-même et le sous-réseau `192.168.1.0/24`.

## Description du problème
L'outil `dig` nous a permis de porter notre attention sur la récursion, et grâce à l'analyse du fichier `named.conf`, il est possible d'affirmer que les problèmes de connexion proviennent d'une erreur de configuration du programme `named` sur la machine `resolver`.

En effet, lorsqu'une machine du réseau interne `192.168.0.0` souhaite joindre `www.google.com` ou `www.woodytoys.lab`, elle effectue une requête DNS récursive, qui est adressée par défaut au résolveur (tel qu'annoncé par DHCP). Le processus `named`, écoutant sur le port 53 correspondant à DNS, traite la requête selon les paramètres disponibles dans son fichier de configuration. Puisque le réseau interne ne figure pas dans les adresses autorisées à effectuer des requêtes récursives, le résolveur n'effectuera pas de requête DNS supplémentaire, et ne récoltera donc pas d'adresse IPv4 correspondant au nom spécifié.

## Proposition de solution
Pour résoudre le problème, il suffit d'autoriser la récursion pour les adresses du réseau interne en ajoutant la ligne `192.168.0.0/24;` au bloc `allow-recursion` du fichier `/etc/bind/named.conf` sur la machine `resolver` (il n'est plus nécessaire que l'adresse erronée `192.168.1.0/24` y figure). Après modification, les commandes `pkill named`, `named` et `ps -A` permettent de redémarrer le processus et de s'assurer qu'il est en marche.

La connectivité est maintenant rétablie, et les clients peuvent désormais joindre des machines internes et externe via leur nom, notamment `www.google.com` et `www.woodytoys.lab`.

![DNS1 PROP01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_prop01.png)

![DNS1 PROP02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_prop02.png)

# Situation 2
## Identification du problème
Le client arrive à joindre des domaines distants, mais pas des machines de l'entreprise. Notons que lorsqu'on cherche à atteindre une machine du réseau interne, un délai notable est remarqué avant la réception du message d'erreur.

![DNS2 ID02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_id02.png)

![DNS2 ID01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_id01.png)

## Collecte des symptômes
### Capture de traces sur le réseau
Étant donné que la tentative de `ping` a pris un certain temps avant de revenir à l'hôte avec une réponse négative, il peut être intéressant de creuser au niveau de la propagation du message dans le réseau. Voici une partie de la [capture](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/captures/dns2_direction_switch.pcapng) effectuée avec `Wireshark` sur le lien entre l'hôte `direction` sur l'interface `eth0` et le switch sur l'interface `e6` lors de l'exécution de la commande `ping www.woodytoys.lab` : 

![DNS2 COL02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_col02.png)

Nous pouvons affirmer que les requêtes DNS sont correctement dirigées vers `192.168.0.2`, mais ce dernier revient vers le client avec une erreur `Server failure`, indiquant que le problème se trouve certainement du côté des serveurs impliqués dans le protocole DNS.

Une deuxième [capture](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/captures/dns2_resolver_switch.pcapng) `Wireshark` a été effectuée sur le lien entre l'interface `eth0` de la machine `resolver` et l'interface `e5` du switch, toujours en exécutant la commande `ping www.woodytoys.lab` : 

![DNS2 COL01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_col01.png)

Cette capture atteste du bon fonctionnement du résolveur : lorsqu'il reçoit la requête DNS concernant la zone woodytoys.lab, il a pour instruction de forwarder cette requête à la machine `soa` située en `192.168.0.3`. Cependant, lorsque `resolver` tente d'atteindre `soa`, il reçoit un message ICMP indiquant que le port 53 (DNS) est injoignable. Nous pouvons dès lors orienter nos recherches vers la machine `soa`.

### Diagnostic de la machine `soa`
Puisque la machine `soa` responsable de la zone `woodytoys.lab` ne répond pas aux requêtes du résolveur, il est judicieux de vérifier le bon fonctionnement du processus `named`, en exécutant la commande `ps -A` pour vérifier que le daemon est effectivement en train de tourner, puis la commande `netstat -lnptu` pour analyser les ports ouverts.

![DNS2 COL03](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_col03.png)

![DNS2 COL04](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_col04.png)

`ps` nous indique que le processus est bien en marche, mais `netstat` nous procure un résultat anormal. Le serveur écoute en effet sur le port 53, mais uniquement sur `127.0.0.1`, qui est l'adresse liée à son interface de loopback.

L'affichage du fichier de configuration de `named` situé en `/etc/bind/named.conf` permet de détecter que le processus est en effet configuré pour écouter uniquement sur son interface de loopback : 

![DNS2 COL05](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_col05.png)

## Description du problème
Grâces aux captures `Wireshark`, la localisation du problème a été orientée vers la machine `soa`. Les commandes `ps`, `netstat` et `cat` ont permis d'affirmer que le serveur n'écoutait pas sur son interface réseau.

Lorsque le client adresse une requête DNS interne au résolveur, ce dernier analyse ses instructions, et détermine qu'une machine se situant dans `woodytoys.lab` doit être forwardée à la machine `soa`. Cependant, puisque son processus `named` n'est pas à l'écoute sur l'interface réseau, le résolveur se voit en incapacité de récupérer le Resource Record correspondant auprès de la machine `soa`. Incapable de répondre à la requête du client, le résolveur se dirige donc vers la zone par défaut (zone racine . , Internet). Puisque le domaine woodytoys.lab n'existe pas sur Internet, il ne reçoit que des réponses négatives, et le client est privé de résolution de noms internes.

## Proposition de solution
Le problème peut être résolu en adaptant la configuration du fichier `/etc/bind/named.conf` de la machine `soa`. Il suffit d'ajouter l'instruction `192.168.0.3;` dans le bloc `listen-on` en ligne 9, puis de redémarrer le processus avec la commande `pkill named` suivie de `named`.

Les client ont maintenant la possibilité d'atteindre le serveur de noms de `woodytoys.lab` pour la résolution de noms internes.

![DNS2 PROP01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns2_prop01.png)

# Situation 3
## Identification du problème
Les clients parviennent à joindre correctement des domaines distants. Ils n'arrivent cependant pas à atteindre des machines du réseau local sur base de leur nom.

![DNS3 ID02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_id02.png)

![DNS3 ID01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_id01.png)

## Collecte des symptômes
### Vérification du fonctionnement de requêtes DNS internes
La première étape de troubleshooting effectuée est la commande `dig @192.168.0.2 www.woodytoys.lab` . Elle permet de vérifier le bon fonctionnement du résolveur. Voici le résultat obtenu : 

![DNS3 COL01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_col01.png)

On aperçoit que l'autorité ayant répondu à la requête DNS est un root server. Une requête interne n'est pas supposée se tourner vers Internet, ce qui démontre une erreur d'adressage de la requête.

Le bon fonctionnement du serveur de noms interne peut quant à lui être validé par l'exécution de la commande `dig @192.168.0.3 www.woodytoys.lab`, qui répond de manière convaincante à la requête effectuée.

![DNS3 COL02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_col02.png)

Cette validation permet de focaliser les analyses suivantes sur la machine `resolver`.

### Capture de trace sur le réseau
Avec l'outil `Wireshark`, un [échange DNS](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/captures/dns3_resolver_switch.pcapng) a été capturé sur le lien entre l'interface `eth0` de la machine `resolver` et l'interface `e5` du switch, lors de l'exécution de la commande `ping www.woodytoys.lab` sur la machine `direction`.

![DNS3 COL03](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_col03.png)

Les paquets 3 et 4 identifient la demande du client d'obtenir une adresse IPv4 ou IPv6 correspondant à la machine `www.woodytoys.lab`. La première réaction du résolveur est de s'adresser aux root servers pour obtenir un serveur de noms autoritaire pour la zone `lab.` . Cette réaction diffère de nos attentes, car le résolveur aurait dû adresser sa première requête à la machine `soa` en `192.168.0.3`.

### Analyse de la configuration de `resolver`
Étant donné que le résolveur n'adresse pas ses requêtes internes au bon serveur de noms, il peut être judicieux de procéder à la vérification de la configuration du processus `named` (localisée en `/etc/bind/named.conf`) et de son comportement pour la zone `woodytoys.lab.` .

![DNS3 COL04](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_col04.png)

On remarque directement que seule le comportement pour la zone racine "." est spécifié. Le résolveur a la bonne directive d'agir en `type hint` (effectuer des requêtes récursives).

## Description du problème
L'utilitaire `dig` a permis de concentrer nos recherches sur le fonctionnement de la machine `resolver`, et le logiciel `Wireshark` a pu confirmer les soupçons d'un adressage erroné. Afficher la configuration permet de déterminer la source exacte du problème.

Lorsqu'un des postes clients tente de joindre une machine du réseau local, elle adresse une requête DNS au résolveur. Le processus `named`, écoutant sur le port 53 lié au protocole DNS, va alors analyser la zone correspondant à l'adresse demandée, et consulter sa configuration afin d'envoyer une requête au serveur de noms correspondant. Le problème est que seule la zone racine est configurée sur `resolver`, ce qui signifie que peu importe la requête effectuée, le résolveur consultera Internet pour obtenir une réponse. Il n'a donc aucune instruction lui indiquant de consulter le serveur de noms interne. Ne trouvant pas la machine `www.woodytoys.lab` sur Internet, le résolveur répondra donc au client avec un message d'erreur.

## Proposition de solution
Le problème est résolu en indiquant au processus `named` de la machine `resolver` qu'il doit transférer les requêtes DNS internes vers le serveur de noms `soa` en `192.168.0.3`. Pour ce faire, il faut ajouter le bloc d'instructions suivant au fichier `/etc/bind/named.conf` : 
```
zone "woodytoys.lab." IN {
    type forward;
    forwarders { 192.168.0.3; };
};
```
Après avoir redémarré le processus traitant les requêtes DNS grâces aux commandes `pkill named` et `named`, les clients ont désormais la capacité de joindre les serveurs de la zone interne.

![DNS3 PROP01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns3_prop01.png)