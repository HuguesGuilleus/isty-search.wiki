# Recherche

## Obtentions des pages

Cette partie est faite dans le paquet `search`. Il prend la requête, la découpe, filtre et normalise les termes avec les fonctions du paquet `index`. Les mots-clé sont ensuite hachés ce qui permet de récupérer les pages associées dans l'index inversé, puis on fusionne ces listes de page, ce qui est possible, car ces listes sont triées par l'identifiant des pages. Pour l'instant le nombre d'occurrence n'est pas pris en compte. Ensuite les pages sont triées selon leur PageRank calculé lors de l'indexation. Pour finir, il suffit de récupérer les informations à partir du cache pour afficher le titre, l'URL et une description de la page.

À l'avenir, le nombre d'occurrence des mots devra être pris en compte dans l'ordre des pages.

## Affichage

Nous avons fait un petit serveur web qui affiche soit la page d'accueil avec une barre de recherche soit la page de résultats.

Au lieu d'utiliser des modèles ou bien de coder en dur les balises HTML, nous avons choisi de créer notre propre système ou l'on écrit l'arborescence des balises. Ensuite cette structure en encodée automatiquement en HTML et envoyée au client. Cela permet de générer une page web clairement, directement minifié. À l'avenir nous voudrions aussi pouvoir minifier les balises CSS.

Pour de développer efficacement cette partie, nous avons constitué une fausse base de données ne contenant que le mot *«word»* et qui renvoie des fausses pages. Le but est de pouvoir redémarrer rapidement le serveur lorsque l'on modifie le design et que l'on souhaite le tester.

Bien que l'on prenne en charge le numéro de la page de résultat, il n'y a pas encore de boutons pour passer à la page précédente tout comme l'affichage des termes de la requête. De plus nous aurions aimé pouvoir voir le contenu des pages en cache, les pages associées à un mot et surtout la liste des pages trouvées pour un site web donné.
