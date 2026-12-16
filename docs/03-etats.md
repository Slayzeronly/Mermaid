# Cycle de vie d'une réservation

## Objet suivi et périmètre

Cette vue suit **une seule réservation**, depuis sa création à l'état `EN_ATTENTE` jusqu'à un état final. Elle ne représente pas la saisie des dates ni leur contrôle : tant qu'aucune réservation n'existe, il n'y a rien à suivre. En plus du parcours nominal, elle couvre l'abandon (R06) et l'expiration (R07). Le délai de 15 minutes est simulé, aucun minuteur n'est programmé. L'annulation d'une réservation confirmée est hors périmètre.

## Diagramme

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","edgeLabelBackground":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","specialStateColor":"#ffffff","innerEndBackground":"#ffffff"}}}%%
stateDiagram-v2
    [*] --> EN_ATTENTE: création (dates valides et logement disponible)
    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: 15 minutes sans issue
    CONFIRMEE --> TERMINEE: fin du séjour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

Les six états sont `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`. Les quatre issues terminales sont `REFUSEE`, `ANNULEE`, `EXPIREE` et `TERMINEE`. `CONFIRMEE` n'est pas terminale : elle mène à `TERMINEE`.

## Transitions autorisées

| État de départ | Événement | État d'arrivée | Règle |
| --- | --- | --- | --- |
| (création) | création, dates valides et logement disponible | `EN_ATTENTE` | R03 |
| `EN_ATTENTE` | paiement accepté | `CONFIRMEE` | R04 |
| `EN_ATTENTE` | paiement refusé | `REFUSEE` | R05 |
| `EN_ATTENTE` | abandon du client | `ANNULEE` | R06 |
| `EN_ATTENTE` | 15 minutes sans issue | `EXPIREE` | R07 |
| `CONFIRMEE` | fin du séjour | `TERMINEE` | R08 |

Tout couple (état, événement) absent de ce tableau est **interdit**. Par exemple : un paiement accepté sur une réservation déjà `EXPIREE`, ou l'abandon d'une réservation `CONFIRMEE`.

## Blocage et libération des dates

| État | Dates du logement | Explication |
| --- | --- | --- |
| `EN_ATTENTE` | Bloquées | Blocage provisoire dès la création (R03) |
| `CONFIRMEE` | Bloquées | La réservation est acquise (R04) |
| `REFUSEE` | Libérées | Libération au refus du paiement (R05) |
| `ANNULEE` | Libérées | Libération à l'abandon (R06) |
| `EXPIREE` | Libérées | Libération à l'expiration (R07) |
| `TERMINEE` | Sans objet | Le séjour est passé (R08) ; le contrat ne dit rien de plus |

Un état final ne signifie pas que les données sont effacées : la réservation reste conservée avec son dernier statut. Seul son effet sur la disponibilité du logement change.

## Réponses aux questions

**Pourquoi « Vérifier les dates » n'est-il pas un état de réservation ?** C'est une *activité* (une étape du parcours) qui a lieu avant l'existence de la réservation. Un état décrit la situation durable d'un objet existant. Or la réservation n'est créée qu'à R03, une fois les dates valides et le logement disponible.

**Peut-on représenter une demande invalide par une réservation `REFUSEE` ?** Non. D'après R01, une demande invalide ne crée ni réservation ni paiement. `REFUSEE` est réservé au refus du paiement (R05) : l'utiliser pour des dates invalides ferait croire qu'une réservation et un paiement ont existé.

**Que se passe-t-il si le client veut réessayer après un refus ?** `REFUSEE` n'a pas de transition sortante. Le client doit faire une nouvelle demande, qui crée une **nouvelle** réservation `EN_ATTENTE` (R05). Il n'y a pas de retour de `REFUSEE` vers `EN_ATTENTE`.

**Règles couvertes :** R03, R04, R05, R06, R07, R08.

## Vérification

- Six états, un seul point d'entrée (`[*] --> EN_ATTENTE`), quatre sorties vers `[*]`.
- Seul `EN_ATTENTE` a plusieurs transitions sortantes (quatre) ; `CONFIRMEE` en a une.
- Aucune transition sortante depuis `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`, sauf vers la fin `[*]`.
- Chaque transition porte un événement nommé, et le tableau des transitions reprend exactement les flèches du diagramme.

Environnement de rendu : voir le [README](../README.md).
