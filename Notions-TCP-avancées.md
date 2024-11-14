## Fiabilité

## Contrôle de congestion
La mécanique de contrôle de congestion implémentée par TCP permet à chaque source de prendre conscience de l'encombrement du réseau afin d'adapter sa fréquence d'émission.
### Fenêtre de congestion
Chaque communication TCP possède une fenêtre de congestion, qui détermine la quantité de paquets autorisée à transiter sur le réseau (envoi de nouveaux segments sans réception d'acquittement). La taille de cette fenêtre est dynamique, et se base sur le mécanisme AIMD (Additive Increase / Multiplicative Decrease). Le paramètre déterminant s'il faut augmenter ou réduire cette fenêtre est la perte de paquets, de telle manière :
- Lorsqu'un paquet est correctement transmis (réception du ACK), augmentation de la taille de la fenêtre d'une unité
- Lorsqu'un paquet se perd (expiration du timer), la taille de la fenêtre est divisée par 2

### Slow Start
### Fast Retransmit
### TCP CUBIC
Cet algorithme est une variante de l'implémentation standard de TCP, dont l'objectif est d'améliorer les performances du protocole sur des réseaux de grande taille (délai) et fréquentation (bande passante). La différence mise en place par CUBIC est une augmentation plus aggressive de la fenêtre de congestion.

Cette amélioration est rendue possible par l'utilisation d'une fonction cubique, qui modifie la taille de la fenêtre de congestion à des intervalles dépendant du dernier problème de congestion apparu. Cela autorise les réseaux de plus grande envergure de bénéficier d'un débit intéressant plus rapidement, sans pour autant pénaliser les communications à plus petite distance.

## Bibliographie
- Larry Peterson, Bruce Davie - [Computer Networks: A Systems Approach](https://book.systemsapproach.org/congestion/tcpcc.html)
- M. Allman, V. Paxson, E. Blanton - [RFC 5681](https://datatracker.ietf.org/doc/html/rfc5681)
- L. Xu, S. Ha, I. Rhee, V. Goel, L. Eggert - [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.html)
- Aucune IA générative n'a été employée dans la rédaction de ce document