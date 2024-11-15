## Fiabilité
Les mécanismes de fiabilité mis en place par TCP assurent un transport correct de l'information dans son intégralité.

### Initialisation / Terminaison de connection
La communication TCP est orientée connection. Pour l'établir, les deux participants prennent part à la three-way handshake, qui se caractérise par l'envoi de segments successifs, comprenant les flags SYN - ACK/SYN - ACK. Cette procédure indique que les participants sont tous les deux prêts à communiquer.

Lorsque l'émetteur a envoyé l'intégralité de ses données, il initie la terminaison de la connection par le biais d'un flag FIN. Le récepteur répond avec un ACK. Cette procédure a lieu dans les deux sens, lorsqu'il n'y a plus de données circulant sur la liaison. Cette fermeture gracieuse indique que la communication a eu lieu avec succès. Au contraire, la présence du flag RST indique qu'il y a eu un problème de transmission.

### SEQ / ACK
SACK

### Fenêtre de réception

### Retransmission de segments

### Checksum

## Contrôle de congestion
La mécanique de contrôle de congestion implémentée par TCP permet à chaque source de prendre conscience de l'encombrement du réseau afin d'adapter sa fréquence d'émission.

Chaque communication TCP possède une fenêtre de congestion, qui détermine la quantité de paquets autorisée à transiter sur le réseau (envoi de nouveaux segments sans réception d'acquittement). La taille de cette fenêtre est dynamique.

### AIMD
L'algorithme déterminant l'évolution de la fenêtre de congestion se nomme AIMD (Additive Increase / Multiplicative Decrease), de telle manière :
- Lorsqu'une fenêtre entière est correctement transmise (réception de tous les ACK), augmentation de la taille de la fenêtre d'une unité.
- Lorsqu'un segment se perd (expiration du timer), la taille de la fenêtre est divisée par 2.

Ces règles imposent donc à la fenêtre de congestion une augmentation plutôt conservative, et une diminution très aggressive.

### Slow Start
Ce mécanisme permet une augmentation plus rapide de la fenêtre de congestion, rendant son nom assez étonnant. Ce dernier prend son sens lorsqu'on compare Slow Start avec la mécanique TCP qu'il remplace, qui elle, envoyait dès le début la quantité maximale de segments supportée par le récepteur.

Slow Start est employé dans deux cas de figures : 
- En début de communication, quand l'émetteur ne sait pas quelle quantité de données le réseau est en mesure de supporter
- Lorsqu'une connection doit redémarrer après un timeout

Le mécanisme AIMD est toujours d'application lorsque l'envoi de segments atteint une fréquence proche des capacités du support

### Fast Retransmit / Fast Recovery
L'attente d'un timeout d'un paquet perdu est souvent limitante pour une communication. Fast Retransmit permet d'assurer une retransmission sans attendre l'expiration du timer. Cet algorithme permet un meilleur contrôle de congestion, mais n'assure cependant pas de détecter toutes les pertes se produisant sur le réseau.

Si un segment arrive hors séquence (il ne correspond pas au segment attendu), le récepteur ne modifie pas son compteur d'ACK, car il ne peut pas acquitter l'intégralité de la séquence (il attend encore un segment antérieur qui s'est probablement perdu). Il envoie donc le même ACK tant à chaque réception qui ne permet pas de progresser dans l'acquittement de la séquence. Lorsque l'émetteur TCP reçoit 3 ACK identiques à la suite, il estime que le segment a été perdu, et il initie la retransmission du paquet suivant l'ACK dupliqué.

Lorsque Fast Retransmit détecte une perte et retransmet un segment, plutôt que d'employer l'algorithme Slow Start et de recommencer avec une fenêtre de congestion de taille d'un paquet, il va diviser par deux la taille de la fenêtre et reprendre son activité standard en suivant l'AIMD. Ce mécanisme est appelé Fast Recovery.

### TCP CUBIC
Cet algorithme est une variante de l'implémentation standard de TCP, dont l'objectif est d'améliorer les performances du protocole sur des réseaux de grande taille (délai) et fréquentation (bande passante). La différence mise en place par CUBIC est une augmentation plus aggressive de la fenêtre de congestion.

Cette amélioration est rendue possible par l'utilisation d'une fonction cubique, qui modifie la taille de la fenêtre de congestion à des intervalles dépendant du dernier problème de congestion apparu. Cela autorise les réseaux de plus grande envergure de bénéficier d'un débit intéressant plus rapidement, sans pour autant pénaliser les communications à plus petite distance.

## Bibliographie
- Charles M. Kozierok - [The TCP/IP Guide](http://www.tcpipguide.com/free/t_TCPReliabilityandFlowControlFeaturesandProtocolMod.htm)
- Larry Peterson, Bruce Davie - [Computer Networks: A Systems Approach](https://book.systemsapproach.org/congestion/tcpcc.html)
- Kyle Jamieson - [TCP Congestion Control](https://www.cs.princeton.edu/courses/archive/fall20/cos461/lectures/lec06-congestion.pdf)
- V. Van den Schrieck - [Syllabus du cours Administration Systèmes et Réseaux I](https://vvandenschrieck.github.io/syllabus-admin-I/)
- Olivier Bonaventure - [Computer Networking : Principles, Protocols and Practice](https://beta.computer-networking.info/syllabus/default/protocols/tcp.html#tcp-reliable-data-transfer)
- M. Allman, V. Paxson, E. Blanton - [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)
- L. Xu, S. Ha, I. Rhee, V. Goel, L. Eggert - [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.html)
- Wikipedia - [TCP congestion control](https://en.wikipedia.org/wiki/TCP_congestion_control)
- Aucune IA générative n'a été employée dans la rédaction de ce document