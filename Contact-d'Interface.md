# Objectif
Ce document a pour objectif de décrire le Contact d'Interface (CI) entre la partie serveur (Serveur) et le client embarqué (Client)   

Tout utilisateur non autorisé recevra un 401 - réponse non autorisé à toute la demande.

Toute erreur de serveur interne qui n'est pas due à une mauvaise requête retourne une réponse 500.

# Principe de fonctionnement 

## Échange client serveur basé sur un cache Web 
Un cache Web se tient entre un serveur Web et un client, Le cache se positionne dans un niveau architectural et observe le va-et-vient des requêtes en enregistrant pour lui-même des copies des réponses — comme des pages HTML, des images et des fichiers. Par la suite, si une autre requête pour la même adresse URL se présente , il pourra utiliser la réponse qu'il détient au lieu de la réclamer à nouveau au serveur original.

On utilise des caches Web pour deux raisons principales :

*  Pour réduire le temps d'attente de la réponse du serveur original. Le Web semble plus réactif.
*  Pour réduire le trafic des réseaux. Puisqu'on réutilise les contenus, la bande passante consommée par le client est réduite.

## Diagramme de séquence  
![title Accès au contenu  media note right of Afficheur: Écran multimédia ou E-papier  Terminal->Serveur: Requête d'un Media  Serveur->Serveur: Vérification si la ressource \na été modifiée opt Si vérification est déléguée au serveur     Serveur->Serveur: Vérification des coordonnées du terminal     Serveur->Serveur: Choix du media approprié end alt 200 - OK     Serveur->Terminal: Etag header \n Le contenu du media demandé retourné comme un tableau d'octets.     Terminal->Afficheur: Afficher l'image téléchargée. else 304 - Not Modified     Serveur->Terminal: Etag header     Terminal->Afficheur: Afficher l'image depuis le cache local end ](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQWNjw6hzIGF1IGNvbnRlbnUgIG1lZGlhCm5vdGUgcmlnaHQgb2YgQWZmaWNoZXVyOiDDiWNyYW4gbXVsdGltw6lkaWEgb3UgRS1wYXBpZXIgClRlcm1pbmFsLT5TZXJ2AC4FUmVxdcOqdGUgZCd1biBNZWRpYSAKABcHABwLVsOpcmlmaWNhdGlvbiBzaSBsYSByZXNzb3VyY2UgXG5hIMOpdMOpIG1vZGlmacOpZQpvcHQgU2kgdgAsDWVzdCBkw6lsw6lndcOpZSBhdSBzAIEEBgogICAgAFggZGVzIGNvb3Jkb25uw6llcyBkdSB0AIFNBwAqF0Nob2l4IGR1AII1BiBhcHByb3ByacOpCmVuZAphbHQgMjAwIC0gT0sAdA4AgiMIOiBFdGFnIGhlYWRlciBcbiBMZQCDBgkATQlkZW1hbmTDqSByZXRvdXJuw6kgY29tbWUgdW4gdGFibGVhdSBkJ29jdGV0cy4AgWUFAIMACgCDNAsAg0MHciBsJ2ltYWdlIHQAgiYFY2hhcmfDqWUuCmVsc2UgMzA0IC0gTm90IE0AgmgFZWQAgRcjAEorZGVwdWlzIGxlIGNhY2hlIGxvY2FsAIIpBQ&s=napkin)


# Gestion des contenus
Vous pouvez gérer l'ensemble des contenus media depuis un ordinateur ou un terminal, grâce aux services offerts par le serveur.
Il est possible d'importer les contenus enregistrés sur serveur vers un terminal, mais également lister les fichiers de votre disponible sur votre serveur.

Profitez de vos contenus partout, à tout moment et depuis n'importe quel Terminal autorisé. Vous pouvez lister et récupérer à distance vos photos, vos vidéos ou vos documents stockés sur le serveur ou sur un espace de stockage en ligne (Cloud) a la condition que les contenus soient enregistrés sur la plateforme dans le cadre d'une campagne . 

