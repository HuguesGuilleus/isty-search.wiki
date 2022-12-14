Les bases de données de l'aspirateur de site (_crawler_). Comme index, on utilise le hachage de l'URL par la fonction sha256.

# Fichiers

Cette base de données est un ensemble de fichiers cohérent dans un même répertoire:

- `urls.txt`: C'est la liste des URL rencontrées séparées par un retour à la ligne `\n`, (pas de commentaire ni de ligne vide).
- `file-nnn.gz`: Ils contiennent des tronçons consécutifs de données encodées avec _gob_ en compressées avec _gzip_.
- `urls.meta`: Ce fichier contient les clés et des métadonnées associées dans le type de fichier cité juste au-dessus. Il est constitué d'enregistrements les un à la suite des autres. Si plusieurs enregistrements ont la même clé, alors c'est la valeur du dernier qui est la bonne; cela permet d'ajouter les enregistrements à la suite dans le fichier sans besoin de savoir s'ils sont déjà présents et sans impacte avec les autres enregistrements.

# Enregistrement

Note: Les entiers sont en gros boutisme.

```ebnf
/* Un enregistrement est sur 576 bits */
urlsMeta = [ enregistrement ]
enregistrement = cle:sha256 valeur .
valeur = rien | redirection | file | erreur .
rien        = type:int8(0) 40 * ? 0 ? .
connu       = type:int8(1) 40 * ? 0 ? .
redirection = type:int8(2) time:int56 cle:sha256 .
fichier     = typeFichier  time:int56 position:int64 longueur:int32 hash:sha256[96..256] .
erreur      = typeErreur   time:int56 1 * ? 0 ? .

typeFichier = int8(3...127)
typeErreur  = int8(128...255)
```

Représentation en octets

```txt
0 ... 31  32       33 ... 40  41 ... 48  49 ... 52  53 ... 72  (position)
------32  ------1  --------7  --------8  --------4  -------20  (longueur)
<--32-->  <--1-->  <---7--->  <---8--->  <---4--->  <--20--->  (longueur)
clé_____  0______  000000000  000000000  000000000  000000000  // rien
clé_____  1______  000000000  000000000  000000000  000000000  // connu
clé_____  2______  instant__  hash_____  _________  _________  // redirection
clé_____  fichier  instant__  position_  longueur_  hash[12:]  // fichier
clé_____  erreur_  000000000  000000000  000000000  000000000  // erreur
```

# Constante

## Fichier

| code | Type du fichier |
| ---: | :-------------- |
|    3 | Robots          |
|    4 | HTML            |
|    5 | RSS             |
|    6 | Sitemap         |
|    7 | Favicon         |

## Erreur

| code | Type du fichier |
| ---: | :-------------- |
|  128 | Réseau          |
