# L'aspirateur

## Traitement

Cette partie permet de télécharger les fichiers HTML, d'en extraire les liens pour trouver de nouvelles pages. Les URL trouvées et les fichiers télécharger sont stockés dans une base de données.

Cet aspirateur est respectueux des sites web et donc les URL sont filtrées par les directives des fichiers robots mis à la racine. Ils sont téléchargés et mis en cache avant d'accéder à d'autre ressource. C'est le tout premier paquet qui a été codé.

Nous ne voulions ni récupéré ni même garder toutes les pages, c'est pourquoi les URL sont filtrées au préalable, ce qui permet de se concentrer que sur un ensemble de site ou bien que servit par le protocole HTTPS. Nous n'avons pas mis en place de système de quotas.

Les fichiers HTML ne sont pas stockés tel quel, mais désérialisés et copiés dans une structure, qui permet de facilement trouver l'entête et le corps. Toutes les balises et leurs attributs sont conservés. Nous souhaiteront à l'avenir ne conserver que version simplifiée du texte en supprimant bon nombre de balises, et ne conserver que les métadonnées et non les contenus de l'entête.

La structure décrite précédemment est utilisée dans la phase d'indexation grâce à des méthodes qui traitent chaque page en récupérant des informations. Ces traitements sont faits de manière séquentielle, mais le chargement des pages se fait concurentiellement.

Dans l'avenir nous souhaiterions pouvoir traiter d'autres formats comme les *favicons*, les flux RSS, les *sitemaps* et éventuellement d'autres formats textuelle comme le PDF.

## Ordonnancement

Nous chargeons toutes les URL précédemment découvertes mais pas encore téléchargées. Nous les regroupons par hôte (protocole, nom de domaine et port) dans un dictionnaire, puis nous démarrons des *Go routines* qui prennent un hôte et téléchargent les URL qu'ils contiennent, puis passe au suivant. S'il n'y en a plus, la *Go routine* s'arrête et s'il n'y a plus aucunes l'aspirateur s'arrête. Mais lorsque l'on télécharge une page, ses URL inconnues sont récupérées, sauvegardées dans la base de donnée et ajoutées dans les hôtes; quand cela est possible, de nouvelles *Go routines* sont lancés.

Ce système permet de télécharger simultanément sur plusieurs sites. De plus une pause est faite entre deux requêtes au même site pour ne pas le surcharger inutilement, ou de se faire bannir. Cette durée d'attente est prise dans la directive du fichier robots, et peut-être bornée. Enfin ce système permet d'être brutalement éteint puis repris en ayant perdu que les requêtes en cours de traitement.
