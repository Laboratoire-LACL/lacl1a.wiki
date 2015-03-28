# **_Nouvelle Génération de Transports Urbains Connectés_**
# Présentation 

L’objectif du projet Transports Urbains Connectés (TUC) est d’améliorer l’expérience de transport des personnes. Pour ce faire, nous concevons un dispositif embarqué qui doit équiper les véhicules pour les intégrer à l’internet des objets. Une fois installé et connecté, le dispositif permet aux usagers de profiter des services exposés localement par connexion sans fil directe ou bien accéder à un sous ensemble de ces services par internet. Les services évoluent avec le temps selon la stratégie du gérant du parc de transport et du matériel installé sur le véhicule. Il fait suite aux travaux [1] [17] [18] concernant la mobilité d’agents sous Android [2] publiés dans Mobility2013.  

## les objectifs scientifiques et technologiques : 
Avec l’émergence de l’internet des objets (IoT) et de l’informatique urbaine, les interactions entre les utilisateurs et les objets rentrent dans une nouvelle dynamique caractérisée par une capacité et des nouvelles manières d’interaction entre les utilisateurs et les objets physiques. Dans ce cadre, nous avons pour objectif d’appliquer ce principe aux moyens de transport. Ainsi, notre projet a pour vocation d’être un pilote dans la définition de solutions et de standards pour la prochaine génération de moyens de transport. Pour ce faire, nous nous intéressons essentiellement aux interactions moyens-de-transport/personnes dans les transports urbains. Notre effort tend vers la définition de la méthode T2P (Transport 2 Personne) qui définit un cadre standard regroupant les interactions quotidiennes entre les usagers et les moyens de transport dans la ville. Notre ambition est d’aboutir à un transport intelligent des passagers afin que celui-ci soit plus riche pour les usagers mais aussi pour le gestionnaire de transport. 
Notre projet couvre la définition d’équipement innovant basé sur des capteurs IoT qui seront à la fois embarqués dans les moyens de transports et aussi dans les arrêts/stations afin d’offrir un nouveau type de visibilité sur les locations relatives aux moyens de transport. Ces locations équipées disposent d’une intelligence qui leur permet d’interagir de manière autonome avec les usagers. Plusieurs cas d’utilisation sont possibles tels que :
-	Les usagers peuvent interagir avec les stations afin de connaitre l’heure du passage exacte du moyen de transport même en banlieue, estimer le temps pour atteindre une autre station depuis la station courante.
-	Les personnes à mobilité réduite peuvent savoir s’il y a des places disponibles dans le prochain moyen de transport avant de se rendre à station.
-	les usagers peuvent connaitre le taux d’occupation des prochains moyens de transport et informer ce dernier de l’heure à laquelle ils souhaitent le prendre afin d’éviter la surcharge durant les heures de pointe. 
Nous considérons les moyens de transports comme une composition de capteurs et d’afficheurs qui est exposée sur l’internet des objets via un cloud mobile et privé (nommé Cloudlet). Cette composition a plusieurs propriétés qui sont accessibles de manière sécurisée par l’usager à la fois localement par une connexion directe ou bien depuis internet. Chaque composition offre des services qui vont de la demande d’arrêt passant, par la localisation, jusqu’à des services de vente et d’accès à internet. 
En plus des services offerts aux usagers, notre projet comporte des services offerts aux entreprises et plus spécifiquement aux régies publicitaires sous forme d’espace publicitaire innovant basé sur la technologie des papiers électroniques (E-paper) qui sera utilisée comme support pour les affichages des publicités et aussi des informations affichées classiquement sous forme de papier statique. Ces services dédiés aux entreprises servent à financer la mise en production du système et à la transition vers la publicité écologique.
Plusieurs cas d’utilisation sont envisagés :
- publicité localisée en fonction de la zone de circulation du moyen de transport,
- évolutivité de l’affichage en fonction de l’état du service de transport,

