# Les bases de données de l'aspirateur de site (_crawler_).

Pour indexer les objets (page HTML, robots.txt, erreur, page à indexer...), on utilise le hachage de l'URL par la fonction sha256.

## Fichiers

Cette base de données est un ensemble de fichiers cohérent dans un même répertoire:

- `urls.txt`: C'est la liste des URL rencontrées séparées par un retour à la ligne `\n`, (pas de commentaire ni de ligne vide).
- `file-0.gz`: Ils contiennent des tronçons consécutifs de données encodées avec _gob_ en compressées avec _zlib_.
- `urls.meta`: Ce fichier contient les clés et des métadonnées associées dans le type de fichier cité juste au-dessus. Il est constitué d'enregistrements les un à la suite des autres. Si plusieurs enregistrements ont la même clé, alors c'est la valeur du dernier qui est la bonne; cela permet d'ajouter les enregistrements à la suite dans le fichier sans besoin de savoir s'ils sont déjà présents et sans impacte avec les autres enregistrements.

## Enregistrement

Les entiers sont en gros boutisme.

### Grammaire

```ebnf
urlsMeta = [ cle:sha256 valeur ] .
valeur = rien | connue | redirection | file | erreur .
rien        = type:int8(0) .
connu       = type:int8(1) .
redirection = type:int8(2) time:int56 cle:sha256 .
fichier     = typeFichier  time:int56 position:int64 longueur:int32 hash:sha256[96..256] .
erreur      = typeErreur   time:int56 .

typeFichier = int8(3...127) .
typeErreur  = int8(128...255) .
```

| code | Type du fichier |
| ---: | :-------------- |
|    3 | Robots          |
|    4 | HTML            |
|    5 | RSS             |
|    6 | Sitemap         |
|    7 | Favicon         |

| code | Type d'erreur |
| ---: | :------------ |
|  128 | Réseau        |
|  129 | Chargement    |
|  130 | Filtre URL    |
|  131 | Filtre Page   |
|  132 | Robots        |
|  133 | No index      |

### Représentation

```txt
0 ... 31  32       33 ... 39  40 ... 47  48 ... 51  52 ..... 71  (position)
<--32-->  <--1-->  <---7--->  <---8--->  <---4--->  <---20---->  (longueur)
clé_____  0______                                                // rien
clé_____  1______                                                // connu
clé_____  2______  instant__  hash_____  _________  ___________  // redirection
clé_____  fichier  instant__  position_  longueur_  hash[12:32]  // fichier
clé_____  erreur_  instant__                                     // erreur
```

*Note: La position et la longueur sont exprimées en octet.*

### Choix de la taille variable

Nous avons choisi d'avoir des enregistrements de taille variable, afin d'éviter que des morceaux ne soient pas utilisés. Pour faire ce choix, nous avons implémenté deux versions, une où les enregistrements ont une taille fixe (présente dans les fichiers de test), et une autre ou les enregistrements ont une taille variable. Puis nous avons effectué des mesures (fonction `BenchmarkMetavalue`):

| Version   |             Taille |               Temps |
| :-------- | -----------------: | ------------------: |
| Élastique | 3 399 709 o (100%) | 5 775 882 ns (100%) |
| Fixe      | 5 588 424 o (164%) | 5 548 608 ns ( 96%) |

Nous avons choisi comme répartition des types d'enregistrement, des données issues d'une première aspiration du site de l'université (UVSQ):

| Type    | Nombre |
| :------ | -----: |
| Fichier | 11 228 |
| Erreur  | 57 208 |
| Connue  |  9 181 |

Environnement de test:

```txt
goos: linux
goarch: amd64
pkg: github.com/HuguesGuilleus/isty-search/crawler/database
cpu: 11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz
```
