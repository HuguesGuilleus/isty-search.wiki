# Indexation

Cette partie est chargée d'établir des listes permettant par la suite de trouver les pages en liens avec des mots-clés. Pour cela nous établissons un index inversé et un score associé à chaque page avec PageRank.

## Traitement

Les données de l'index inversé et le score du PageRank sont conservés dans deux base de données décrit dans la section suivante.

### Index inversé

C'est un dictionnaire associant à chaque *mot* la liste des pages qui le contiennent avec à chaque fois le nombre d'occurrence. Il s'agit de l'ensemble de données le plus gros que nous ayons eu à traiter dans ce projet. Nous craignons que sur des plus gros corpus que ceux manipulés pour le moment (quelques milliers de pages) l'index ne tiennent plus en mémoire et il sera nécessaire d'utiliser des systèmes beaucoup plus complexe.

Pour chaque liste de page associé à un mot, les pages sont classées par ordre croissant de leur identifiant (sha256 pour rappel). Cet ordre n'a pas de sens en soit, mais il est très simple et il permet de fusionner deux listes en les parcourant en simultanés dans la partie recherche.

Nous n'avons pas eu le temps de faire une vraie normalisation, mais nous mettons en minuscule. De plus nous ignorons les mots de strictement moins de 3 lettres ou les mots composés que de la même lettre (étonnamment nous avons trouvé beaucoup d'occurrence de *ffffffff...*, nous ne savons pas pourquoi). De plus la place des mots (dans un titre, ou bien en pied de page par exemple) n'est pas prise en compte dans le nombre d'occurrence.

### PageRank

C'est un score associé à chaque page indiquant si elle est citée par d'autres pages. Plus le score d'une page p est élevé, plus les pages que p cite auront un score élevé.

Le calcule peut-être modélisé par un produit matrice de lien multiplié au vecteur de score. Mais conserver en mémoire la matrice extrêmement creuse n'est pas du tout optimisé. En effet une page ne va citer que quelques centaines d'autres pages, sur les milliers du corpus, ici pris sur le même site donc plus lié que des pages aléatoires du World Wide Web. Donc nous conservons qu'une liste d'adjacences et le vecteur de score.

Ce calcul prend en compte les chaîne de redirections vers des pages connus. Jusqu'à 10 étapes de redirection sont pris en charge.

### Autres traitements

Deux autres traitements ont été faits. Le premier est un simple compteur de page, il a été créé pour tester sur le vrai jeu de donnée que le système de traitement fonctionnait correctement. Depuis il a été retiré, car ces informations peuvent être simplement récupérées par les statistiques de la base de donnée.

Un autre traitement est un compteur du nombre d'occurrence d'un mot dans le corpus. Il sert à obtenir quelques statistiques du vocabulaire. Il est possible que les résultats soit conservés à l'avenir pour la partie de recherche. La récupération des mots utilise les mêmes fonctions que pour l'index inversé.
