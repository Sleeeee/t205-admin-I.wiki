# Description du problème
> "Le directeur vient de vous appeler, visiblement excédé, car il n'arrive plus ni à consulter ses emails, ni à en envoyer.
Malheureusement, un stagiaire très peu consciencieux a mis les mains dans le service mail, et vous constatez qu'en plus d'avoir, selon ses dires, "optimisé l'email", il a également modifié le mot de passe root sans vous les donner.
Comme le stagiaire en question est en retard ce matin, vous décidez de déjà investiguer le problème sur base des éléments dont vous disposez, à savoir une trace wireshark réalisée sur le lien du poste du directeur."

# Échanges protocolaires
## DNS
L'échange réalisé par le protocole DNS se présente de cette façon : 

![WIRE DNS](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_dns.png)

Les premières trames nous permettent d'observer des requêtes DNS allant de `192.168.0.29` vers `192.168.0.1` et leurs réponses dans le sens inverse. Il est donc possible d'affirmer que le poste de direction (client) possède l'adresse IP `192.179.0.29`, et que le résolveur du réseau (serveur), correspond à `192.168.0.1`.

L'échange DNS a lieu en deux temps : le premier concerne les trames 1 à 4 (temps ~ 0), et le second les trames 18 à 21 (temps ~ 50) : 
- Premier temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `mail.woodytoys.lab`. Il reçoit une IPv4 correspondante : `192.168.0.5`.
- Second temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `smtp.woodytoys.lab`. Le résolveur revient vers le client avec une réponse négative. Le résolveur inclut à sa réponse le Resource Record de la machine faisant authorité sur la zone, à savoir `soa.woodytoys.lab`.

## TCP
Voici la conversation TCP réalisée entre `192.168.0.29`, le client, et `192.168.0.5`/`mail.woodytoys.lab`, le présumé serveur mail : 

![WIRE TCP](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_tcp.png)

Les trames 5, 6 et 7 identifient la three-way handshake, avec respectivement la présence des flags SYN, SYN/ACK, ACK. C'est le client qui initie cette ouverture de connexion. Elle est adressée au port 143, qui est standardisé pour le protocole IMAP. On remarque qu'au fur et à mesure des segments transmis, les numéros de séquences/d'accusés de réception augmentent des deux côtés, signifiant que les données circulent dans les deux sens.

## IMAP
Ci-dessous sont répertoriés les segments relatifs au protocole IMAP : 

![WIRE IMAP](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_imap.png)

La machine `mail.woodytoys.lab` indique qu'elle est prête à recevoir des données et s'annonce comme un serveur Dovecot tournant sur Ubuntu. Il permet la récupération de mails grâce à `IMAP4rev1`, et transporte les données d'authentification en clair.

Le client tente d'abord d'employer le mécanisme `AUTHENTICATE PLAIN` en envoyant ses informations d'identification encodées en Base64. Le serveur lui refuse l'accès car les informations entrées ne correspondent pas à celles dont il dispose. Comme sa première requête n'a pas fonctionné, le client tente de s'authentifier via le mécanisme `LOGIN` également supporté par le serveur. Malheureusement, cette tentative n'a pas plus de succès.

## Analyse globale
Les analyses protocolaires nous permettent de reconstituer les manipulations du directeur
- Il essaye premièrement de consulter ses mails, mais n'arrive pas à s'authentifier
- Il tente plus tard d'envoyer un mail, mais ne parvient pas à joindre le serveur

# Hypothèses d'identification des problèmes
Étant donné que le directeur ne peut ni recevoir, ni envoyer de mail, il est assez probable qu'il y ait en réalité deux problèmes, car le serveur IMAP/POP est bien distinct du serveur SMTP, bien que tournant à priori sur la même machine `mail.woodytoys.lab`.

