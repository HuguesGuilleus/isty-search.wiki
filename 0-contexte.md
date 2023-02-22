# Contexte

## Sujet

Il s'agit de mon _projet pédagogique_ de dernière année de ma formation d'ingénieur à l'[ISTY](https://www.isty.uvsq.fr) sur l'année 2022/2023.

Il s'agit d'un petit moteur de recherche. Le sujet est le suivant:

> Une première partie sera chargée d'aspirer des pages web et d'en extraire la structure (titre de section, paragraphe, définition, etc.). Puis le texte sera découpé pour en sortir chaque mot qui sera normalisé (suppression des conjugaisons, pluriels, etc.) puis utilisé pour construire un index inversé (un mot correspond à une liste de pages). Dans ce dernier, pour chaque mot, les pages seront ordonnées selon différents critères comme PageRank, le nombre d'occurrence du mot ou sa place dans la structure du document. Enfin une page web permettra à l'utilisateur d'effectuer une recherche et d'afficher des résultats.

J'ai voulu travailler sur ce sujet pour appréhender la quantité de travail nécessaire pour réaliser un moteur de recherche basique. Un objectif annexe est d'avoir un corpus textuel issus du web et de pouvoir réaliser des mesures comme les liens entre les pages, ou bien la quantité de vocabulaire.

## Choix techniques

Nous avons choisi le langage Go, d'une part car cet un langage que nous maîtrisons, d'autre part il est bien adapté à cette tâche (concurrence, système de tests unitaires, librairies pour effectuer des requêtes HTTP et bien charger le HTML).

Nous n'avons pas conçu notre système pour fonctionner en mode distribué, car nous n'avons pas assez d'ordinateur et, car ce genre de système est trop complexe pour par rapport aux objectifs et le temps imparties.

Enfin nous avons choisi de faire nos propres systèmes de base de données afin d'avoir un contrôle précis sur ce que nous faisons. De plus, nous avons estimé qu'utiliser un autre programme nécessite d'interagir avec le réseau ce qui ralentira les temps de calcul.

## Développement

La plupart du code source est testé grâce à des tests unitaires, ce qui est indispensable dans un projet assez gros comprenant des fonctions devant manipuler de grandes quantités de données, donc difficile à faire fonctionner sur quelques cas contrôlés.

De manière assez classique, nous avons utilisé git pour versionner notre projet.

Pour organiser les tâches nous avons simplement utilisé *GitHub project* en mode Kaban avec un regroupement des tâches sur des périodes de quelques semaines. Ce système est très efficace pour des tâches indépendantes sans liens entre elles et pour refaire certaine partie. Mais ce système n'est pas très utile pour l'ajout de nouvelles fonctionnalités complètement venant de rien. Nous l'avons utilisé sur une majorité du projet.