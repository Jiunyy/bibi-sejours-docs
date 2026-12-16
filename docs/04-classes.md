# Modèle métier

## Question traitée et périmètre

Cette vue répond à la question : *quels sont les objets métier de la réservation et comment sont-ils reliés ?*

**Limite :** ce diagramme ne contient ni l'API, ni le navigateur, ni la base. Ce n'est pas un schéma relationnel de base de données. Le diagramme de séquence ([02-sequence.md](02-sequence.md)) est une autre vue, à un autre niveau d'abstraction. Le montant est un entier en centimes, en euros.

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String email
    }
    class Logement {
        +String identifiant
        +String nom
        +String commune
    }
    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +String statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        +String identifiant
        +int montantCentimes
        +String resultat
    }
    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : concerne
    Reservation "1" --> "0..1" Paiement : donne lieu a
```

## Lecture des multiplicités

Selon R09, chaque association se lit dans les deux sens :

- **Client et Reservation :** un client effectue zéro à plusieurs réservations ; une réservation est effectuée par exactement un client.
- **Logement et Reservation :** un logement concerne zéro à plusieurs réservations ; une réservation concerne exactement un logement.
- **Reservation et Paiement :** une réservation donne lieu à zéro ou un paiement ; un paiement appartient à exactement une réservation.

## Préconditions des méthodes

La présence d'une méthode ne signifie pas qu'elle est toujours autorisée.

| Méthode | Événement métier | Précondition | Effet attendu |
| --- | --- | --- | --- |
| `confirmer()` | Paiement accepté (R04) | Statut `EN_ATTENTE` et réponse de paiement acceptée | Statut `CONFIRMEE` ; dates restent bloquées |
| `refuser()` | Paiement refusé (R05) | Statut `EN_ATTENTE` et réponse de paiement refusée | Statut `REFUSEE` ; dates libérées |
| `annuler()` | Abandon du client (R06) | Statut `EN_ATTENTE` (l'annulation d'une réservation confirmée est hors périmètre) | Statut `ANNULEE` ; dates libérées |
| `expirer()` | Délai écoulé (R07) | Statut `EN_ATTENTE` sans issue depuis 15 minutes (délai simulé) | Statut `EXPIREE` ; dates libérées |
| `terminer()` | Fin du séjour (R08) | Statut `CONFIRMEE` et fin du séjour atteinte | Statut `TERMINEE` |

Dans tous les autres statuts, la méthode est refusée et le statut reste inchangé.

## Justifications et limites

- **Statut de réservation et résultat de paiement :** ce sont deux informations différentes. Le résultat (accepté ou refusé) décrit la réponse du prestataire pour une tentative. Le statut décrit la situation de la réservation, qui peut aussi changer pour d'autres causes (abandon, expiration, fin du séjour) sans paiement. Un paiement accepté entraîne `CONFIRMEE` seulement si la réservation est encore `EN_ATTENTE`.
- **Association et composition :** une association indique seulement un lien entre objets. Une composition ajoute une dépendance de cycle de vie (la partie disparaît avec le tout). Ici, un client et un logement existent indépendamment de leurs réservations, donc ce sont des associations. Pour `Paiement`, le contrat dit qu'il appartient à exactement une réservation, mais il ne dit rien de sa suppression : on garde une association simple plutôt que d'inventer une règle.
- **Limites :** les attributs au-delà de ceux imposés sont des propositions raisonnables ; les types sont conceptuels.
