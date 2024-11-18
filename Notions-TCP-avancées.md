_Les images ont été réalisées dans un but de lisibilité. Il est possible qu'elles ne retransmettent pas de la manière la plus fidèle les échanges TCP, par exemple dans les cas où l'émetteur attend son accusé de réception avant d'envoyer le segment suivant._

## Fiabilité
Les mécanismes de fiabilité mis en place par TCP assurent un transport correct de l'information dans son intégralité.

### Initialisation / Terminaison de connection
La communication TCP est orientée connection. Pour l'établir, les deux participants prennent part à la three-way handshake, qui se caractérise par l'envoi de segments successifs, comprenant les flags SYN - ACK/SYN - ACK. Cette procédure indique que les participants sont tous les deux prêts à communiquer.

![Three-way handshake](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/three_way_handshake.png)

Lorsque l'émetteur a envoyé l'intégralité de ses données, il initie la terminaison de la connection par le biais d'un flag FIN. Le récepteur répond avec un ACK. Cette procédure a lieu dans les deux sens, lorsqu'il n'y a plus de données circulant sur la liaison. Cette fermeture gracieuse indique que la communication a eu lieu avec succès. Au contraire, la présence du flag RST indique qu'il y a eu un problème de transmission.

![TCP connection termination](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/tcp_termination.png)

> L'initialisation et la terminaison de connection sont détaillées dans [RFC 793](https://datatracker.ietf.org/doc/html/rfc793)

### SEQ / ACK
Pour assurer une conversation ordonnée, l'émetteur TCP annote ses segments d'un numéro de séquence SEQ indiquant la position du premier octet dans la communication. Lorsqu'un segment est correctement transmis au récepteur, ce dernier renvoie un accusé de réception ACK, qui désigne le numéro d'ordre du prochain octet attendu. Ces annotations de segments permettent de valider l'ordre de la communication.

![Sequence and acknowledgement numbers](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/seq_ack.png)