## Récupération de mails - IMAP/POP
Pour consulter ses mails, le client utilise le protocole IMAP. Il parvient à joindre le serveur, mais comme indiqué par les trames 12/16 son authentification est refusée avec le code `AUTHENTICATIONFAILED`. Plusieurs hypothèses sont maintenant plausibles : 
### Codes erronés
Il est possible que le directeur ait simplement entré les mauvaises informations d'identifications. Cependant, nous allons lui faire confiance et écarter cette hypothèse en nous focalisant sur la machine `mail.woodytoys.lab`.

Étant donné que le serveur Dovecot de l'entreprise emploie les utilisateurs système de la machine, il est également probable que le fichier `/etc/shadow` contenant les mots de passe, ait été altéré par une mauvaise manipulation. En effet, si le mot de passe de `toto` a été modifié par erreur, il est impossible que le directeur soit au courant, et son accès aurait été refusé car les codes ne correspondent plus.

Une tentative de connexion à l'utilisateur `toto` sur `mail.woodytoys.lab` pourrait nous en apprendre davantage.

### Erreur de localisation des données
Une autre possibilité serait que Dovecot n'ait pas correctement accès aux informations des utilisateurs systèmes. Si le serveur IMAP ne possède pas d'informations (ou des informations erronées) permettant d'authentifier un utilisateur, il est logique qu'il ne lui octroie pas d'accès plutôt que de le laisser entrer par défaut.

Une piste de résolution pourrait se trouver dans le fichier `/etc/dovecot/dovecot.conf` (ou dans les fichiers externes que celui-ci importe), et plus particulièrement au niveau des instructions indiquant la localisation des données des utilisateurs. Voici à quoi cette section devrait ressembler : 
```
passdb {
  driver = shadow
}
userdb {
  driver = passwd
}
```
Si ces directives ont été altérées, il est évident que le serveur ne puisse plus correctement authentifier les utilisateurs. Une erreur commune serait de définir la base de données `passdb` avec le fichier `passwd`. Bien que d'intuition, il serait logique de s'attendre à ce que les mots de passe soient stockés dans `/etc/passwd`, ils sont en réalité localisés dans le fichier `/etc/shadow`.

D'autres hypothèses telles qu'une absence de support de la méthode d'authentification ou des erreurs de permissions seraient à exclure car il est peu probable que le code d'erreur corresponde à celui récupéré dans notre cas.

## Envoi de mails - SMTP
Lorsque le directeur souhaite lire ses emails, il doit les récupérer depuis le serveur par le biais du protocole SMTP. Cependant, comme indiqués par les trames 20/21, c'est ici le protocole DNS qui détecte l'erreur (cela ne veut pas dire qu'il est en faute), avec une réponse `No such name A/AAAA smtp.woodytoys.lab`.
### Erreur d'adressage
Dans ce cas-ci, l'utilisateur n'arrive tout simplement pas à trouver l'adresse du serveur SMTP. Nous nous basons sur l'hypothèse que le résolveur et le serveur de noms sont correctement configurés, car leurs configurations n'ont à priori pas été modifiées.

De ce fait, il est donc certain que l'erreur se situe au niveau du client (bien qu'il soit possible que le serveur SMTP contienne davantage d'erreurs). Nous devons donc investiguer sur la machine du directeur (`192.168.0.29`), et plus particulièrement dans la configuration de son client mail, `mutt`.

En affichant le contenu du fichier `/home/toto/.muttrc`, nous devrons rechercher l'instruction correspondant à la ressource demandée pour le protocole SMTP. Comme indiqué par la requête DNS, nous devrions obtenir un résultat similaire à `set smtp_url = "smtp.woodytoys.lab:25"`. L'erreur se trouve dans la syntaxe, aucune machine dans le réseau ne porte le nom de `smtp.woodytoys.lab`. La directive correcte serait de s'adresser à la machine `mail.woodytoys.lab` par le biais du protocole SMTP de cette façon : `smtp://mail.woodytoys.lab:25`.
