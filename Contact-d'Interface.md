# Objectif
Ce document a pour objectif de décrire le Contact d'Interface (CI) entre la partie serveur (Serveur) et le client embarqué (Client)   

Tout utilisateur non autorisé recevra un 401 - réponse non autorisé à toute la demande.

Toute erreur de serveur interne qui n'est pas due à une mauvaise requête retourne une réponse 500.

# Gestion des contenus

## Lister les contenus disponibles

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks`_**
Méthode | **GET**
Entêtes | `Cache-Control` - peut être utilisé avec la valeur no-cache. 
Réponses | `200 - OK`
Réponses d'erreur | `404 `- La ressource est introuvable. <br> `406 `- La donnée Accepter n'était pas vide et n'était pas un type de support acceptable.
Entêtes Réponse | n/a
Corps Réponse |  eg: `[{url:'/Campaings/1a-1a/Tasks/2b-2b/nomMedia.png', zone:{latitude: '1111.11', longitude:'222.22', radus:'33'} }]`
Commentaire | Lister les URLs de médias disponibles


## Récupérer une ressource media 
Il y a deux façons de récupérer un fichier Media:
### Envoyer les coordonnées de la zone et récupérer directement le media

Ce cas d'utilisation suppose que l'algorithme de résolution du media à diffuser sera exécuté coté serveur

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks/{latitude}/{longitude}`_**
Méthode | **GET**
Entêtes | `Accept` - [Optional] doit être `*/* ou video/* ou image/*`  cela permet de spécifier le type de contenu que le terminal est capable de diffuser. <br>`Tenant` - [Required] pour l'auentification <br> `If-None-Match` - [Optional] permet de vérifier si le media est différent du media qui est présent dans le cache local 
Réponses |   `200 - OK` si aucun entête `If-None-Match` a été spécifié ou si l'entête If-None-Match a été spécifié mais ne correspond pas à la etag actuelle des ressources. <br>`304 - Not Modified` si l'en-tête `If-None-Match` a été spécifiée et correspond à la `Etag` actuelle des ressources. 
Réponses d'erreur | `400` - La syntaxe de la demande était invalide en raison d'un entête `Tenant` manquant ou vide. L'entête de réponse Content-Type sera application/JSON. Le corps de la réponse donnera une raison de l'échec. <br>`404` - La ressource media demandé n'a pas été trouvé. <br>`406` - Le client a fourni un entête `Accept` invalide. 
Entêtes Réponse | `Content-Type - image/*`  ou un type de médias valide correspondant à un media. <br>`Etag `- une représentation de la version actuelle de la ressource (sur la base du contenu de media sur le serveur). 
Corps Réponse | Le contenu du media demandé retourné comme un tableau d'octets.
Commentaire | Permet de récupérer le media correspondant a la zone actuelle 

### récupérer directement le media par son lien direct

Ce cas d'utilisation suppose que le terminal gère l'algorithme de résolution du media en local est demande directement une ressource media parmi les URL retournées par avec la liste des médias disponibles 

Propriété | Détailles 
:-- | :--
Chemin | **_`/Campaings/{campaingId}/Tasks/{TaskId}/{MediaId}`_**
Méthode | **GET**
Entêtes | `Accept` - [Optional] doit être `*/* ou video/* ou image/*`  cela permet de spécifier le type de contenu que le terminal souhaite récupérer. <br>`Tenant` - [Required] pour l'auentification <br> `If-None-Match` - [Optional] permet de vérifier si le media est différent du media qui est présent dans le cache local 
Réponses |  `200 - OK` si aucun entête `If-None-Match` a été spécifié ou si l'entête If-None-Match a été spécifié mais ne correspond pas à la etag actuelle des ressources. <br>`304 - Not Modified` si l'en-tête `If-None-Match` a été spécifiée et correspond à la `etag` actuelle des ressources. 
Réponses d'erreur | `400` - La syntaxe de la demande était invalide en raison d'un entête `Tenant` manquant ou vide. L'entête de réponse Content-Type sera application/JSON. Le corps de la réponse donnera une raison de l'échec. <br>`404` - La ressource media demandé n'a pas été trouvé. <br>`406` - Le client a fourni un entête `Accept` invalide. 
Entêtes Réponse | `Content-Type - image/*`  ou un type de médias valide correspondant à un media. <br>`Etag `- une représentation de la version actuelle de la ressource (sur la base du contenu de media sur le serveur). 
Corps Réponse | Le contenu du media demandé retourné comme un tableau d'octets.
Commentaire | Permet de récupérer le media a un media spécifique 

# Références
Technologie | Référence
:-- | :--
Etag | http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/ <br> http://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.19 <br> https://www.mnot.net/cache_docs/
Image Headers | http://www.httpwatch.com/httpgallery/headers/
Codes HTTP | http://fr.wikipedia.org/wiki/Liste_des_codes_HTTP

 
