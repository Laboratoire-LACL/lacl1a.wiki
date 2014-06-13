# Introduction
## Objectifs
Ce document fournit une vue globale de l’architecture du système, de haut niveau, grâce à un certain nombre de vues qui décrivent les différents aspects du système. Ces vues montrent les décisions significatives prises concernant l’architecture du système qui influenceront la conception.
## Portée
Le document d’architecture logiciel est destiné à l’architecte, aux concepteurs et aux superviseurs du projet. Toute modification sur le document d’architecture du logiciel sera répercutée sur les cas d’utilisation de l’application.
## Références
* Sujet du projet
* Document Vision 1.1
* Modèle des cas d’utilisation
* Cours d’architectures distribuées
* Cours Ingénierie des Systèmes

# Objectif du logiciel
## Contexte
L’objectif du projet LACL1A est d’améliorer l’expérience de transport des personnes. Pour ce faire, on conçoit un dispositif embarqué qui doit équiper les véhicules pour les intégrer à l’internet des objets. Une fois installé et connecté, le dispositif permet aux usagers de profiter des services exposés localement par connexion sans fil directe ou bien accéder à un sous ensemble de ces services par internet. Les services évoluent avec le temps selon la stratégie du gérant du parc de transport et du matériel installé sur le véhicule.

## Besoins fonctionnels
Cette section présente les cas d’utilisation les plus importants pour l’architecture du logiciel (cf. Modèle des cas d’utilisation 1.0). Les cas d’utilisation relatif au moyen de transport que nous avons retenus sont les suivants :


* **CU1** : connexion à internet pour une durée déterminée en fonction du titre de transport
* **CU2** : géolocalisation temps réel des véhicules sur une carte
* **CU3** : notification une fois que le prochain véhicule est à proximité  
* **CU4** : demandes de contrôle (arrêt, ouverture des portes, …) 

Le dispositif contient un périphérique d’affichage qui en deux modèles : Un premier sous forme d’écran en papier électronique adapté pour être installé à proximité de l’usager. Le deuxième est sous forme d’un deux écrans vidéographiques installés au centre du plafond. Le fonctionnement des écrans est cadré par les fonctionnalités suivantes :
* **CU5** : choix du contenu à diffuser sur un périphérique d’affichage parmi une liste préétablie 
* **CU6** : un Client peut s’abonner à distance à cette Passerelle pour suivre son mouvement
* **CU7** : framework d’interaction avec les contenues
* **CU8** : synchronisation distante du contenu
* **CU9** : gestion des campagnes d’affichage
* **CU10** : intégration avec les systèmes des régies publicitaire et éditeurs de contenu.

## Besoins non fonctionnels
Cette section décrit les qualités et les contraintes importantes pour l’architecture du logiciel

### Performance
À cause de la limitation en ressources des systèmes embarqués, il est important de prendre en compte les performances de la partie embarquée de l'application

### Temps de réponse
Le logiciel devra accomplir les fonctions relatives au moyen de transport demandées en un minimum de temps. Ce temps ne devra pas dépasser la seconde sans avertissement. Pour les fonctions qui dépasseraient cette limite, il est impératif d'en avertir l'utilisateur par une boite de dialogue ou vibration, et si possible de le tenir au courant de l'avancée des travaux.

# Structure 
Cette section décrit la structure statique de la vue logique de l’architecture, en montrant les composants, leurs interconnexions et les interfaces offertes par ces composants.
## Vue des couches
Le diagramme suivant représente les couches du logiciel. Nous expliquerons ensuite le rôle de chaque couche.
//TODO
### La couche Interface
Le rôle de cette couche est de fournir une interface à l’utilisateur pour qu’il puisse manipuler les fonctionnalités de la solution. Elle va interagir avec la couche contrôle et va lui transmettre les actions utilisateur et l’appeler en fonction des évènements déclenchés par l’utilisateur.
La couche Interface ne gère que les aspects graphiques de l’application, c’est le niveau le plus haut dans l’architecture du logiciel et c’est la seule couche qui va interagir avec l’utilisateur :
Exemple : Interface « Ecran de demandes d’arrêts ».

### La couche Contrôle
Le rôle de cette couche est de piloter les cas d’utilisation du logiciel. Chaque élément de la couche contrôle (contrôleur) est responsable d’un cas d’utilisation et c’est lui qui gère son fonctionnement. La couche contrôle agit sur 4 niveaux de l’architecture :
* Avec la couche Interface, afin de gérer l’Interface Homme-Machine
* Avec la couche Domaine, afin d’effectuer les traitements sur les objets métier de l’application, c’est-à-dire au niveau interne.
* Avec La couche Client, afin de le notifié du résultat de l’opération effectuée
* Avec La couche Passerelle, afin de déclencher des actions sur le dispositif embarqué
Exemple : Contrôleur « Activer la demande d’arrêt ».

### La  couche Domaine
Le rôle de cette couche est de gérer les composants élémentaires de l’application, c’est-à-dire les objets Métier (ou entités). Chaque composant de cette couche sera responsable d’un élément interne de l’application et possèdera ses propres attributs et méthodes.
Exemple : Entité « Dispositif ».

### La  couche Client
C’est une application Android permettant d’établir une communication entre le Client et une Passerelle. Une fois la connexion établie, le Client peut profiter d’un accès internet via le réseau de la Passerelle après un certain nombre de contrôles systématiques.  Le Client dispose de deux fonctionnalités. La première lui permet d’envoyer des messages texte à la Passerelle, la deuxième lui permet de choisir une Passerelle et de pouvoir la localiser [3] ainsi que de calculer la distance qui le sépare de la Passerelle. Il est a noté que la distance est calculée en fonction d’un parcours prédéfini.
### La  couche Passerelle
Elle joue le rôle de passerelle vers internet pour les Clients qui sont à proximité. Elle est en mouvement et doit être localisée, la localisation est exposée sous forme d’un web service.  La Passerelle est capable de communiquer avec le Serveur afin de récupérer des données telles que son parcours et les contenus multimédias qu’elle doit afficher à des moments précis. Les contenus multimédias sont synchronisés périodiquement. 

