# Situation 1
## Identification du problème
Les clients n'arrivent pas à joindre des domaines distants sur base de leurs noms, que ce soit en interne ou sur Internet.

![DNS1 ID01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_id01.png)

## Collecte des symptômes
### Vérification de l'IP client
Voici le résultat obtenu par l'exécution de la commande ```ifconfig eth0``` depuis l'hôte ```direction```

![DNS1 COL01](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col01.png)

On remarque que l'interface ```eth0``` possède bien une adresse IPv4, à savoir ```192.168.0.10```.

### Vérification du fonctionnement de requêtes DNS internes
Voici le résultat obtenu par l'exécution de la commande ```dig @192.168.0.2 www.woodytoys.lab``` depuis l'hôte ```direction```.

![DNS1 COL02](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col02.png)

La requête adressée au résolveur de l'entreprise ne porte pas de fruits. Prenons connaissance de la ligne 7 : ```WARNING: recursion requested but not available```. Cela indique que le résolveur n'autorise pas le client à effectuer de recherche récursive, ce qui devrait pourtant fonctionner pour les machines du réseau interne.

Ensuite, il peut être intéressant de vérifier le résultat de cette même commande si on l'adresse directement au serveur de noms de la zone interne : ```dig @192.168.0.3 www.woodytoys.lab```, toujours depuis l'hôte ```direction```.

![DNS1 COL03](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col03.png)

Le serveur de noms renvoie ici l'adresse IPv4 correspondant à la machine demandée. Il n'y a donc à priori pas de problème à déclarer au niveau du server ```soa```, et nous pouvons nous concentrer nos recherches sur le résolveur.

### Diagnostic du résolveur
Les premières analyses à effectuer sur la machine ```resolver``` sont les commandes ```ps -A``` ainsi que ```netstat -lnptu```. Voici les résultats obtenus : 

![DNS1 COL04](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col04.png)

![DNS1 COL05](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col05.png)

![DNS1 COL06](https://github.com/Sleeeee/admin-I/blob/main/troubleshooting_dns/images/dns1_col06.png)

## Description du problème

## Proposition de solution

# Situation 2
## Identification du problème
## Collecte des symptômes
## Description du problème
## Proposition de solution

# Situation 3
## Identification du problème
## Collecte des symptômes
## Description du problème
## Proposition de solution