## Lister les contenus disponibles
Nous allons voir ici comment afficher la liste des media.
Afin de récupérer un flux Json contenant l'ensemble des médias nous devons utiliser la méthode qui est décrite dans le tableau suivant :

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks`_**
Méthode | **GET**
Entêtes | `Cache-Control` - peut être utilisé avec la valeur no-cache. 
Réponses | `200 - OK`
Réponses d'erreur | `404 `- La ressource est introuvable. <br> `406 `- La donnée Accepter n'était pas vide et n'était pas un type de support acceptable.
Entêtes Réponse | n/a
Corps Réponse |  eg: `[{url:'/Campaings/1a-1a/Tasks/2b-2b/nomMedia.png',type: 'image/png', zone:{latitude: '1111.11', longitude:'222.22', radus:'33'} }]`
Commentaire | Lister les URLs de médias disponibles


## Récupérer une ressource media 
Il y a deux façons de récupérer un fichier Media:
### Envoyer les coordonnées de la zone et récupérer directement le media

Ce cas d'utilisation suppose que l'algorithme de résolution du media à diffuser sera exécuté coté serveur

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks/{latitude}/{longitude}`_**
Méthode | **GET**
Entêtes | `Accept` - [facultatif] doit être `*/* ou video/* ou image/*`  cela permet de spécifier le type de contenu que le terminal est capable de diffuser. <br>`Tenant` - [Required] pour l'auentification <br> `If-None-Match` - [facultatif] permet de vérifier si le media est différent du media qui est présent dans le cache local 
Réponses |   `200 - OK` si aucun entête `If-None-Match` a été spécifié ou si l'entête If-None-Match a été spécifié mais ne correspond pas à la etag actuelle des ressources. <br>`304 - Not Modified` si l'en-tête `If-None-Match` a été spécifiée et correspond à la `Etag` actuelle des ressources. 
Réponses d'erreur | `400` - La syntaxe de la demande était invalide en raison d'un entête `Tenant` manquant ou vide. L'entête de réponse Content-Type sera application/JSON. Le corps de la réponse donnera une raison de l'échec. <br>`404` - La ressource media demandé n'a pas été trouvé. <br>`406` - Le client a fourni un entête `Accept` invalide. 
Entêtes Réponse | `Content-Type - image/*`  ou un type de médias valide correspondant à un media. <br>`Etag `- une représentation de la version actuelle de la ressource (sur la base du contenu de media sur le serveur). 
Corps Réponse | Le contenu du media demandé retourné comme un tableau d'octets.
Commentaire | Permet de récupérer le media correspondant a la zone actuelle 

### Récupérer directement le media par son lien direct

