# Vérifications, cohérence et revue

## Questions de découverte

Exemple recopié puis modifié (libellé changé, étape ajoutée sur la branche Oui, essai temporaire de `LR`, retour à `TD`) :

```mermaid
flowchart TD
    A["Lire la demande recue"] --> B{"Demande complete ?"}
    B -->|Oui| E["Verifier le contenu"]
    E --> C["Examiner la demande"]
    B -->|Non| D["Demander des precisions"]
```

Observation : avec `LR`, les nœuds s'alignent de gauche à droite et le schéma devient large ; `TD` reste plus lisible ici, d'où le retour à `TD`.

1. **Identifiant et libellé :** `A` est l'identifiant stable utilisé dans les flèches ; `Lire la demande` est le texte affiché. On peut changer le texte sans toucher aux flèches.
2. **Source et capture :** la source textuelle se versionne (diff, relecture, historique), se corrige et se recherche. Une capture ne se modifie pas, ne se compare pas ligne à ligne et peut diverger de la source. Elle sert seulement de preuve de rendu.
3. **Erreur syntaxique et erreur métier :** une erreur syntaxique empêche Mermaid de lire le diagramme (exemple : une accolade fermante absente). Une erreur métier se rend sans problème mais contredit les règles (exemple : un paiement refusé qui mène à `CONFIRMEE`).

## Diagnostics et corrections

### Extrait A — erreur de syntaxe

Code initial :

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

**Diagnostic :** la décision `B{"Dates valides ?"` n'est pas fermée : il manque l'accolade `}` après le texte.

Correction :

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

**Justification :** on ajoute seulement le délimiteur manquant. Aucun contrôle métier n'est ajouté : la branche « Non » absente n'est pas une faute de syntaxe.

### Extrait B — erreur métier malgré un rendu possible

Code initial :

```text
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Diagnostic :** le fragment se rend, mais il contredit R04 et R05 : un paiement refusé ne confirme pas la réservation, il la fait passer à `REFUSEE` et libère les dates.

Correction du fragment :

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Justification :** l'événement devient « paiement accepte » (R04). Ce fragment ne couvre pas tout le cycle de vie : `REFUSEE`, `ANNULEE` et `EXPIREE` en sont absents. Le diagramme complet est dans [03-etats.md](03-etats.md).

### Extrait C — multiplicité incorrecte

Code initial :

```text
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

**Diagnostic :** lue en phrases, cette relation dit qu'une réservation concerne zéro à plusieurs clients et qu'un client n'effectue qu'une seule réservation. Cela contredit R09.

Correction :

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

**Justification :** un client effectue zéro à plusieurs réservations, et une réservation appartient à exactement un client (R09).

## Scénarios de vérification

