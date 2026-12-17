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

1. **Les films qui réussissent le test coûtent moins cher :** budget médian de 31,0 M$ contre 43,7 M$ (dollars de 2013). L'écart est significatif (test de Welch, p = 2,5 × 10⁻⁷), mais l'effet est faible (d = −0,25).
2. **La réussite a progressé, puis a cessé de progresser :** 27,4 % des films en 1970-1989, 48,0 % en 2000-2009, 45,1 % en 2010-2013.
3. **Budget et recettes mondiales vont ensemble :** corrélation de Spearman de 0,70.

![Budget selon la réussite au test](figures/budget_selon_test.png)

*La boîte des films qui réussissent le test est plus basse, mais les deux groupes se chevauchent beaucoup.*

## Limites

- Les films viennent d'un site rempli par des volontaires : ce n'est pas un échantillon tiré au hasard.
- Un lien n'est pas une cause : le genre du film, absent des données, pourrait expliquer une partie de l'écart de budget.
- 49 films au titre en double ont été retirés, car leurs montants semblaient confondus.

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

Outil utilisé : Claude, Chatgpt.

- **Ce que je lui ai demandé :** des explications sur les notions, une relecture de mes codes,des corrections  et de l'aide pour Git et GitHub.
## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Indice des prix : Bureau of Labor Statistics, CPI-U. https://www.bls.gov/cpi/
- Code : modèle de notebook du cours.