## la pertinence du projet :
Actuellement, plusieurs entreprises telles que les Américains AT&T (M2X) et CISCO (IoE) souhaitent imposer leurs solutions propriétaires. L’institut de standardisation Suédois (Swedish Standards Institute) est entrain de définir un standard national basé sur le Protocol SMPP. Ces efforts sont parallèles aux nôtres et nous souhaitons collaborer afin de proposer une variante ouverte et publique dédiée au domaine des transports en commun. 
Le projet permettra à l’industrie Française d’avoir une référence en termes de spécification et d’implantation de système IoT urbain conçu en prenant en compte les spécificités de notre culture de transport national. Cette contribution étant libre et publique, les industriels peuvent profiter des résultats afin qu’ils servent de cadre à leurs produits.

## le programme de recherche:
Notre projet se déroule sur trois phases d’une année. 

### La première phase (2015/2016) 
Elle est dédiée à l’étude et la conception du Protocol T2P et d’un prototype de solution qui inclut les livrables suivants : 
-	un prototype de capteurs et d’écrans connectés à une Cloudlet
-	un prototype d’application (Mobile, Tablette et PC) de collecte et contrôle 
-	une ébauche du protocole T2P
-	une publication dans une conférence afin de débattre sur la solution avec des experts

### La deuxième phase (2016/2017) 
Elle est dédiée à l’étude de l’intégration de la solution avec les systèmes existants tels que les systèmes d’informations de régies publicitaires, les différents protocoles de communications entre objets connectés et les standards étrangers. Cette phase inclut les libérables suivant :
-	rapport d’étude sur l’intégration
-	première version du protocole T2P
-	réunion avec le groupe de travail IEEE afin de contribuer à l’effort de standardisation 
-	publication des résultats dans un workshop IEEE IoT

### La troisième est dernière phase (2017) 
Elle est dédiée à la finalisation de la solution afin de faciliter sa transition vers le monde de l’industrie. Les livrables sont les suivants :
-	modélisation et impression 3D du design de la solution
-	homologation de la solution selon la règlementation française
-	étude de cas avec un essai pilote avec un partenaire en IdF
-	publication des versions finales de la solution (matériel et logiciel)
-	publication dans un journal de notre implantation référence avec l’étude de cas

## Les verrous scientifiques
Les verrous scientifiques sont multiples. Tout d’abord, l’usage de papier électronique sur des supports de grande taille est peu utilisé et la dynamicité de cette approche n’est pas assurée. Notre projet a pour but d’en faire la démonstration. Un second verrou porte sur l’emploi d’un système d’information dont certaines sources sont issues de capteurs placés sur des localités différentes. Enfin, les interactions entre les périphériques des usagers finaux et le système d’information du gestionnaire de transport ont une volumétrie importante. L’exploitation de ces requêtes dans des délais courts reste un autre verrou technique dont notre projet donnera la clé afin d’assurer une parfaite prise en compte des informations sur tous les points d’usages (arrêt, station, mode de transport).

# Les composants du projet

L’application a pour objectif la gestion de la diffusion multimédia dans le cadre d’un système complexe. Le projet se compose de trois parties distribuées sur des environnements hétérogènes.

## Client
La première partie appelée « Client » est une application Android permettant d’établir une communication entre le Client et une Passerelle. Une fois la connexion établie, le Client peut profiter d’un accès internet via le réseau de la Passerelle après un certain nombre de contrôles systématiques.  Le Client dispose de deux fonctionnalités. La première lui permet d’envoyer des messages texte à la Passerelle, la deuxième lui permet de choisir une Passerelle et de pouvoir la localiser [3] ainsi que de calculer la distance qui le sépare de la Passerelle. Il est a noté que la distance est calculée en fonction d’un parcours prédéfini.
## Passerelle 
La deuxième partie appelée « Passerelle » est une application embarquée sur un microcontrôleur Udoo [4] qui tourne sous Android. Elle joue le rôle de passerelle vers internet pour les Clients qui sont à proximité. La Passerelle a la particularité d’être embarquée sur un véhicule affecté au transport de voyageurs [5]. Elle est en mouvement et doit être localisée, la localisation est exposée sous forme d’un web service REST [6] pour les Clients connectés à cette Passerelle. Un Client peut s’abonner à distance à cette Passerelle pour suivre son mouvement [7], qui sera alors transmis à ce Client à chaque fois que la Passerelle atteint une des localités pré-configurées sur cette dernière. La Passerelle est capable de communiquer avec le Serveur afin de récupérer des données telles que son parcours et les contenus multimédias qu’elle doit afficher à des moments précis. Les contenus multimédias sont synchronisés périodiquement. L’affichage des contenus peuvent être interrompus en faveur des messages de contrôles Clients.
## Serveur 
La dernière partie appelée « Serveur »  est un cloud privé hébergé sur une machine sous Ubuntu [8] avec la couche OpenStack [9]. Le Serveur est une application web Restful [6] qui offre une IHM AngularJS [10] qui permet l’uploader les Contenus multimédias, de gérer les campagnes d’affichage et de configurer des plages de clés de contrôle valides. Cette IHM communique avec un contrôleur Restlet [11] qui expose des web services REST qui exposent les nécessaires à l’IHM et à la Passerelle. Les données sont accessibles avec une couche JPA2 [12] et sont enregistrées à la fois dans une base MySql [13] et une base MongoDB [14] hébergées sur le cloud privé. L’application web s’exécutera sur un serveur Tomcat [15] déployé sur une des VM [16] du cloud privé.       
# Contacts :
* Technique    : [Charif Mahmoudi](mailto:charif.mahmoudi@lacl.fr)
* Opérationnel : [Fabrice Mourlin](mailto:fabrice.mourlin@lacl.fr)
* Commercial   : [Asmae Fatihi](mailto:fasmae@acm.org)

