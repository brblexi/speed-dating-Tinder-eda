# Speed Dating EDA

Projet d'analyse exploratoire réalisé dans le cadre du Bloc 2 de la certification *Concepteur Développeur en Science des Données*.

## Contexte

Le dataset provient d'une expérience de speed dating menée à Columbia Business School entre 2002 et 2004. 551 participants ont eu des dates de 4 minutes et ont noté leurs partenaires sur 6 attributs (attractivité, sincérité, intelligence, fun, ambition, intérêts communs). Chaque ligne du dataset représente une interaction entre deux personnes.

L'objectif est de comprendre ce qui pousse les gens à vouloir revoir quelqu'un après un premier rendez-vous.

## Données

- `Speed+Dating+Data.csv` — 8 378 lignes × 195 colonnes
- `Speed_Dating_Data_Key.doc` — dictionnaire des variables

Source : [Fisman & Iyengar (2006), Quarterly Journal of Economics](https://doi.org/10.1162/qjec.2006.121.2.673)

## Contenu du notebook

1. Nettoyage (conversion de types, traitement des NaN, vérification des échelles)
2. Profil démographique des participants et identification des biais
3. Analyse du taux de match par segment (genre, âge, race)
4. Questions de recherche :
   - Quels attributs ont le moins/plus d'impact sur la décision ? Différence H/F ?
   - Attractivité : ce qu'on dit vouloir vs ce qui compte vraiment
   - Intérêts communs vs même race
   - Les gens savent-ils estimer leur propre valeur ?
   - Premier vs dernier date de la soirée

## Principaux résultats

- Le fun et les intérêts communs prédisent mieux le match que l'attractivité, alors que les participants déclarent l'inverse
- Les hommes disent oui à 47% des dates, les femmes à 37%
- Tout le monde se surestime d'environ 1 point sur 10
- Être en début de soirée donne un meilleur taux de match (fatigue décisionnelle)
- Les intérêts communs comptent 2.4x plus que le fait d'être de la même race

## Stack

Python, pandas, numpy, matplotlib, seaborn
