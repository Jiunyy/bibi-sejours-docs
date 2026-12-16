# Bibi Séjours — Documentation de réservation

Auteur : Brice LABEJOF.

## Objectif et limites

Ce dépôt documente, avec des diagrammes Mermaid versionnés, le fonctionnement de la réservation du site fictif **Bibi Séjours** (locations saisonnières en Martinique). Il permet de comprendre quand une réservation est réellement confirmée et de préparer des vérifications.

**Limites du modèle :**

- Les règles R01 à R10 du sujet sont des exigences d'exercice, pas la description d'un système de paiement réel ; les données sont fictives.
- Le montant est un entier en centimes, en euros ; le calcul tarifaire est hors périmètre.
- Les événements sont traités l'un après l'autre : ni réponse tardive de paiement, ni panne, ni remboursement.
- L'annulation d'une réservation confirmée est hors périmètre ; le délai de 15 minutes est simulé.
- Les diagrammes ne prouvent pas l'absence de double réservation dans une vraie base de données.
- Les scénarios sont des spécifications de tests, non des résultats de tests exécutés.

## Navigation

- [Parcours](docs/01-parcours.md)
- [Séquence](docs/02-sequence.md)
- [États](docs/03-etats.md)
- [Classes](docs/04-classes.md)
- [Vérifications et revue](docs/05-verification.md)

## Environnement de rendu

Outil et version si accessible : VS Code, aperçu Markdown (`Ctrl+Shift+V`) — *version à compléter par l'auteur*.

Plateforme cible et date de vérification : GitHub — *à compléter après vérification réelle du rendu des quatre diagrammes*.

## État du travail

Les quatre diagrammes principaux (parcours, séquence, états, classes) sont rédigés. Les scénarios sont des spécifications de tests, non des résultats de tests exécutés.
