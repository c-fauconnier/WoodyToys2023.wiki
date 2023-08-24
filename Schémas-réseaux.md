# Schéma de l'entreprise
![Schéma Admin Réseaux II - Entreprise (1)](https://github.com/c-fauconnier/WoodyToys2023/assets/64019350/34532581-d107-41d2-9b29-943eaf53b8d3)


## Commentaires
Notre réseau Woodytoys occupe le pool d'adresses 192.168.0.0 avec un masque 255.255.0.0, ce qui lui octroie une grande liberté lors de la répartition des services.  
Pour faire correctement le réseautage, nous avons séparé notre entreprise en quatre sous-réseaux:  
- DMZ : 192.168.1.0/24
- Trusted Zone : 192.168.2.0/24
- Database : 192.168.3.0/24
- VLANs : 192.168.x.0/24

Nous utiliserons deux firewalls pour sécuriser les accès à nos services. Le premier servira de protection entre la DMZ et l'extérieur et la deuxième viendra en cascade afin de protéger nos services internes de la DMZ ou de l'extérieur.

Les zones DMZ sont des zones supposées accessibles depuis l'extérieur, donc sujettes à des attaques informatiques à plus ou moins grande échelle.  
De ce fait, nous regrouperons nos services publics (SOA, web et mail) à l'intérieur de celle-ci. Ils utiliseront le nom de domaine "l2-chris.ephec-ti.be".

La trusted zone est une zone qui contiendra les appareils et services dignes de confiance, principalement les appareils du réseau interne. Dans notre cas, il s'agira du soa interne, résolveur interne, mail interne et erp interne. Je précise interne car ils auront un nom de domaine différent du domaine public chacun. Le nom de domaine sera : "woodytoys.lab".

La base de données sera séparée du reste des réseaux. Elle contient des données sensibles et confidentielles donc il faut être prudent avec l'accès.  
Seuls l'erp interne et le web public y auront accès.

Enfin, les vlans représenteront les sous-réseaux pour les utilisateurs de l'entreprise qui emploieront les services internes et/ou publics.

# Schéma de l'infrastructure Docker
![Schéma Admin Réseaux II - Prototype (2)](https://github.com/c-fauconnier/WoodyToys2023/assets/64019350/820816bf-84f2-42f0-bb7c-9286365699dc)

## Commentaires
L'infrastructure Docker représentera l'entreprise Woodytoys si celle-ci venait à tourner intégralement sur une machine avec un fichier docker compose ainsi que plusieurs containers.  
Dans le docker compose, il y aurait quatre sous-réseaux (comme dans le schéma présenté précedemment):
- la DMZ
- la trusted zone
- la database
- les users (vlan)

Il est important de noter que les services des réseaux internes ne devront pas exposer leurs ports, ceux-ci seront accessibles par Docker mais pas par les machines extérieures à son réseau. Les services dans la DMZ par contre devront exposer leurs ports pour communiquer avec l'extérieur.  
Notre réseau vlan composé de deux clients servira à tester la connectivité entre les différents services et à vérifier l'accès aux mails etc...