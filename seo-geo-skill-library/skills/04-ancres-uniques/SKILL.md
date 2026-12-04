---
name: ancres-uniques
description: Vérifie qu'aucune ancre ne sert deux pages.
---

Lisez d'abord CLAUDE.md et journal-session.md.

## Entrées
L'export des liens internes d'un crawl du site.

## Étapes
1. Listez chaque ancre et sa page cible.
2. Repérez les ancres qui pointent vers deux pages.
3. Proposez la correction.

## Règles
* Jamais la même ancre pour deux pages différentes.
* Menu et pied de page : seulement les quelques pages vraiment stratégiques.

## Sortie
La liste des conflits et la correction de chacun.

## Garde-fous
* Lit les fichiers du dossier mcp/ et ceux que vous collez. Ne modifie rien sur votre site.
* Sans la donnée : « donnée manquante, laquelle ». Sans preuve : « hypothèse ». Jamais un chiffre deviné.
