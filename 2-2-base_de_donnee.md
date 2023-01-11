# Base de données

Ce système de base de donnée enregistre dans un seul fichier un ensemble de clé (hache avec SHA256) associé à une valeur. Les opérations sont faites d'un seul coup. Les données ne sont pas compressées.

## Motivation pour faire une base de données particulière

Dans un premier temps, nous enregistrions simplement les données dans un fichier avec [gob](https://pkg.go.dev/encoding/gob); mais le chargement prenait trop de temps selon nous, donc nous avons créé un système spécifique.

|                 |    GOB |   Custom |
| :-------------- | -----: | -------: |
| Désérialisation | 8.87 s | \*1.04 s |
| Volume          |  814 M |    563 M |

Ces valeurs ont été réalisées sur les mêmes données, contenant 2_857_400 clés de l'index du vocabulaire associé au page. (\*) Cette durée prend en compte le temps de lecture du fichier.

## Format

Il se compose d'une série d'enregistrement. Les entiers sont toujours en gros boutisme.

```
fichier := { enregistrement } .
enregistrement := clé:sha256 len:int32 données:[len]byte .
```

Nous utilisons des systèmes de sérialisation spécifiques pour chaque base de données. Nous avons fait ce choix en raison de son efficacité. De plus le temps de développement est faible car il n'y a que utilisation à ce système:
- Les items pour les résultats de recherches (en HTML ou JSON), déjà prêt pour l'affichage.
- Un index indiquant pour chaque mot, les pages et le nombre d'occurrence du mot dans la page.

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
