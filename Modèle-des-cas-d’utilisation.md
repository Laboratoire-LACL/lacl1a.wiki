# Introduction
## Objectifs
Ce document permet de fixer les limites du système, déterminer les rôles et les grandes catégories d ’ utilisation. Son objectif est de déterminer ce que le système devra faire et mais pas comment il devra le faire. Il exprime un point de vue de l’utilisateur les exigences non fonctionnelles afin de décrire textuellement les interactions.
## Portée
Le document d’architecture logiciel est destiné à l’architecte, aux concepteurs et aux superviseurs du projet. Toute modification sur le document d’architecture du logiciel sera répercutée sur l’architecture logiciel.

# Objectif du logiciel
## Contexte
L’objectif du projet LACL1A est d’améliorer l’expérience de transport des personnes. Pour ce faire, on conçoit un dispositif embarqué qui doit équiper les véhicules pour les intégrer à l’internet des objets. Une fois installé et connecté, le dispositif permet aux usagers de profiter des services exposés localement par connexion sans fil directe ou bien accéder à un sous ensemble de ces services par internet. Les services évoluent avec le temps selon la stratégie du gérant du parc de transport et du matériel installé sur le véhicule.
# Cas D'utilisation
## Diagramme
![Diagram](http://www.heberger-image.fr/data/images/79937_Untitled_Diagram.png)
## Détailles

Cas D'utilisation | Description
:--: | :--
**UC1** | TODO
**UC9** | TODO : ERIC : Description + diag. seq.
##Cas d'utilisation UC9: Création d'une campagne
![title création d'une campagne broswer->broswer: (1) clique "new campaign", nouvelle fenetre d'enregistrement broswer->serveur: (2) remplissage du formulaire et soumission au serveur serveur->mongolabs: (3) envoie des informations sur mongolabs mongolabs->mongolabs: (4) persistance des informations mongolabs->serveur: (5) renvoie l'id de nouvelle campagne serveur->broswer: (6) renvoie toutes les campagnes de l'utilisateur broswer->broswer: (7) affichage de la page d'accueil avec récapitulatif des capagnes](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgY3LDqWF0aW9uIGQndW5lIGNhbXBhZ25lCgpicm9zd2VyLT4AAgc6ICgxKSBjbGlxdWUgIm5ldwAmBmlnbiIsIG5vdXZlbGxlIGZlbmV0cmUgZCdlbnJlZ2lzdHJlbWVudABFCnNlcnZldXI6ICgyKSByZW1wbGlzc2FnZSBkdSBmb3JtdWxhaXJlIGV0IHNvdW1pc3Npb24gYXUgADEHCgA5By0-bW9uZ29sYWJzOiAoMykgZW52b2llIGRlcyBpbmZvcm0AgVIFcyBzdXIgACIJCgAsCQAyDjQpIHBlcnNpc3RlbmMAMxIAKwwAgTYKNSkgcgBvB2wnaWQgZHUAggIGYXUgcHJvamV0AIEiCgCCOgo2ACsKdG91dGVzIGxlcwCCbglzIGRlIGwndXRpbGlzYXRldXIAgnQUNykgYWZmaWNoAIIyBWUgbGEgcACCPQUnYWNjdWVpbCBhdmVjIHJlY2FwaXR1bGF0aWYAghQFY2EAYAYKCg&s=napkin)

Numéro | Description 
:-- | :--
1 | l'utilisateur clique sur le bouton nouvelle campagne.
2 | Il remplit le formulaire de création de campagne et clique sur le bouton enregistrer.
3 | le serveur reçoit les informations et les transfert à son tour à la base de données (mongolbas).
4 | Persistance des informations dans la base de données (BD).
5 | BD retourne l'identifiant (id) de la nouvelle campagne au serveur.
6 | le serveur renvoie toutes les campagnes de l'utilisateur.
7 | le navigateur affiche le récapitulatif de toutes les campagnes de l'utilisateur.

