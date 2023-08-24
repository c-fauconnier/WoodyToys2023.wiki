# Schéma de l'entreprise
![Copie de Schéma Admin Réseaux II - Entreprise (2)](https://github.com/c-fauconnier/WoodyToys2023/assets/64019350/24625047-8840-4d01-a92b-0ccd3acc5a23)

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

# Schéma des containers Docker

## Commentaires