# Publications :
[Mobile Agent for Nomadic Devices](http://www.thinkmind.org/download.php?articleid=mobility_2013_3_30_40065)

# Références :

* [1] Mahmoudi, Charif, Fabrice Mourlin, and Guy-Lahlou Djiken. "Mobile Agent for Nomadic Devices." MOBILITY 2013, The Third International Conference on Mobile Services, Resources, and Users. 2013.
* [2] Burnette, Ed. Hello, Android: introducing Google's mobile development platform. Pragmatic Bookshelf, 2009.
* [3] Whipple, John, William Arensman, and Marian Starr Boler. "A public safety application of GPS-enabled smartphones and the android operating system." Systems, Man and Cybernetics, 2009. SMC 2009. IEEE International Conference on. IEEE, 2009.
* [4] UDOO: Android Linux Arduino in a tiny single-board computer, www.udoo.com Retrieved: mars 2014
* [5] Rachev, Svetlozar T., and Ludger Rüschendorf. Mass Transportation Problems: Volume I: Theory. Vol. 1. Springer, 1998.
* [6] Richardson, Leonard, and Sam Ruby. RESTful web services. O'Reilly Media, Inc., 2008.
* [7] Coifman, Benjamin, et al. "A real-time computer vision system for vehicle tracking and traffic surveillance." Transportation Research Part C: Emerging Technologies 6.4 (1998): 271-288.
* [8] Habib, Irfan. "Virtualization with kvm." Linux Journal 2008.166 (2008): 8.
* [9]  Pepple, Ken. Deploying OpenStack. O'Reilly Media, Inc., 2011.
* [10] Darwin, Peter Bacon, and Pawel Kozlowski. AngularJS web application development. Packt Publishing, 2013.
* [11] Louvel, Jérôme, and Thierry Boileau. "Restlet in action." MEAP Began, Nov (2009).
* [12] Keith, Mike, and Merrick Schincariol. Pro JPA 2. Apress, 2013.
* [13] MySQL, A. B. "MySQL database server." Internet WWW page, at URL: http://www. mysql. com Retrieved: mars 2014
* [14] Chodorow, Kristina. MongoDB: the definitive guide. " O'Reilly Media, Inc.", 2013.
* [15] Brittain, Jason, and Ian F. Darwin. Tomcat: the definitive guide. " O'Reilly Media, Inc.", 2007.
* [16]  Corradi, Antonio, Mario Fanelli, and Luca Foschini. "VM consolidation: A real case based on OpenStack Cloud." Future Generation Computer Systems 32 (2014): 118-127.
* [17]  F. Mourlin, C. Mahmoudi. “Business Process Management with mobile routes”, The 11th ACS/IEEE International Conference on Computer Systems and Applications (AICCSA' 2014), 
* [18]  F. Mourlin, S. Mostadi, and G. L. Djiken "Design of Mobile Services for Embedded Platforms", The Ninth International Conference on Software Engineering Advances, pages 354-36 


                      

