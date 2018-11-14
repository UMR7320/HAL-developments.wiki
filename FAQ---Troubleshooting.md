# BCL_Collection/ (collection HAL)

## Je n'arrive pas à utiliser la fonction "Exporter ma bibliographie" (ça me dit "erreur -3") ##

Pour utiliser la fonction d'export individuel de la bibliographie, nous exigeons que la personne aie créé son idhal (afin de fiabiliser le résultat obtenu).

Si la personne n'a pas créé son idhal, ou si le javascript n'a pas réussi à obtenir l'idhal de la personne actuellement connectée sur la plateforme HAL, il y a une erreur qui est affichée.

Malheureusement le CCSD ne nous fournit pas pour le moment de moyen simple et fiable pour récupérer l'idhal de la personne actuellement connectée, donc en attendant, la récupération de l'idhal est basée sur une bidouille javascript qui récupère le nom du compte utilisateur (qui est affiché en haut à droite de l'écran), tente de retrouver où se situe la limite entre le prénom et le nom, puis fait ensuite un appel à l'API de HAL pour rechercher toutes les formes auteurs ayant ce nom et ce prénom et qui sont associées à un idhal, et si par miracle il n'y a pas d'homonymes, et que tout se passe bien, on arrive à récupérer alors l'idhal de la personne connectée. Autant dire que parfois, cela peut ne pas fonctionner comme prévu...

Si pour vous cela n'a pas fonctionné, cela peut-être que :
- vous n'avez pas mis comme nom d'utilisateur (lors de la création de votre compte HAL) le même prénom/nom que dans vos formes auteurs (exemples : nom de jeune fille versus nom d'usage, ou bien initiale versus prénom complet)
- vous avez un nom complet (prénom + nom) qui comportent plusieurs espaces, et du coup le script n'a pas réussi à identifier où se trouve la limite entre le prénom et le nom (exemple : "jean paul de la rivière", ou encore "pierre aurélien georges")
- il y a un homonyme (une forme auteur associée à un autre idhal que le votre, et qui est homonyme du prénom/nom que vous avez saisi lors de la création de votre compte)
- dans le profil de votre compte utilisateur HAL, vous avez renseigné un nom d'utilisateur public qui n'est pas votre "prénom nom". => Vous devez retourner dans "Modifier mon profil" et modifier le champ "Votre nom dans HAL (Comment devons-nous vous appeler sur le site et dans les courriels ?)" pour y mettre votre prénom suivi de votre nom (séparés par un espace).


Envoyez-moi par email une capture d'écran sur laquelle on peut voir le nom du compte utilisateur HAL tel qu'il s'affiche en haut à droite de l'écran (en lieu et place du bouton "connexion") et je vous dirais exactement pourquoi cela ne fonctionne pas avec votre compte.
