# Le test de Bechdel et l'argent du cinéma

**Équipe :** Hamza Laztouti (seul) · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** `bechdel` ([fiche](catalogue/bechdel/FICHE.md))

## Question

Un film réussit le test de Bechdel si au moins deux femmes nommées s'y parlent d'autre chose que d'un homme. Les films qui le réussissent ont-ils un budget différent ? La réussite change-t-elle selon la période ? Les plus gros budgets rapportent-ils plus ?

## Jeu de données

Données de FiveThirtyEight (licence CC BY 4.0), à partir de BechdelTest.com et The-Numbers.com. Une ligne est un film sorti entre 1970 et 2013. Après la préparation, il reste 1 734 films sur 1 794.

## Reproduire l'analyse

```bash
git clone https://github.com/hamzalaztouti/stats-exploratoires-laztouti.git
cd stats-exploratoires-laztouti
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

*À venir : parties 4 à 6.*

## Limites

*À venir.*

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

Avec l'accord de l'enseignant, j'ai utilisé Claude pour préparer une première version complète : questions, code, interprétations et README. *À compléter : ce que j'ai vérifié, réécrit et modifié.*

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Indice des prix : Bureau of Labor Statistics, CPI-U. https://www.bls.gov/cpi/
- Code : modèle de notebook du cours.