Ces scénarios sont des spécifications de tests préparées à partir des diagrammes. Aucun site web n'a été exécuté : il ne s'agit pas de résultats de tests.

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Logement disponible ; arrivée et départ le même jour (10/03/2027) | Message demandant de corriger les dates ; aucune réservation ni paiement créés | 01, 02 |
| T02 | R01 | Logement disponible ; arrivée le 15/03/2027, départ le 10/03/2027 | Même résultat que T01 : départ non postérieur à l'arrivée | 01, 02 |
| T03 | R02 | Dates valides ; logement déjà bloqué sur ces dates | Demande refusée ; aucune réservation, aucun appel au paiement | 01, 02 |
| T04 | R03 | Dates valides (10/03 au 15/03/2027) ; logement disponible | Réservation `EN_ATTENTE` créée ; dates bloquées ; le paiement est demandé après la création | 01, 02, 03 |
| T05 | R04 | Réservation `EN_ATTENTE` ; réponse de paiement acceptée | Statut `CONFIRMEE` ; confirmation affichée ; dates toujours bloquées | 01, 02, 03 |
| T06 | R05 | Réservation `EN_ATTENTE` ; réponse de paiement refusée | Statut `REFUSEE` ; dates libérées ; une nouvelle tentative crée une nouvelle réservation | 01, 02, 03 |
| T07 | R06 | Réservation `EN_ATTENTE` ; abandon du client | Statut `ANNULEE` ; dates libérées | 03, 04 |
| T08 | R07 | Réservation `EN_ATTENTE` sans issue ; 15 minutes simulées écoulées | Statut `EXPIREE` ; dates libérées | 03, 04 |
| T09 | R08 | Réservation `CONFIRMEE` ; fin du séjour atteinte | Statut `TERMINEE` | 03, 04 |
| T10 | R06 (limite) | Réservation `CONFIRMEE` ; demande d'annulation | Demande refusée : aucune transition modélisée ; statut reste `CONFIRMEE` | 03, 04 |
| T11 | R08 | Réservation `REFUSEE` (ou `EN_ATTENTE`) ; appel de `terminer()` | Appel refusé ; statut inchangé (`terminer()` exige `CONFIRMEE`) | 03, 04 |
| T12 | R04 | Réservation ayant déjà une tentative de paiement ; seconde tentative demandée | Seconde tentative refusée ; la réservation garde 0 ou 1 paiement | 04 |
| T13 | R09 | Un client crée deux réservations sur deux logements | Chaque réservation a un client et un logement ; le client a deux réservations | 04 |
| T14 | R10 | Rejeu du scénario T05 avec relevé des échanges | Tout message du navigateur a l'API pour destinataire ; aucun accès direct au stockage ni au prestataire | 02 |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | 01 (décision sur les dates, boucle de correction) et 02 (alternative dates invalides). Couverture complète | T01, T02 |
| R02 | 01 (décision de disponibilité) et 02 (alternative indisponible, `creerSiDisponible`). Couverture complète | T03 |
| R03 | 01 (création `EN_ATTENTE`), 02 (`creerSiDisponible`) et 03 (état initial). Atomicité représentée, non prouvée | T04 |
| R04 | 01, 02 (acceptation) et 03 (transition vers `CONFIRMEE`) ; 04 (multiplicité 0..1). Couverture complète | T05, T12 |
| R05 | 01, 02 (refus et libération) et 03 (transition vers `REFUSEE`). Couverture complète | T06 |
| R06 | 03 (transition vers `ANNULEE`) et 04 (`annuler()`). Absente de 01 et 02 : voir périmètre | T07, T10 |
| R07 | 03 (transition vers `EXPIREE`) et 04 (`expirer()`). Absente de 01 et 02 ; le délai est simulé | T08 |
| R08 | 03 (transition vers `TERMINEE`, états finals) et 04 (`terminer()`) | T09, T11 |
| R09 | 04 (multiplicités et lecture dans les deux sens). Non représentée dans 01 à 03 | T13 |
| R10 | 02 (cinq participants, navigateur relié à l'API seulement). Non représentée dans 01, 03 et 04 | T14 |

## Revue

**Relecteur : auto-revue** (pas de binôme au moment de la rédaction). *À remplacer par le nom du relecteur si un échange avec un autre étudiant a lieu.*

- **Emplacement :** [01-parcours.md](01-parcours.md), nœud « Demande refusée » puis fin.
- **Observation :** le parcours s'arrête après une indisponibilité, alors qu'un client voudrait sans doute essayer d'autres dates.
- **Raison :** R02 dit seulement que la demande est refusée sans création de réservation ni de paiement ; elle ne décrit pas de reprise.
- **Proposition :** ajouter une boucle de retour vers la saisie.
- **Décision :** non retenue pour le schéma, car elle ajouterait une règle absente du contrat. À la place, une phrase de [01-parcours.md](01-parcours.md) précise qu'une autre demande est un nouveau passage par la saisie.
- **Nouvelle vérification :** les quatre chemins de l'autocontrôle du flowchart sont relus sans changement.

## Aides utilisées

- **Documentation :** sujet du TP et aide-mémoire fournis ; documentation officielle de Mermaid.
- **IA :** Claude (Anthropic) a produit un premier jet de la documentation et de la table de vérification.
- **Corrections et validations de l'auteur :** j'ai relu les cinq documents, vérifié le rendu des diagrammes sur GitHub le 16/12/2026, testé le passage de TD à LR dans l'aperçu VS Code et relu les règles R01 à R10 avec la matrice de traçabilité.
