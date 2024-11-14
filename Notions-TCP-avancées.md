## Fiabilité

## Contrôle de congestion
La mécanique de contrôle de congestion implémentée par TCP permet à chaque source de prendre conscience de l'encombrement du réseau afin d'adapter sa fréquence d'émission.
### Fenêtre de congestion
### Slow Start
### Fast Retransmit
### TCP CUBIC
Cet algorithme est une variante de l'implémentation standard de TCP, dont l'objectif est d'améliorer les performances du protocole sur des réseaux de grande taille (délai) et fréquentation (bande passante). La différence mise en place par CUBIC est une augmentation plus aggressive de la fenêtre de congestion.

Cette amélioration est rendue possible par l'utilisation d'une fonction cubique, qui modifie la taille de la fenêtre de congestion à des intervalles dépendant du dernier problème de congestion apparu. Cela autorise les réseaux de plus grande envergure de bénéficier d'un débit intéressant plus rapidement, sans pour autant pénaliser les communications à plus petite distance.

## Bibliographie
- Larry Peterson, Bruce Davie - [Computer Networks: A Systems Approach](https://book.systemsapproach.org/congestion/tcpcc.html)
- L. Xu, S. Ha, I. Rhee, V. Goel, L. Eggert - [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.html)