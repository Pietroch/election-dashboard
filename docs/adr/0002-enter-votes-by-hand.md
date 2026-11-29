# 0002 Saisir les votes à la main

| Propriété | Valeur |
| --- | --- |
| Date | 2026-11-29 |
| Statut | Acceptée |
| Type | Exception |
| Sujet concerné | Données saisies à la main, sans script ; jusqu’à la version 0.2.0 |
| Jira | [HUB-15] |

## Contexte

Le fichier `data/sample/elections.csv` mêle des données réelles (élections, finalistes) et inventées (votants, choix). Il est saisi à la main. Ses valeurs ne sont pas entre guillemets doubles.

## Options étudiées

1. Un script qui génère les données : reproductible, mais il ne peut pas produire les finalistes réels.
2. Une saisie à la main : rapide, mais non reproductible.

## Décision

Saisie à la main, avec un contrôle de 10 % des lignes réelles contre Wikipedia.

## Conséquences

Le fichier ne peut pas être régénéré. Le format sera revu à la migration vers Excel (`HUB-13`).
