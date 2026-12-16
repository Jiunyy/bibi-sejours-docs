# Cycle de vie d'une réservation

## Objet suivi et périmètre

Ce diagramme suit **une seule réservation**, de sa création à son état final. Le cycle commence à la création d'une réservation `EN_ATTENTE` (R03), et non à la saisie des dates : avant la création, il n'existe pas de réservation à suivre.

**Les six états imposés par R03 à R08 :** `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`.

**Périmètre :** ce diagramme couvre aussi l'abandon (R06) et l'expiration (R07), absents du flowchart et de la séquence. L'annulation d'une réservation confirmée est hors périmètre.

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: creation de la reservation
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    EN_ATTENTE --> REFUSEE: paiement refuse
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: delai de 15 minutes ecoule
    CONFIRMEE --> TERMINEE: fin du sejour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

Les quatre issues terminales sont `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`. `CONFIRMEE` n'est pas terminale : elle mène à `TERMINEE`.

## Blocage et libération des dates

| État | Dates du logement | Règle | Remarque |
| --- | --- | --- | --- |
| `EN_ATTENTE` | Bloquées provisoirement | R03 | Blocage posé à la création |
| `CONFIRMEE` | Restent bloquées | R04 | Le contrat ne prévoit de libération que dans R05, R06 et R07 |
| `REFUSEE` | Libérées | R05 | Libération lors du refus du paiement |
| `ANNULEE` | Libérées | R06 | Libération lors de l'abandon |
| `EXPIREE` | Libérées | R07 | Libération à l'expiration (délai simulé) |
| `TERMINEE` | Séjour achevé | R08 | Le contrat ne dit rien du blocage : les dates sont passées et aucune action n'est modélisée |

Un état final ne signifie pas que les données sont effacées : la réservation reste conservée avec son statut.

## Réponses aux questions

- **Pourquoi « Vérifier les dates » n'est-il pas un état de réservation ?** C'est une activité du parcours, exécutée avant qu'une réservation existe. Un état décrit la situation d'une réservation déjà créée. Selon R01 et R03, la réservation n'est créée qu'une fois les dates valides et le logement disponible.
- **Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. R01 dit qu'aucune réservation n'est créée si les dates sont invalides, et R05 réserve `REFUSEE` au refus d'un paiement sur une réservation `EN_ATTENTE`. Mélanger les deux brouillerait le sens du statut et créerait des réservations que le contrat interdit.
- **Que se passe-t-il si le client veut réessayer après un refus ?** Selon R05, il faut une nouvelle réservation : une nouvelle instance repart de `[*]` vers `EN_ATTENTE`. L'ancienne reste `REFUSEE`, sans transition sortante (R08).

## Vérification

- **Règles couvertes :** R03 (état initial), R04, R05, R06, R07, R08. Couverture partielle de R09 et R10 : non représentées ici.
- **Contrôles :** six états présents ; un seul point d'entrée vers `EN_ATTENTE` ; chaque transition porte un événement ; aucune transition sortante depuis les quatre états terminaux ; `CONFIRMEE` ne peut venir que de `EN_ATTENTE`.
- **Rendu sur la plateforme cible :** à confirmer par l'auteur (voir [README.md](../README.md)).
