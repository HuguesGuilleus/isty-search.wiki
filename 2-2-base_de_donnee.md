# Base de données

Ce système de base de donnée enregistre dans un seul fichier un ensemble de clé (hache avec SHA256) associé à une valeur. Les opérations sont faites d'un seul coup. Les données ne sont pas compressées.

## Motivation pour faire une base de données particulière

Dans un premier temps, nous enregistrions simplement les données dans un fichier avec [gob](https://pkg.go.dev/encoding/gob); mais le chargement prenait trop de temps selon nous, donc nous avons créé un système spécifique.

|        |    GOB |    Perso |
| -----: | -----: | -------: |
|  Temps | 8.87 s | \*1.04 s |
| Volume |  814 M |    563 M |

Ces valeurs ont été réalisées sur les mêmes données, contenant 2_857_400 clés de l'index du vocabulaire associé aux pages. (\*) Cette durée prend en compte le temps de lecture du fichier, contrairement à la mesure de GOB.

## Format

Il se compose d'une série d'enregistrement. Les entiers sont toujours en gros boutisme.

```
fichier := { enregistrement } .
enregistrement := clé:sha256 len:int32 données:[len]byte .
```

Nous utilisons des systèmes de sérialisation spécifiques pour chaque base de données. Nous avons fait ce choix en raison de son efficacité en mémoire et en rapidité. Mais le temps de développement est faible.

## Format des valeurs de l'index des mots

```txt
index = map[ mot:sha256 ] -> [] struct {
	page:sha256
	coefficient:int32
}
```

Le format binaire est le suivant:

```bnf
valeur := { item } .
item := page:sha256 coefficient:int32 .
```

*Notons que les nombres sont stoqués en gros boutisme.*

## Format des valeurs su score global (PageRank)

Il s'agit simplement d'un flottant sur 32 bits encodé en gros boutisme.