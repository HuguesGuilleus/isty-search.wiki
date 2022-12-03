Les bases de données de l'aspirateur de site (_crawler_). Comme index, on utilise le hachage de l'URL par la fonction sha256.

# Fichiers

Cette base de données est un ensemble de fichiers cohérent dans un même répertoire:

- `urls.txt`: C'est la liste des URL rencontrées séparées par un retour à la ligne `\n`, (pas de commentaire ni de ligne vide).
- `file-nnn.gz`: Ils contiennent des tronçons consécutifs de données encodées avec gob en compressées avec gzip.
- `urls.meta`: Ce fichier contient les clés et des métadonnées associées dans le type de fichier cité juste au-dessus. Il est constitué d'enregistrements les un à la suite des autres. Si plusieurs enregistrements ont la même clé, alors c'est la valeur du dernier qui est la bonne; cela permet d'ajouter les enregistrements à la suite dans le fichier sans besoin de savoir s'ils sont déjà présents et sans impacte avec les autres enregistrements.

# Enregistrement

```ebnf
/* Un enregistrement est sur 576 bits */
urlsMeta = [ enregistrement ]
enregistrement = cle:sha256 valeur .
valeur = rien | redirection | file | erreur .
rien        = type:int8(0) 40 * ? 0 ? .
connu       = type:int8(1) 40 * ? 0 ? .
redirection = type:int8(2) time:int56 cle:sha256 .
file        = typeFile     time:int56 position:int64 longueur:int32 hash:sha256[:160] .
erreur      = typeErreur   time:int56 1 * ? 0 ? .

typeFile   = int8(3...127)
typeErreur = int8(128...255)
```

| `typeFile` | Type du fichier |
| ---------: | :-------------- |
|        `3` | Robots          |
|        `4` | Page            |
|        `5` | RSS             |
|        `6` | Sitemap         |

Note: Les entiers sont en gros boutisme.