> Les SEQ / ACK sont détaillés dans [RFC 793](https://datatracker.ietf.org/doc/html/rfc793)

### Checksum
Ce champ d'en-tête permet la détection d'erreurs afin d'assurer une transmission fidèle de l'information. L'émetteur calcule une somme de contrôle qu'il intègre au segment TCP, et le récepteur est chargé de recalculer cette valeur. Si les deux résultats correspondent, l'information est jugée intacte. Si ce n'est pas le cas, le segment ne peut pas être acquitté et il est jeté.

Le calcul de la somme de contrôle implique au préalable la création d'un pseudo-en-tête, qui contient certaines informations de l'en-tête TCP, mais également de l'en-tête IP qui encapsulera par la suite le segment TCP. Calculer la somme de contrôle sur base de ce pseudo-en-tête apporte certains avantages, comme une détection d'erreurs d'adressage IP, erreur d'annonce de protocole de couche 4, ou encore d'erreurs de taille de segment.

> La checksum est détaillée dans [RFC 793](https://datatracker.ietf.org/doc/html/rfc793)

### Fenêtre de réception
Lors de l'initiation de la communication, le récepteur indique la quantité de données qu'il peut supporter et traiter. Ce paramètre influence la fréquence d'émission de segments, et est donc un facteur prédominant du débit de la conversation TCP. À tout instant pendant l'échange, le récepteur est suscepible de modifier la valeur de la fenêtre de réception en fonction de ses capacités de traitement.

> La fenêtre de réception est détaillée dans [RFC 793](https://datatracker.ietf.org/doc/html/rfc793) / [RFC 7323](https://datatracker.ietf.org/doc/html/rfc7323)

### Timer de retransmission
Pour chaque segment transmis, l'émetteur entretient un timer, qui décompte un délai acceptable du Round-Trip Time (envoi du segment et réception du ACK). Lorsque ce décompte atteint zéro, le paquet est estimé perdu, et l'émetteur est chargé de la retransmission du segment (voir les différents algorithmes ci-dessous).

![Retransmission timer](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/retransmission_timer.png)

> Le timer de retransmission est détaillé dans [RFC 2988](https://datatracker.ietf.org/doc/html/rfc2988) / [RFC 6298](https://datatracker.ietf.org/doc/html/rfc6298)

### Selective Repeat / Go-Back-N
Le mécanisme d'accusés de réception sélectifs SACK peut être activée si les deux appareils supportent la fonctionnalité. Lorsqu'un segment hors séquence arrive, l'entièreté de la séquence ne peut pas être acquittée, mais le récepteur peut tout de même accuser réception du segment via un SACK. L'algorithme Selective Repeat permet, lorsqu'une perte est détectée, de retransmettre uniquement les segments pour lesquels l'émetteur n'a pas reçu de SACK correspondant. Il se démarque de l'algorithme Go-Back-N, qui n'emploie pas de SACK et qui renvoie l'intégralité de la séquence non acquittée.

![Selective Repeat](https://github.com/Sleeeee/admin-I/blob/main/images/sack.png)

L'avantage du Selective Repeat est un encombrement moindre du réseau, mais il impose cependant une quantité de calculs plus conséquente pour le récepteur qui devra réordonner la séquence.

> SACK est détaillé dans [RFC 2018](https://datatracker.ietf.org/doc/html/rfc2018) / [RFC 2883](https://datatracker.ietf.org/doc/html/rfc2883)

## Contrôle de congestion
La mécanique de contrôle de congestion implémentée par TCP permet à chaque source de prendre conscience de l'encombrement du réseau afin d'adapter sa fréquence d'émission.

Chaque communication TCP possède une fenêtre de congestion, qui détermine la quantité de paquets autorisée à transiter sur le réseau (envoi de nouveaux segments sans réception d'acquittement). La taille de cette fenêtre est dynamique.

### AIMD
L'algorithme déterminant l'évolution de la fenêtre de congestion se nomme AIMD (Additive Increase / Multiplicative Decrease), de telle manière :
- Lorsqu'une fenêtre entière est correctement transmise (réception de tous les ACK), augmentation de la taille de la fenêtre d'une unité.
- Lorsqu'un segment se perd (expiration du timer), la taille de la fenêtre est divisée par 2.

Ces règles imposent donc à la fenêtre de congestion une augmentation plutôt conservative, et une diminution très aggressive.

![Congestion Window](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/congestion_window.png)

> AIMD est détaillé dans [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)

### Slow Start
Ce mécanisme permet une augmentation plus rapide de la fenêtre de congestion, rendant son nom assez étonnant. Ce dernier prend son sens lorsqu'on compare Slow Start avec la mécanique TCP qu'il remplace, qui elle, envoyait dès le début la quantité maximale de segments supportée par le récepteur. Il permet une augmentation exponentielle de la taille de la fenêtre de congestion au lieu de l'addition employée par AIMD.

![Slow Start](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/slow_start.png)

Slow Start est employé dans deux cas de figures : 
- En début de communication, quand l'émetteur ne sait pas quelle quantité de données le réseau est en mesure de supporter
- Lorsqu'une connection doit redémarrer après un timeout

Le mécanisme AIMD est toujours d'application lorsque l'envoi de segments atteint une fréquence proche des capacités du support

> Slow Start est détaillé dans [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)

### Fast Retransmit / Fast Recovery
L'attente d'un timeout d'un paquet perdu est souvent limitante pour une communication. Fast Retransmit permet d'assurer une retransmission sans attendre l'expiration du timer. Cet algorithme permet un meilleur contrôle de congestion, mais n'assure cependant pas de détecter toutes les pertes se produisant sur le réseau.

Si un segment arrive hors séquence (il ne correspond pas au segment attendu), le récepteur ne modifie pas son compteur d'ACK, car il ne peut pas acquitter l'intégralité de la séquence (il attend encore un segment antérieur qui s'est probablement perdu). Il envoie donc le même ACK tant à chaque réception qui ne permet pas de progresser dans l'acquittement de la séquence. Lorsque l'émetteur TCP reçoit 3 ACK identiques à la suite, il estime que le segment a été perdu, et il initie la retransmission du paquet suivant l'ACK dupliqué.

![Fast Retransmit](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/fast_retransmit.png)

Lorsque Fast Retransmit détecte une perte et retransmet un segment, plutôt que d'employer l'algorithme Slow Start et de recommencer avec une fenêtre de congestion de taille d'un paquet, il va diviser par deux la taille de la fenêtre et reprendre son activité standard en suivant l'AIMD. Ce mécanisme est appelé Fast Recovery.

> Fast Retransmit et Fast Recovery sont détaillés dans [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)

### TCP CUBIC
Cet algorithme est une variante de l'implémentation standard de TCP, dont l'objectif est d'améliorer les performances du protocole sur des réseaux de grande taille (délai) et fréquentation (bande passante). La différence mise en place par CUBIC est une augmentation plus aggressive de la fenêtre de congestion.

![TCP CUBIC](https://github.com/Sleeeee/admin-I/blob/main/synthese_tcp/tcp_cubic.png)

Cette amélioration est rendue possible par l'utilisation d'une fonction cubique, qui modifie la taille de la fenêtre de congestion à des intervalles dépendant du dernier problème de congestion apparu. Cela autorise les réseaux de plus grande envergure de bénéficier d'un débit intéressant plus rapidement, sans pour autant pénaliser les communications à plus petite distance.

> TCP CUBIC est détaillé dans [RFC 9438](https://datatracker.ietf.org/doc/rfc9438/)

## Bibliographie
- J. Kurose, K. Ross - Computer Networking: A Top-Down Approach - ISBN 978-1292405469
- V. Van den Schrieck - [Syllabus du cours Administration Systèmes et Réseaux I](https://vvandenschrieck.github.io/syllabus-admin-I/)
- Olivier Bonaventure - [Computer Networking : Principles, Protocols and Practice](https://beta.computer-networking.info/syllabus/default/protocols/tcp.html#tcp-reliable-data-transfer)
- Charles M. Kozierok - [The TCP/IP Guide](http://www.tcpipguide.com/free/t_TCPReliabilityandFlowControlFeaturesandProtocolMod.htm)
- Noction - [TCP header, TCP header size, TCP checksum mechanism, TCP header structure, options, and format](https://www.noction.com/blog/tcp-header)
- Tony Fortunato - [Network Analysis: TCP Window Size](https://www.networkcomputing.com/network-management/network-analysis-tcp-window-size)
- Larry Peterson, Bruce Davie - [Computer Networks: A Systems Approach](https://book.systemsapproach.org/congestion/tcpcc.html)
- Kyle Jamieson - [TCP Congestion Control](https://www.cs.princeton.edu/courses/archive/fall20/cos461/lectures/lec06-congestion.pdf)
- Wikipedia - [TCP congestion control](https://en.wikipedia.org/wiki/TCP_congestion_control)
- Aucune IA générative n'a été employée dans la rédaction de ce document