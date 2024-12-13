## Description de la situation
Le réseau possède un serveur mail employant les logiciels Postfix pour l'envoi de mails (SMTP) et Dovecot pour la récupération (IMAP/POP). Les utilisateurs système de la machine sont employés pour permettre l'authentification des clients.

La [trace](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/captures/mail_test.pcapng) qui a été capturée sur ce réseau représente un échange mail classique. Un employé se connecte initialement sur son client mail depuis le poste de l'atelier. Il remarque un nouvel e-mail, qu'il consulte avant d'envoyer une réponse. Plus tard, le destinataire ouvre son client mail depuis le poste de la direction pour consulter ses messages à son tour.

## Échanges protocolaires
Grâce à l'option `Follow TCP Stream` de Wireshark, nous sommes capables d'analyser l'ordre des étapes de cette échange, et ainsi reconstituer la réalité. Des filtres additionnels nous permettent d'épurer l'affichage.
### Stream 0 - IMAP
![Mail Stream 0 Frames](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream0_frames.png)

Cet échange IMAP nous permet de déterminer plusieurs choses. Le serveur possède l'adresse IP `192.168.0.5` et le processus correspondant à IMAP tourne au dessus de TCP sur le port 143. Le client est situé en `192.168.0.11`.

![Mail Stream 0](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream0.png)

1. Trame 4 : Le serveur commence d'abord par se présenter (serveur Dovecot sur Ubuntu), en indiquant une partie de ses capacités au client (IMAP4rev1, authentification en clair), et qu'il est prêt à traiter les demandes du client.
2. Trame 6 : Le client envoie une demande d'authentification en incluant son nom d'utilisateur (`alan`) et son mot de passe (`nala`) encodés en Base64 `YWxhbgBhbGFuAG5hbGE=`
3. Trames 8-9-10 : Après avoir confirmé la validité des informations du client, le serveur commence un mécanisme de négociation visant à désigner les algorithmes employés pour l'échange IMAP.
4. Trame 11 : Le client demande à recevoir le contenu de sa boite mail.
5. Trame 12 : Le serveur répond en indiquant qu'un message non lu se trouve dans la boite mail.
6. Trames 13-16 : Le client effectue une requête FETCH visant à récupérer respectivement l'en-tête et le corps du message.
7. Trames 14-17 : Le serveur répond avec le contenu du message corresopndant aux requêtes.

### Stream 1 - SMTP
![Mail Stream 1 Frames](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream1_frames.png)

![Mail Stream 1](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream1.png)

### Stream 2 - IMAP
![Mail Stream 2 Frames](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream2_frames.png)

![Mail Stream 2](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream2.png)
