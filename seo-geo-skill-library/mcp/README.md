# mcp/ : les trois sources que Claude ne voit pas seul

mcp/serp/            le top 10 Google de chaque requête, copié en navigation privée (première page seulement)
                     un fichier par requête : serp-<requete>-<date>.md
mcp/search-console/  l'export de 3 mois, onglets Pages et Requêtes, filtré hors marque
                     le même export du trimestre précédent pour comparer
mcp/backlinks/       les domaines référents de votre site, de votre page et des 3 premières pages
                     exportés d'un outil de backlinks, un fichier par page

Chaque skill nomme le fichier qu'elle attend. S'il manque, elle le dit et s'arrête.
