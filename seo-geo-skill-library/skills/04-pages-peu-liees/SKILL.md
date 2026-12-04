---
name: pages-peu-liees
description: Trouve les pages qui vendent et qui reçoivent moins de 3 liens internes.
---

Lisez d'abord CLAUDE.md et journal-session.md.

## Entrées
L'export d'un crawl du site et la liste de vos pages qui vendent.

## Étapes
1. Comptez les liens internes reçus par chaque page qui vend.
2. Gardez celles sous 3.
3. Lancez liens-vers-page pour chacune.

## Règles
* Un sitemap n'est pas un crawl : il ne voit pas les liens entre les pages.
* Une page qui vend passe avant un article.

## Sortie
Les pages à renforcer, dans l'ordre.

## Garde-fous
* Lit les fichiers du dossier mcp/ et ceux que vous collez. Ne modifie rien sur votre site.
* Sans la donnée : « donnée manquante, laquelle ». Sans preuve : « hypothèse ». Jamais un chiffre deviné.
