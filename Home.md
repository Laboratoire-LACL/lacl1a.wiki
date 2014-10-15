# Présentation 
L’application fait suite aux travaux [1] concernant la mobilité d’agents sous Android [2] publiés dans Mobility2013.  L’application a pour objectif la gestion de la diffusion multimédia dans le cadre d’un système complexe. Elle se compose de trois parties distribuées sur des environnements hétérogènes.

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
                      