Ce cas d'utilisation suppose que le terminal gère l'algorithme de résolution du media en local est demande directement une ressource media parmi les URL retournées par avec la liste des médias disponibles 

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks/{TaskId}/{MediaId}`_**
Méthode | **GET**
Entêtes | `Accept` - [facultatif] doit être `*/* ou video/* ou image/*`  cela permet de spécifier le type de contenu que le terminal souhaite récupérer. <br>`Tenant` - [Required] pour l'auentification <br> `If-None-Match` - [facultatif] permet de vérifier si le media est différent du media qui est présent dans le cache local 
Réponses |  `200 - OK` si aucun entête `If-None-Match` a été spécifié ou si l'entête If-None-Match a été spécifié mais ne correspond pas à la etag actuelle des ressources. <br>`304 - Not Modified` si l'en-tête `If-None-Match` a été spécifiée et correspond à la `etag` actuelle des ressources. 
Réponses d'erreur | `400` - La syntaxe de la demande était invalide en raison d'un entête `Tenant` manquant ou vide. L'entête de réponse Content-Type sera application/JSON. Le corps de la réponse donnera une raison de l'échec. <br>`404` - La ressource media demandé n'a pas été trouvé. <br>`406` - Le client a fourni un entête `Accept` invalide. 
Entêtes Réponse | `Content-Type - image/*`  ou un type de médias valide correspondant à un media. <br>`Etag `- une représentation de la version actuelle de la ressource (sur la base du contenu de media sur le serveur). 
Corps Réponse | Le contenu du media demandé retourné comme un tableau d'octets.
Commentaire | Permet de récupérer le media a un media spécifique 




# Gestion des campagnes
Vous pouvez gérer l'ensemble des campagnes depuis un ordinateur grâce aux services offerts par le serveur. 

## Lister les campagnes disponibles
Nous allons voir ici comment afficher la liste des campagnes.
Afin de récupérer un flux Json contenant l'ensemble des campagnes nous devons utiliser la méthode qui est décrite dans le tableau suivant :

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings`_**
Méthode | **GET**
Entêtes | `Cache-Control` - peut être utilisé avec la valeur no-cache. 
Réponses | `200 - OK`
Réponses d'erreur | `404 `- La ressource est introuvable. <br> `406 `- La donnée Accepter n'était pas vide et n'était pas un type de support acceptable.
Entêtes Réponse | n/a
Corps Réponse |  eg: `[{latitude: '1111.11', longitude:'222.22', radius:'33', status: 'ENCOURS', nom:'C1'}]`
Commentaire | Lister les campagnes disponibles


## Récupérer les détailles d'une campagne
Afin de récupérer un flux Json contenant les détailles d'une campagne nous devons utiliser la méthode qui est décrite dans le tableau suivant :

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/`_**
Méthode | **GET**
Entêtes | `Cache-Control` - peut être utilisé avec la valeur no-cache. 
Réponses | `200 - OK`
Réponses d'erreur | `404 `- La ressource est introuvable. <br> `406 `- La donnée Accepter n'était pas vide et n'était pas un type de support acceptable.
Entêtes Réponse | n/a
Corps Réponse |  eg: `{latitude: '1111.11', longitude:'222.22', radius:'33', status: 'ENCOURS', nom:'C1'}`
Commentaire | Récupérer les détailles d'une campagne


## Enregistrer une nouvelle campagne
Afin d'enregistrer une campagne, nous devons utiliser la méthode qui est décrite dans le tableau suivant :

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/`_**
Méthode | **POST**
Entêtes | `Cache-Control` - peut être utilisé avec la valeur no-cache. 
Réponses | `200 - OK`
Réponses d'erreur | `404 `- La ressource est introuvable. <br> `406 `- La donnée Accepter n'était pas vide et n'était pas un type de support acceptable.
Entêtes Réponse | n/a
Corps Requête |  eg: `{latitude: '1111.11', longitude:'222.22', radius:'33', status: 'ENCOURS', nom:'C1'}`
Commentaire | Enregistrement  d'une campagne



# Glossaire

# Glossaire
## Conventions
* **Client** - Application client.
* **Statut** - Code HTTP pour les status de réponse.
* Toutes les réponses possibles sont énumérés sous la rubrique «réponses» pour chaque méthode. Une seule réponse est émise par le serveur suite à chaque requête.
* Tous réponse sont au format JSON ou bien MIME.
* Tous les paramètres de la requête sont obligatoires à moins explicitement marqué comme [facultatif]

## Codes de statut
Tous les codes de statut sont des codes de statut HTTP standard. Ceux ci-dessous sont utilisés dans cette API.

* 2XX - Succès d'un certain type
* 3XX - Ressource gérée par un cache
* 4XX - Une erreur s'est produite au niveau client
* 5XX - Une erreur s'est produite au niveau serveur

Code du statut | Description
:--: | :--
200 | OK
201 | Connecté
202 | Demande acceptée et ajouté à la file d'attente pour exécution
304 | Document non modifié depuis la dernière requête
400 | Mauvaise demande
401 | Échec de l'authentification
403 | interdit
404 | Ressource introuvable
405 | Méthode non autorisée
409 | conflit
412 | condition Échec
413 | Requête trop grande
500 | Erreur interne du serveur
501 | non mise en œuvre
503 | service non disponible

# Références
Technologie | Référence
:-- | :--
Etag | http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/ <br> http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.19 <br> https://www.mnot.net/cache_docs/
Image Headers | http://www.httpwatch.com/httpgallery/headers/
Codes HTTP | http://fr.wikipedia.org/wiki/Liste_des_codes_HTTP

 
