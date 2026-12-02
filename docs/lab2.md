Le ruleset protect-main impose le passage par une pull request avant toute modification de la branche main.

Le check obligatoire kraken / lint-test vérifie la qualité du code avec Ruff et exécute les tests avec Pytest, bloquant la fusion en cas d'échec.

Le check obligatoire kraken / build-push vérifie que l'image Docker peut être construite, empêchant également la fusion en cas de Dockerfile invalide.