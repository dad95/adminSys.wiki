Ma mission consiste ici en la réalisation d'une infrastructure réseau pour la société (fictive) "**Woddy Toys**". j'ai utilisé pour se faire le vps mis à ma disposition par **OVH**. Les différentes parties de ce réseau (**DNS**, **web**, **mail**) seront séparées dans des conteneurs Docker (dans l'ordre : nginx, bind).

Woddy Toys fabrique de manière artisanale des jouets en bois. Ils disposent d'un atelier où sont fabriqués les jouets, un hangar de stockage d’où partent les produits vers les revendeurs, et un bureau où travaillent les employés. Leurs infrastructure réseau se faisant vieillissante, l'entreprise souhaite la remplacer en la délocalisant chez un consultant informatique.

**Cahier des charges** : Proposer une architecture permettant la mise en place de ces trois services Web (www.gauthier.ephec-ti.be, b2b.gauthier.ephec-ti.be et intranet.gauthier.ephec-ti.be)

Le premier sera le site dit "**vitrine**" dans lequel l'entreprise pourra présenter les articles qu'elle confectionne.
Le second sera un **site dynamique** en relation avec une base de donnée. Celui-ci sera destiné aux revendeurs désireux de passer commande chez Woody Toys.
Pour finir, l'entreprise souhaiterait la création d'un **intranet** qui s'adresserait aux employés. Ceux-ci doivent pouvoir avoir accès à internet (utilisation de elinks).