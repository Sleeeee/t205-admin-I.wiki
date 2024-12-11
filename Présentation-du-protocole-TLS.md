## Introduction
TLS, ou Transport Layer Security, a pour objectif de sécuriser les échanges effectués sur la couche transport. Il offre une surcouche à TCP, et permet aux protocoles applicatifs de bénéficier de conversations chiffrées de bout en bout <sup>[[1]](#bib1)</sup>. Son cas d'utilisation le plus répandu est HTTPS, permettant la sécurité des opérations effectuées sur le web, mais TLS reste tout de même un standard populaire pour d'autres applications nécessitant un transport sécurisé, comme par exemple l'email, la messagerie, ou encore la téléphonie sur IP (VoIP).

Voici les principales caractéristiques de TLS permettant d'assurer un transport des données de manière sécurisée : 
- Chiffrement : protège la session grâce à une combinaison d'algorithmes symmétriques et asymmétriques, rendant les données inexploitables sans possession des clés de déchiffrement.
- Authentification : permet d'assurer que les partis communiquants sont réellement qui ils prétendent être, grâce à des certificats TLS.
- Intégrité : vérifie la validité de chaque paquet grâce à son Message Authentication Code (MAC), permettant de détecter une altération ou perte de données.

La première version de TLS a été initialement publiée en 1999 dans le [RFC 2246](https://datatracker.ietf.org/doc/html/rfc2246), et visait à succéder à SSL (Secure Socket Layer), dont la dernière version, 3.0, a été dépréciée en 2015 ([RFC 7568](https://datatracker.ietf.org/doc/html/rfc7568)), pour des raisons d'obsolescence (insécurité, capacités limitées).

La classification de TLS dans le modèle OSI est assez ambigüe en raison de ses caractéristiques. En effet, puisqu'il opère au dessus de TCP, il devrait se trouver dans une couche supérieure à la couche 4. Cependant, il transporte de manière fiable des données applicatives, cela pourrait définir un protocole de couche 4. En raison de ses capacités en termes de sécurité, TLS est généralement classé dans la couche présentation<sup>[[2]](#bib2) [[3]](#bib3)</sup>. Notons cependant que le modèle OSI est plus complexe à appliquer dans ce cas-ci, et qu'il peut ne pas représenter la réalité qui est parfois impossible à généraliser.

## Historique

## Fonctionnement


## Alternatives
Il existe plusieurs alternatives à TLS, permettant de répondre à des besoins similaires ou légèrement différents. En voici une liste non exhaustive : 
- DTLS (Datagram Transport Layer Security)

## Bibliographie
- Internet Society - <a id="bib1">[TLS Basics](https://www.internetsociety.org/deploy360/tls/basics/)</a> <sup>[1]</sup>
- IBM - <a id="bib2">[A high level view of TLS/SSL](https://www.ibm.com/docs/en/informix-servers/15.0.0?topic=tls-high-level-view-tlsssl)</a> <sup>[2]</sup>
- Wikipedia - <a id="bib3">[Transport Layer Security](https://en.wikipedia.org/wiki/Transport_Layer_Security)</a> <sup>[3]</sup>
- Olivier Bonaventure - [Computer Networking : Principles, Protocols and Practice](https://beta.computer-networking.info/syllabus/default/protocols/tls.html)
- Amazon Web Services - [What's the difference between SSL and TLS?](https://aws.amazon.com/compare/the-difference-between-ssl-and-tls/)
- [What is TLS (Transport Layer Security)?](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/)