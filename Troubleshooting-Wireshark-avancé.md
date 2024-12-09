# Échanges protocolaires
## DNS
L'échange réalisé par le protocole DNS se présente de cette façon : 

![WIRE DNS](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_dns.png)

Les premières trames nous permettent d'observer des requêtes DNS allant de `192.168.0.29` vers `192.168.0.1` et leurs réponses dans le sens inverse. Il est donc possible d'affirmer que le poste de direction (client) possède l'adresse IP `192.179.0.29`, et que le résolveur du réseau (serveur), correspond à `192.168.0.1`.

L'échange DNS a lieu en deux temps : le premier concerne les trames 1 à 4 (temps ~ 0), et le second les trames 18 à 21 (temps ~ 50) : 
- Premier temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `mail.woodytoys.lab`. Il reçoit une IPv4 correspondante : `192.168.0.5`.
- Second temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `smtp.woodytoys.lab`. Le résolveur revient vers le client avec une réponse négative.

## TCP
Voici la conversation TCP réalisée entre `192.168.0.29`, le client, et `192.168.0.5`/'mail.woodytoys.lab`, le présumé serveur mail : 

![WIRE TCP](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_tcp.png)

Les trames 5, 6 et 7 identifient la three-way handshake, avec respectivement la présence des flags SYN, SYN/ACK, ACK. C'est le client qui initie cette ouverture de connexion. Elle est adressée au port 143, qui est standardisé pour le protocole IMAP. On remarque qu'au fur et à mesure des segments transmis, les numéros de séquences/d'accusés de réception augmentent des deux côtés, signifiant que les données circulent dans les deux sens.

## IMAP
Ci-dessous sont répertoriés les segments relatifs au protocole IMAP : 

![WIRE IMAP](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_imap.png)

La machine `mail.woodytoys.lab` indique qu'elle est prête à recevoir des données et s'annonce comme un serveur Dovecot tournant sur Ubuntu. Il permet la récupération de mails grâce à `IMAP4rev1`, et transporte les données d'authentification en clair.

Le client tente d'abord d'employer le mécanisme `AUTHENTICATE PLAIN` en envoyant ses informations d'identifications encodées en Base64. Le serveur lui refuse l'accès car les informations entrées ne correspondent pas à celles dont il dispose. Comme sa première requête n'a pas fonctionné, le client tente de s'authentifier via le mécanisme `LOGIN` également supporté par le serveur. Malheureusement, cette tentative n'a pas plus de succès.

# Hypothèses d'identification des problèmes
Étant donné que le directeur ne peut ni recevoir, ni envoyer de mail, il est assez probable qu'il y ait en réalité deux problèmes, car le serveur IMAP/POP est bien distinct du serveur IMAP, bien que tournant à priori sur la même machine `mail.woodytoys.lab`.

## Récupération de mails
Pour consulter ses mails, le client utilise le protocole IMAP. Il parvient à joindre le serveur, mais son authentification est refusée avec le code `AUTHENTICATIONFAILED`. Plusieurs hypothèses sont maintenant plausibles : 
### Erreur de localisation des données
### Codes erronés 

D'autres hypothèses telles qu'une absence de support de la méthode d'authentification ou des erreurs de permissions seraient à exclure car il est peu probable que le code d'erreur corresponde à celui récupéré dans notre cas.

## Envoi de mails
