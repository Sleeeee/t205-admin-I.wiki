## Description de la situation
Le réseau possède un serveur mail employant les logiciels Postfix pour l'envoi de mails (SMTP) et Dovecot pour la récupération (IMAP/POP). Les utilisateurs système de la machine sont employés pour permettre l'authentification des clients.

La [trace](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/captures/mail_test.pcapng) qui a été capturée sur ce réseau représente un échange mail classique. Un employé se connecte initialement sur son client mail depuis le poste de l'atelier. Il remarque un nouvel e-mail, qu'il consulte avant d'envoyer une réponse. Plus tard, le destinataire ouvre son client mail depuis le poste de la direction pour consulter ses messages à son tour.

## Échanges protocolaires
Grâce à l'option `Follow TCP Stream`, nous sommes capables d'analyser l'ordre des étapes de cette échange, et ainsi reconstituer la réalité.
### Stream 0 - IMAP
![Mail Stream 0](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream0.png)

### Stream 1 - SMTP
![Mail Stream 1](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream1.png)

### Stream 2 - IMAP
![Mail Stream 2](https://github.com/Sleeeee/t205-admin-I/blob/main/analyse_mail/images/mail_stream2.png)
