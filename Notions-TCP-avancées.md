## Fiabilité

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

### Fast Retransmit
L'attente d'un timeout d'un paquet perdu est souvent limitante pour une communication. Fast Retransmit permet d'assurer une retransmission sans attendre l'expiration du timer.

### TCP CUBIC
Cet algorithme est une variante de l'implémentation standard de TCP, dont l'objectif est d'améliorer les performances du protocole sur des réseaux de grande taille (délai) et fréquentation (bande passante). La différence mise en place par CUBIC est une augmentation plus aggressive de la fenêtre de congestion.

Cette amélioration est rendue possible par l'utilisation d'une fonction cubique, qui modifie la taille de la fenêtre de congestion à des intervalles dépendant du dernier problème de congestion apparu. Cela autorise les réseaux de plus grande envergure de bénéficier d'un débit intéressant plus rapidement, sans pour autant pénaliser les communications à plus petite distance.

## Bibliographie
- Larry Peterson, Bruce Davie - [Computer Networks: A Systems Approach](https://book.systemsapproach.org/congestion/tcpcc.html)
- Kyle Jamieson - [TCP Congestion Control](https://www.cs.princeton.edu/courses/archive/fall20/cos461/lectures/lec06-congestion.pdf)
- M. Allman, V. Paxson, E. Blanton - [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)
- L. Xu, S. Ha, I. Rhee, V. Goel, L. Eggert - [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.html)
- Aucune IA générative n'a été employée dans la rédaction de ce document