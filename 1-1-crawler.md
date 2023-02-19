# L'aspirateur

Cette partie permet de télécharger les fichiers HTML, d'en extraire les liens pour trouver de nouvelles pages. Les URL trouvées et les fichiers télécharger sont stoqués dans un système de base de données.

Cet aspirateur est respectueux des sites web et donc les URL sont filtrées par les directives des fichiers robots mis à la racine. Ils sont téléchargés et mis en cache avant d'accèder à d'autre ressource. C'est le premier paquet qui a été codé.

Nous ne voulions ni récupéré ni même garder toutes les pages, c'est pourquoi les URL sont filtrées au prélable, ce qui permet de se concentrer que sur un ensemble de site ou bien que servit avec le protocole HTTPS. Nous n'avons pas mis en place de système de quotas.

Les fichiers HTML ne sont pas stoqués tel quel, mais désérialisés est copiés dans une structure, qui permet de facilement trouver l'entête et le corps. Toutes les balises et leur attribus sont conservés. Nous souherions à l'avenir ne conserver que version simplifié du texte en supprimant bon nombre de balises, et ne conserver que les métadonnées et non le contenus de l'entête.

## Ordonancement

Nous chargeons toutes les URL précédament découvertes mais pas encore  téléchargées. Nous les regroupons par hôte (prtocole, nom de domaine et port) dans une *map*, puis nous démarons des goroutine qui prenneent un hôte et téléchargent les URL qu'ils contient, puis passe au suivant. S'il il n'y en a plus, la goroutine s'arrête. Lorsqu'il n'y a plus de goroutine, l'aspirateur s'arrête. Mais lorsque l'on télécharge une page, ses inconnus URL sont récupérées, sauvegardées dans la base de donnée et ajouté dans les hôtes; si cela est possibles, de nouveaux goroutine sont lancés.

Ce système permet de télécharger simulatanément sur plusieurs sites. De plus une pause est faites entre deux requêtes au même site pour ne pas le surcharger inutilement, ou de se faire bannir, la durée est prise dans la directive du fichier robots, et peut-être bornée. Enfin ce système permet d'être brutalement étein puis d'être repris en ayant perdu que les requêtes en cours de traitement.