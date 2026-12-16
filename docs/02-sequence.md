# Échanges entre composants

## Question traitée et périmètre

Cette vue répond à la question : *qui fait quoi, et dans quel ordre, pour traiter une demande de réservation ?*

**Périmètre :** le scénario nominal avec réponse de paiement immédiate (R01 à R05 et R10). Pas de réponse tardive, pas de panne, pas de remboursement. L'abandon et l'expiration sont traités dans [03-etats.md](03-etats.md).

## Diagramme

```mermaid
sequenceDiagram
    participant Client as Client
    participant Nav as Navigateur
    participant API as API
    participant Stock as Stockage
    participant Pay as Paiement

    Client->>Nav: choisit un logement et des dates
    Nav->>API: demande de reservation (logement, dates)
    API->>API: controler les dates (depart apres arrivee)
    alt dates invalides
        API-->>Nav: erreur : dates a corriger
        Nav-->>Client: message de correction
    else dates valides
        API->>Stock: creerSiDisponible(logement, dates)
        alt logement indisponible
            Stock-->>API: indisponible
            API-->>Nav: demande refusee
            Nav-->>Client: logement indisponible
        else logement disponible
            Stock->>Stock: creer la reservation EN_ATTENTE et bloquer les dates
            Stock-->>API: reservation EN_ATTENTE creee
            API->>Pay: demander le paiement
            alt paiement accepte
                Pay-->>API: accepte
                API->>Stock: enregistrer CONFIRMEE
                Stock-->>API: etat persiste
                API-->>Nav: reservation confirmee
                Nav-->>Client: afficher la confirmation
            else paiement refuse
                Pay-->>API: refuse
                API->>Stock: enregistrer REFUSEE et liberer les dates
                Stock-->>API: etat persiste
                API-->>Nav: paiement refuse
                Nav-->>Client: informer du refus
            end
        end
    end
```

## Responsabilités et justification

- **Client :** exprime la demande et reçoit le résultat. Il ne parle qu'au navigateur.
- **Navigateur :** transmet la demande et affiche les résultats. Il ne parle qu'à l'API et n'accède jamais directement au stockage ou au prestataire (R10).
- **API :** orchestre. Elle contrôle les dates (R01), appelle le stockage, demande le paiement seulement après la création de la réservation, puis fait enregistrer l'état avant de répondre au navigateur.
- **Stockage :** conserve les données. Il exécute `creerSiDisponible`, opération métier unique et atomique qui contrôle la disponibilité et crée la réservation `EN_ATTENTE` avec blocage des dates (R02, R03). Il représente ici un service de persistance abstrait : aucune requête SQL n'est attendue, et une API réelle devra faire respecter l'atomicité par son implémentation.
- **Paiement :** accepte ou refuse, rien d'autre. Il n'est jamais sollicité sur les branches « dates invalides » et « indisponible » (R04, R05).

**Persistance avant réponse :** dans les cas acceptation et refus, l'état est enregistré (`etat persiste`) avant que le résultat remonte au navigateur puis au client. Pour « dates invalides » et « indisponible », aucune réservation n'existe : il n'y a rien à persister.

**Différence avec le flowchart :** le flowchart montre la logique de décision d'une demande sans dire qui agit. Le diagramme de séquence montre les responsabilités et l'ordre des messages entre composants, par exemple que la création précède le paiement et que l'API est l'unique intermédiaire.

## Vérification

- **Règles couvertes :** R01, R02, R03, R04, R05 et R10. R06 à R08 sont hors de cette vue (voir [03-etats.md](03-etats.md)). R09 est couverte par [04-classes.md](04-classes.md).
- **Messages relus :** aucune flèche du navigateur vers le stockage ou vers le paiement ; aucun appel au paiement dans les branches « dates invalides » et « indisponible » ; les trois `alt` sont fermés par un `end` chacun.
- **Rendu sur la plateforme cible :** à confirmer par l'auteur (voir [README.md](../README.md)).
