# Parcours de réservation

## Question traitée et périmètre

Cette vue répond à la question : *quel chemin suit une demande de réservation, de la saisie des dates jusqu'à la confirmation ou à un refus ?*

**Périmètre :** seulement le parcours interactif avec résultat immédiat du paiement (règles R01 à R05). L'abandon du client (R06), l'expiration au bout de 15 minutes (R07) et la fin du séjour (R08) ne figurent pas ici : ils sont traités dans le diagramme d'états ([03-etats.md](03-etats.md)). Les échanges entre composants sont dans [02-sequence.md](02-sequence.md).

## Diagramme

```mermaid
flowchart TD
    A["Le client choisit un logement et des dates"] --> B{"Depart strictement posterieur a l'arrivee ?"}
    B -->|Non| C["Message : corriger les dates"]
    C --> A
    B -->|Oui| D{"Logement disponible sur ces dates ?"}
    D -->|Non| E["Demande refusee : aucune reservation, aucun paiement"]
    E --> Z(["Fin : aucune reservation creee"])
    D -->|Oui| F["Creer la reservation EN_ATTENTE et bloquer provisoirement les dates"]
    F --> G["Demander le paiement (une seule tentative)"]
    G --> H{"Reponse du paiement ?"}
    H -->|Acceptee| I["Reservation CONFIRMEE"]
    I --> J["Afficher la confirmation"]
    H -->|Refusee| K["Reservation REFUSEE et dates liberees"]
    K --> L["Informer le client : une nouvelle tentative exige une nouvelle reservation"]
```

## Lecture et justification

- Deux décisions précèdent toute création : le départ doit être strictement postérieur à l'arrivée (R01), puis le logement doit être disponible (R02). Leurs sorties « Non » ne passent jamais par le paiement.
- La création de la réservation `EN_ATTENTE`, avec blocage provisoire des dates (R03), est une étape distincte de la confirmation : être « en attente » n'est pas être confirmé.
- Le paiement n'est demandé qu'après cette création, avec une seule tentative (R04).
- **Ce qui bloque une confirmation prématurée :** le seul arc qui mène à « Réservation CONFIRMEE » part de la sortie « Acceptée » de la décision sur la réponse du paiement. Aucun arc ne relie la création, l'indisponibilité, les dates invalides ou le refus à la confirmation.
- En cas de refus, la réservation devient `REFUSEE` et les dates sont libérées (R05). Réessayer repart de la saisie, donc crée une nouvelle réservation.
- Après une indisponibilité, le parcours s'arrête : le contrat (R02) ne prévoit pas de reprise automatique. Une autre demande est un nouveau passage par la saisie.

## Vérification

- **Règles couvertes :** R01, R02, R03, R04 (acceptation) et R05. Couverture partielle ou nulle : R06 à R08 (voir périmètre), R09 (voir [04-classes.md](04-classes.md)), R10 (voir [02-sequence.md](02-sequence.md)).
- **Chemins relus (autocontrôle des quatre clients) :**

| Client | Chemin suivi | Issue |
| --- | --- | --- |
| Dates invalides | A, B (Non), C, retour à A | Message de correction ; aucune réservation, aucun paiement |
| Dates indisponibles | A, B (Oui), D (Non), E, Z | Demande refusée ; aucune réservation, aucun paiement |
| Paiement accepté | A, B (Oui), D (Oui), F, G, H (Acceptée), I, J | Réservation `CONFIRMEE`, confirmation affichée |
| Paiement refusé | A, B (Oui), D (Oui), F, G, H (Refusée), K, L | Réservation `REFUSEE`, dates libérées |

- **Peut-on atteindre « confirmation » depuis un refus ?** Non : K et L n'ont aucun arc vers I ou J.
- **Rendu sur la plateforme cible :** à confirmer par l'auteur (voir [README.md](../README.md)).
