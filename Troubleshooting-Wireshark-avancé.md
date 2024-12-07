# Échanges protocolaires
## DNS
L'échange réalisé par le protocole DNS se présente de cette façon : 

![WIRE DNS](https://github.com/Sleeeee/t205-admin-I/blob/main/troubleshooting_wireshark/images/wire_dns.png)

Les premières trames nous permettent d'observer des requêtes DNS allant de `192.168.0.29` vers `192.168.0.1` et leurs réponses dans le sens inverse. Il est donc possible d'affirmer que le poste de direction (client) possède l'adresse IP `192.179.0.29`, et que le résolveur du réseau (serveur), correspond à `192.168.0.1`.

L'échange DNS a lieu en deux temps : le premier concerne les trames 1 à 4 (temps ~ 0), et le second les trames 18 à 21 (temps ~ 50) : 
- Premier temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `mail.woodytoys.lab`. Il reçoit une IPv4 correspondante : `192.168.0.5`.
- Second temps : Le poste de direction demande une adresse IPv4 ou IPv6 pour la machine `smtp.woodytoys.lab`. Le résolveur revient vers le client avec une réponse négative.

## TCP
## IMAP
# Hypothèses d'identification du problème