# Données

Ce dossier contient `sample/elections.csv` : des votes simulés à des élections réelles. Les élections, les scrutins et les finalistes sont réels. Les quatre votants et leurs choix sont inventés. Ce ne sont pas des intentions de vote réelles.

| Propriété | Valeur |
| --- | --- |
| Fichier | `sample/elections.csv` |
| Contenu | 58 lignes : 40 votes et 18 finalistes de second tour |
| Période | 2012-04-22 à 2026-05-31 : 13 élections, 8 types |
| Format | CSV, UTF-8 avec BOM, séparateur virgule, dates AAAA-MM-JJ |
| Empreinte SHA-256 | `7B465DDCF2D2C8A12CEEA97B2DA894E609A0F7B09A15BE39EA57CFEFF46E5498` |
| Classification | C0 public |
| Parties réelles | Wikipedia : pages des élections concernées, consultées le 2026-11-20 |
| Licence des parties réelles | CC BY-SA 4.0 |
| Parties inventées | Votants et choix, créés à la main par Pierre Coutant |
| Licence des parties inventées | MIT |

## Colonnes

Type de ligne (Vote ou Finaliste), Date, Élection, Type d’élection, Tour, Personne, Participation, Commune de résidence, Lieu de vote, Pays du lieu de vote, Territoire du scrutin, Nature du choix, Choix, Tête de liste, Parti ou étiquette, Couleur politique, Certitude du choix, Remarque.

Les colonnes Personne et Participation sont vides pour les finalistes.

## Mise à jour

Si le fichier change, recalculer l’empreinte :
`Get-FileHash -Algorithm SHA256 .\data\sample\elections.csv`
