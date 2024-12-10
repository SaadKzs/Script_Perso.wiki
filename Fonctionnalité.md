
# Fonctionnalités du programme 

## Consolidation des fichiers CSV :
* Le programme permet de combiner plusieurs fichiers CSV en un seul fichier consolidé. Chaque fichier d'entrée contient des données relatives à différentes catégories de produits (par exemple : Mobilier, Électronique, etc.).
* La consolidation garantit que toutes les données sont correctement structurées et stockées dans un seul fichier CSV nommé consolidated_inventory.csv.
* Une étape de suppression des doublons est intégrée pour éviter toute redondance et assurer l'unicité des données consolidées.

* Après la consolidation, un rapport simple est généré directement dans la console. Ce rapport contient :
   * Le nombre total de produits consolidés.
   * La liste des catégories présentes dans l'inventaire.
   * Les produits les plus chers et les moins chers.

## Recherche d'informations :

Le programme offre plusieurs fonctionnalités de recherche interactives permettant d'accéder rapidement à des informations spécifiques dans l'inventaire consolidé :

1. Recherche par nom de produit :

    * Permet de retrouver rapidement un produit particulier en saisissant tout ou partie de son nom (par exemple, "Stylo").
    * Idéal pour vérifier la quantité, le prix ou la catégorie d'un produit donné.

2. Recherche par catégorie :

    * Permet de filtrer l'inventaire par catégories spécifiques (par exemple : "Mobilier").
    * Affiche tous les produits correspondant à la catégorie recherchée avec leurs détails.

3. Recherche par plage de prix :

    * Permet de trouver tous les produits dont le prix unitaire est compris dans une plage donnée (par exemple : entre 50 et 100 euros).
    * Idéal pour identifier les produits accessibles dans une gamme de budget spécifique.

## Exportation des résultats :

* Les résultats d'une recherche peuvent être exportés dans un fichier CSV distinct, nommé par défaut `search_results.csv`.
* Cette fonctionnalité est utile pour partager les données ou les intégrer dans d'autres outils pour des analyses supplémentaires.
* Les fichiers générés respectent un format clair, avec des colonnes bien définies (`Nom du produit`, ` Quantité`, `Prix unitaire`, `Catégorie`)

## Tests unitaires :

* Le programme inclut des tests unitaires pour garantir la fiabilité et la robustesse des fonctionnalités principales.
* Ces tests couvrent notamment :
    1. La recherche par nom de produit : Vérifie que le programme retourne les bons résultats pour un nom donné.
    2. La recherche par catégorie : Assure que les produits retournés appartiennent bien à la catégorie demandée.
    3. La recherche par plage de prix : Vérifie que seuls les produits dans la plage définie sont retournés.
* Ces tests sont conçus pour détecter rapidement d'éventuelles régressions ou erreurs dans le code, garantissant ainsi un fonctionnement conforme à ce qui est attendu.