Le fichier collection_hal.js contient un certain nombre de primitives écrites en Javascript pour manipuler des objets sur la plateforme HAL : 

# Fonctions concernant l'utilisateur actuellement connecté sur HAL
`currentUser.is_connected()`
> Retourne un booléen à vrai si l'internaute s'est déjà authentifié sur la plateforme HAL, faux sinon.
>
> _Cette fonction est utilisée par la page ma_biblio.html (menu Exporter de la collection HAL)._

`currentUser.screen_name()`
> Retourne le texte qui est affiché en haut à droite de l'écran lorsque l'utilisateur est connecté (ou chaîne vide sinon)
> Attention: ce n'est pas nécessairement son nom (car ce champ est personnalisable via la rubrique "mon profil")

`currentUser.retrieve(callback)`
> Effectue une requête HTTP afin de récupérer les informations suivantes : currentUser.firstname, currentUser.lastname, currentUser.login, currentUser.idhal_s, currentUser.email, currentUser.title (ces variables sont utilisables au sein de la fonction callback qui est appelée à l'issue de cette requête HTTP)
>
> _Cette fonction est utilisée par la page ma_biblio.html (menu Exporter de la collection HAL)._

`currentUser.retrieve_idhal(callback)`
> Effectue une requête HTTP afin de récupérer les informations suivantes : currentUser.idhal_i, currentUser.idhal_s (ces variables sont utilisables au sein de la fonction callback qui est appelée à l'issue de cette requête HTTP)

# Fonctions concernant les auteurs

`getMembresLabo(callback_success, callback_error)`
> Effectue une requête AJAX sur la base de données "Ressources Humaines" du laboratoire pour récupérer la liste des membres du laboratoire. (Attention: doit obligatoirement opérer sur une URL commençant par http**s**://...)
>
> En cas de succès, la fonction callback_success() est appelée, avec en paramètre la liste des membres du laboratoire.
> Cette liste (sous la forme d'un tableau JSON), doit obligatoirement contenir au minimum les champs suivants : nom et prénom. Il est recommandé de fournir également le champ idhal_s (au moins pour ceux qui possèdent un idhal). Les champs date_arrivee et date_depart sont optionnels (ils doivent comporter une date au format ISO, c'est à dire "AAAA-MM-JJ", et permettent alors de distinguer les membres actuels des membres passés).
>
> En cas d'erreur, la fonction callback_error() est appelée, avec en paramètre la valeur -1
>
> Note: si vous ne souhaitez pas interroger de base de données RH via une requête AJAX, vous devrez alors modifier le corps de cette fonction pour qu'elle récupère la liste des membres du laboratoire depuis une autre source de données. Vous pourriez par exemple remplacer cette requête AJAX par un tableau JSON statique, stocké en dur dans un fichier "membres_de_mon_labo.js" que vous déposeriez dans les ressources de votre Collection HAL (au même endroit que le fichier collection_hal.js) ; auquel cas la fonction getMembresBCL() devrait se contenter de retourner ce tableau JSON. 
>
> _Cette fonction est utilisée par la page formes_auteurs.html (menu d'administration de la collection HAL)._

`getIdHAL(nom_de_la_collection, author_full_name, callback_success, callback_error)`
> _Fonction typiquement utilisée pour récupérer l'idhal de la personne actuellement connectée sur la plateforme HAL._
> 
> Effectue une première requête AJAX sur la collection HAL "nom_de_la_collection" pour y rechercher un auteur dont le nom complet est "author_full_name".
> 
> En cas de réussite, la fonction callback_success() ne retourne que l'idhal textuel (l'idhal numérique retourné est alors -1, et si on en a vraiment besoin, il faut refaire une deuxième requete AJAX dans la foulee pour le récuperer à partir de l'idhal textuel).
> 
> En revanche, si cette forme auteur n'est pas trouvée parmi les formes auteurs de la collection (liste qui inclut donc en toute logique tous les membres publiants du laboratoire), une nouvelle requête AJAX est effectuée, mais cette fois-ci sur l'ensemble des dépôts de la plateforme HAL.
> 
> Si la requête ne retourne qu'un seul idhal associé à la (ou les) forme(s) auteur "author_full_name", la fonction callback_success() est appelée avec l'idhal au format numérique comme première paramètre, et l'idhal au format texte comme deuxième paramètre.
> 
> Dans le cas d'homonymies (plusieurs formes auteurs associées à des idhal différents), la fonction callback_error() est appelée avec -9 comme paramètre.
> 
> Si aucun résultat (aucune forme auteur "author_full_name" qui soit associée à un idhal), la fonction callback_success() est appelée avec 0 comme premier paramètre (idhal numérique) et "author_full_name" comme second paramètre (en lieu et place de l'idhal au format texte).
> 
> En cas de gros problème lors des requêtes AJAX (problème de connexion réseau ou autre), la fonction callback_error() est appelée avec comme paramètre un code d'erreur compris entre -1 et -4.
> 
> _Cette fonction est utilisée par la page ma_biblio.html (menu Exporter de la collection HAL)._

`searchFormeAuteur(criteres, callback_success, callback_error, limit)`
> Recherche des formes auteurs dans le référentiel AuréHAL et retourne toutes leurs propriétés.
> Attention: certaines des formes auteurs retournées peuvent très bien n'être associées à aucune référence bibliographique
> (scenario classique: références bibliographiques supprimées mais forme auteur conservée car rattachée à un idhal...)
> C'est donc la bonne fonction à utiliser pour avoir l'exhaustivité des formes auteurs.
> Qui plus est, contrairement à getFormesAuteurs(), cette fonction permet de récupérer l'idhal associé à chaque forme auteur.
>
> Le paramètre criteres doit contenir un objet avec les différents critères souhaités parmi : id, idhal, prenom, nom, email, fullname, structure, status, text (il faut au moins spécifier un critère).
> Exemples : criteres = {prenom: "alain", nom: "nonyme"}
>            criteres = {id: 12345}
> Si plusieurs critères sont précisés, ils seront concaténés avec un ET logique.
> Le critere "text" est un critère fourre-tout qui cherche dans tous les champs (cf. la doc de l'API du référentiel auteur)
> Chaque fois que cela est possible, mieux vaut utiliser la combinaison prenom+nom plutôt que fullname.
> La structure peut être un identifiant numérique (structureId_i) ou un nom (structure_s), mais les acronymes ne sont pas acceptés.
> Pour l'email, il est possible de donner "@domaine.com" pour rechercher tous les emails d'un domaine,
> ou bien "un_email@domaine.com" pour rechercher un email bien particulier.
> En revanche il n'est PAS possible de recherche une partie d'un email (dans HAL, les emails sont hashés en MD5, et on ne peut donc pas faire de recherche approximative, sauf sur la partie nom de domaine)
>
> _Cette fonction est utilisée par les pages idhals.html et chercher_forme_auteur.html (menu Admin de la collection HAL)._

`getFormesAuteurs(nom_collection, id_structures, callback_success, callback_error)`
> Récupère la liste des formes auteurs d'une collection (ou bien la liste des formes auteurs qui sont membres d'un laboratoire possédant une collection)
> 
> Le parametre id_structures est facultatif : il s'agit d'un tableau d'identifiants de structures. S'il est présent, ne seront pris en compte que les formes auteurs affiliées à l'une de ces structures. Cela permet de filtrer les coauteurs qui ne sont pas membres de ce laboratoire. Ex : id_structures = [199944, 107319] 
> 
> Une requête AJAX est effectuée sur la collection HAL "nom_collection" et en cas d'erreur, la fonction callback_error() est appelée avec un code d'erreur -1 ou -2.
> 
> En cas de succès, la fonction callback_success() est appelée avec la liste des formes auteurs comme paramètre.
> 
> _Cette fonction est utilisée par la page formes_auteurs.html (menu d'administration de la collection HAL)._

`getFirstnameLastname(fullname, idhal_s, callback_function)`
> Retourne séparément le prénom et le nom de famille à partir de fullname (nom complet)
> 
> La fonction callback_function() sera appelée avec 3 paramètres : prénom, nom, et méthode utilisée (voir ci-dessous) pour récupérer ces informations : 
> * 2 == méthode optimale, sans faire de requête AJAX sur AureHal (très fiable),
> * 1 == requête AJAX fiable, basée sur l'idhal
> * 0 == requête AJAX peu fiable, basée sur le nom complet (risque d'homonymies)
> * nbre négatif == la requête AJAX a échoué, on utilise en dernier recourt une méthode vraiment très peu fiable (c'est du best-effort). Plus précisément, -3 = la requête AJAX n'a envoyé que des résultats non pertinents -2 = la requête AJAX n'a retourné aucun résultat, -1 = erreur AJAX lors de la requête.
> 
> Méthode optimale : lorsque le nom complet ne contient qu'un seul espace, cet espace est considéré comme le séparateur entre le prénom et le nom, et dans ce cas précis aucune requête AJAX vers l'API de AureHal n'est déclenchée, par conséquent idhal_s n'est pas requis et la fonction retourne immédiatement timeoutID (juste un entier) à la place d'un objet de type jqXHR. Si vous voulez être certains de déclencher cette optimisation lors d'un appel à getFirstnameLastname(), vous pouvez éventuellement mettre des '+' pour introduire des espaces à l'intérieur du prénom ou du nom de famille (les + seront considérés comme des caractères d'échappement pour signifier un espace au sein du prénom ou du nom).
> 
> Méthode non optimale : une requête AJAX est effectuée sur l'API de AureHal (basée sur l'idHal si idhal_s est fourni, ou sinon à défaut basée sur le fullname)
> 
> Lorsque idhal_s n'est pas fourni lors de l'appel à cette fonction OU lorsque la requête AJAX échoue, cette fonction fera de son mieux pour retourner un résultat correct mais cela est susceptible d'entraîner des erreurs ou des approximations (certains noms risquent d'être mal découpés, en particulier lorsque la requête AJAX retourne des homonymes).
> 
> _Cette fonction est utilisée par la page ma_biblio.html (menu Exporter de la collection HAL)._

# Fonctions concernant les autres référentiels de AuréHAL

`getHALUser(critere, callback_success, callback_error)`
> Recherche un compte utilisateur HAL (et non pas une forme auteur !) sur la base d'un critere de recherche (nom, prénom, email, login, ou user_id).
> Note: pour les recherches par nom+prénom, attention à bien utiliser l'ordre (et la syntaxe) "NOM prenom" (sinon le resultat ne sera pas garanti.), i.e. ne pas mettre d'accents, et mettre le nom de famille en premier.
>
> _Cette fonction est utilisée par la page comptes_utilisateur.html (menu Admin de la collection HAL)._

`getHALUserStats(user_id, callback_success, callback_error, collection)`
> Retourne des statistiques concernant les dépôts HAL effectués par un compte utilisateur (user_id), à savoir : total du nbre de dépôts réalisés dans HAL, date et heure du premier et du dernier dépôt, et liste de toutes les dates auxquelles un ou plusieurs dépôts ont été réalisés par cet utilisateur
> Note: en cas de besoin, le user_id peut être obtenu via un appel à la fonction getHALUser().
>
> _Cette fonction est utilisée par la page comptes_utilisateur.html (menu Admin de la collection HAL)._

`getJournalID(journal_name, callback_success, callback_error, original_journal_name)`
> Effectue une requête AJAX dans le référentiel des revues pour rechercher la revue dont le nom est "journal_name", et tente de récupérer son journal_id. En cas de réussite, la fonction callback_success() est appelée avec comme paramètres le journal_id suivi du nom de la revue tel qu'il a été donné lors de l'appel à getJournalID(), suivi d'un tableau contenu les réponses retournées par l'API du référentiel des revues.
> 
> Le dernier paramètre (original_journal_name) est facultatif : il sert à retourner, lors de l'appel à callback_success(), un nom de revue différent de celui qui a été passé en paramètre dans journal_name.
> 
> La recherche dans le référentiel des revues est effectuée en "best-effort" : 
> 1. on essaye de trouver une correspondance exacte sur le champ title_s
> 2. à défaut, on essaye de trouver une correspondance qui ne tient pas compte de la casse ni des accents (sur le champ title_s)
> 3. à défaut, on fait la même chose que 2. mais sur le champ titleAbbr_s (nom abrégé de la revue)
> 4. à défaut, on recherche dans le référentiel toutes les revues dont le nom **contient** journal_name (en ne tenant pas compte de la casse ni des accents)
> 5. à défaut, on extrait dans journal_name uniquement la partie qui contient l'acronyme de la revue (par ex. si journal_name contient "JLC : Journal of Language Contact", on extrait ici "JLC" comme acronyme de la revue) et on refait les points 1 à 4 ci-dessus mais uniquement sur cet acronyme.
> 6. à défaut, on supprime dans journal_name tout ce qui se trouve entre parenthèses (par ex. si journal_name contient "Journal of Language Contact (JLC)", on se retrouve alors ici avec seulement "Journal of Language Contact") et on refait les points 1 à 4 ci-dessus mais uniquement sur cette sous-chaine.
> 7. à défaut, on supprime dans journal_name tout ce qui se trouve après un ":" (par ex. si journal_name contient "Corpus : la revue de linguistique de corpus", on se retrouve alors ici avec seulement "Corpus") et on refait les points 1 à 4 ci-dessus mais uniquement sur cette sous-chaine.
> 8. à défaut, on supprime dans journal_name tout ce qui se trouve après un "-" ou un "/" (par ex. si journal_name contient "Corpus / la revue de linguistique de corpus", on se retrouve alors ici avec seulement "Corpus") et on refait les points 1 à 4 ci-dessus mais uniquement sur cette sous-chaine.
> 9. à défaut, si on n'a toujours rien trouvé (décidément !), la fonction callback_success() est appelée avec 0 comme premier paramètre (journal_id) et comme second paramètre, le nom de la revue tel qu'il a été donné lors de l'appel à getJournalID().

`getStructures(query, callback_success, callback_error)`
> Effectue une requête AJAX dans le référentiel des structures avec comme critère de recherche "query".
> 
> En cas de succès, un arbre hiérarchique (ou une forêt d'arbres) contenant l'ensemble des structures et sous-structures correspondant au critère(s) demandé(s) est généré, puis la fonction callback_success() est appelée avec comme paramètres : un tableau des réponses retournées par l'API du référentiel des structures ; un index (clés/valeurs) de toutes les structures retournées ; l'arbre (ou la forêt) généré ; ainsi que la requête d'origine ("query") qui a permis d'en arriver-là.
> 
> _Cette fonction est utilisée par la page sous_structures.html (menu d'administration de la collection HAL)._

# Autres fonctions utilitaires

`getCurrentLanguage(defaultLanguage)`
> Retourne le code ISO de la langue actuellement sélectionnée dans l'interface de HAL (fr / en / es).
> Le paramètre defaultLanguage permet de spécifier un code ISO par défaut à utiliser lorsque la détection a échoué.
 
`writeStructures(structures, level, lang)`
> Génère le code source HTML correspondant à un arbre hiérarchique (ou une forêt d'arbres) de structures et sous-structures.
> 
> Typiquement, le scenario d'utilisation est le suivant : on appelle getStructures() afin de rechercher des structures dans le référentiel de HAL (cf. ci-dessus la description de cette fonction). Cette fonction construit un arbre (ou une forêt) et appelle ensuite une callback_success() qui se charge à son tour d'appeler writeStructures() avec cet arbre (ou cette forêt) passé dans le paramètre "structures".
> 
> Le paramètre "level" doit toujours être 0 (il sert uniquement en interne, car cette fonction est récursive)
> 
> Le paramètre "lang" permet de choisir si on veut la version en français ("fr") ou la traduction en anglais ("en").
> 
> _Cette fonction est utilisée par la page sous_structures.html (menu d'administration de la collection HAL)._

`removeDiacritics()`
> Permet de supprimer tous les diacritiques Unicode (accents, ligatures, etc.) afin de faire une comparaison de chaînes de caractères qui ne tienne pas compte des accents ou de la présence/absence d'une ligature (boeuf, oeuf, laeticia, etc.)

`is_empty_json_response(ajax_url, ajax_request, callback_success, callback_error)`
> Effectue une requête AJAX puis appelle la fonction success_callback avec un parametre booleen qui vaut vrai si la requete AJAX a retourné un tableau vide, faux sinon.
> 
> En cas d'erreur, la fonction error_callback est appelée en lieu et place de success_callback