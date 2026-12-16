# Modèle métier

## Question traitée et périmètre

Quels sont les objets métier de la réservation et comment sont-ils liés ? Le diagramme ne contient ni l'API, ni le navigateur, ni la base de données : ce n'est pas un schéma relationnel. Le diagramme de séquence ([02-sequence.md](02-sequence.md)) est une autre vue, à un autre niveau d'abstraction.

`StatutReservation` (six valeurs, voir [03-etats.md](03-etats.md)) et `ResultatPaiement` (accepté ou refusé) sont des types conceptuels, non dessinés comme classes.

## Diagramme

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","classText":"#ffffff","edgeLabelBackground":"#000000"}}}%%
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
        +StatutReservation statut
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
        +ResultatPaiement resultat
    }
    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : est réservé par
    Reservation "1" --> "0..1" Paiement : donne lieu à
```

Les flèches indiquent le sens de lecture de l'association ; chaque multiplicité est écrite près de la classe qu'elle concerne, et les deux extrémités sont à lire (voir ci-dessous).

## Lecture des multiplicités

Chaque association est lue dans les deux sens (R09) :

| Association | Sens 1 | Sens 2 |
| --- | --- | --- |
| Client — Reservation | Un client effectue zéro à plusieurs réservations | Une réservation est effectuée par exactement un client |
| Logement — Reservation | Un logement est réservé par zéro à plusieurs réservations | Une réservation concerne exactement un logement |
| Reservation — Paiement | Une réservation donne lieu à zéro ou une tentative de paiement | Une tentative de paiement appartient à exactement une réservation |

## Préconditions des méthodes

La présence d'une méthode sur `Reservation` ne signifie pas qu'elle est toujours autorisée. Chaque méthode correspond à une transition de [03-etats.md](03-etats.md).

| Méthode | Précondition | Effet |
| --- | --- | --- |
| `confirmer()` | Statut `EN_ATTENTE` et réponse de paiement acceptée reçue | Statut `CONFIRMEE`, dates toujours bloquées |
| `refuser()` | Statut `EN_ATTENTE` et réponse de paiement refusée reçue | Statut `REFUSEE`, dates libérées |
| `annuler()` | Statut `EN_ATTENTE` et abandon du client (annuler une réservation `CONFIRMEE` est hors périmètre) | Statut `ANNULEE`, dates libérées |
| `expirer()` | Statut `EN_ATTENTE`, aucune issue au bout de 15 minutes (délai simulé) | Statut `EXPIREE`, dates libérées |
| `terminer()` | Statut `CONFIRMEE` et fin du séjour atteinte (l'instant exact n'est pas fixé par le contrat, voir la [revue](05-verification.md#revue)) | Statut `TERMINEE` |

Dans tous les autres statuts, appeler ces méthodes est interdit : `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE` n'ont pas de transition sortante (R08).

## Justifications et limites

**Statut d'une réservation et résultat d'un paiement.** Ce sont deux informations différentes. Le *statut* décrit le cycle de vie de la réservation (six valeurs). Le *résultat* est la réponse du prestataire pour une tentative de paiement (accepté ou refusé). Ils ne sont pas équivalents : une réservation `ANNULEE` ou `EXPIREE` n'a pas de paiement du tout, et une réservation `CONFIRMEE` passe ensuite à `TERMINEE` sans que le résultat du paiement change. Le résultat *déclenche* un changement de statut (R04, R05), il ne le remplace pas.

**Association et composition.** Une association exprime seulement un lien entre objets. Une composition ajoute une dépendance de vie forte : le « tout » possède ses « parties », qui disparaissent avec lui. Ici, un client ou un logement existe indépendamment de ses réservations : ce n'est pas une composition. Pour `Paiement`, on pourrait y penser puisqu'une tentative appartient à une seule réservation, mais le contrat ne dit rien d'une suppression en cascade, et un état final ne signifie pas que les données sont effacées. On garde donc une simple association.

**Limites.** Le modèle ne fixe ni le calcul du montant (fourni par le système), ni la devise (euro, en centimes), ni les types exacts des attributs. Les attributs de `Client` et de `Logement` (nom, email, commune) sont des exemples utiles, pas des exigences du contrat.

**Règles couvertes :** R03 à R08 (statuts et méthodes), R09 (multiplicités).

Environnement de rendu : voir le [README](../README.md).
