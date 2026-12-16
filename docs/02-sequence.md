# Échanges entre composants

## Question traitée et périmètre

Qui fait quoi, et dans quel ordre, entre le client, le navigateur, l'API, le stockage et le prestataire de paiement ?

Cette vue décrit une réponse de paiement **immédiate** (tronc commun) : pas de réponse tardive, pas de panne. L'abandon et l'expiration sont traités dans [03-etats.md](03-etats.md). Le « Stockage » est un service de persistance abstrait, capable d'exécuter `creerSiDisponible` de façon atomique ; aucune requête SQL n'est représentée.

## Diagramme

Les messages pleins (`->>`) sont des demandes, les pointillés (`-->>`) des réponses. Les numéros permettent de citer un message précis en revue.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","actorBkg":"#000000","actorBorder":"#ffffff","actorTextColor":"#ffffff","actorLineColor":"#ffffff","signalColor":"#ffffff","signalTextColor":"#ffffff","labelBoxBkgColor":"#000000","labelBoxBorderColor":"#ffffff","labelTextColor":"#ffffff","loopTextColor":"#ffffff","noteBkgColor":"#000000","noteBorderColor":"#ffffff","noteTextColor":"#ffffff","sequenceNumberColor":"#000000"}}}%%
sequenceDiagram
    autonumber
    participant Client
    participant Navigateur
    participant API
    participant Stockage
    participant Paiement

    Client->>Navigateur: choisit un logement et des dates
    Navigateur->>API: demande de réservation (logement, arrivée, départ)
    API->>API: contrôle départ strictement postérieur à arrivée
    alt dates invalides
        API-->>Navigateur: erreur : corriger les dates
        Navigateur-->>Client: affiche le message de correction
    else dates valides
        API->>Stockage: creerSiDisponible(logement, dates)
        Note right of Stockage: une seule opération :<br/>contrôle, création et blocage des dates
        alt logement indisponible
            Stockage-->>API: indisponible (rien n'est créé)
            API-->>Navigateur: demande refusée
            Navigateur-->>Client: affiche l'indisponibilité
        else réservation créée
            Stockage-->>API: réservation EN_ATTENTE, dates bloquées
            API->>Paiement: demande de paiement (montant en centimes)
            alt paiement accepté
                Paiement-->>API: accepté
                API->>Stockage: enregistrer le statut CONFIRMEE
                Stockage-->>API: état enregistré
                API-->>Navigateur: confirmation
                Navigateur-->>Client: affiche la confirmation
            else paiement refusé
                Paiement-->>API: refusé
                API->>Stockage: enregistrer le statut REFUSEE et libérer les dates
                Stockage-->>API: état enregistré, dates libérées
                API-->>Navigateur: paiement refusé
                Navigateur-->>Client: affiche le refus
            end
        end
    end
```

## Responsabilités et justification

| Composant | Responsabilité | Règles |
| --- | --- | --- |
| Client | Exprime la demande (logement, dates) et reçoit le résultat. Il ne parle qu'au navigateur. | R01 |
| Navigateur | Transmet la demande à l'API et affiche les résultats. Il n'accède jamais directement au stockage ni au prestataire. | R10 |
| API | Orchestre : contrôle les dates, appelle le stockage, demande le paiement, puis fait enregistrer le nouvel état avant de répondre. | R01, R10 |
| Stockage | Conserve les données et exécute `creerSiDisponible`, qui fait en une seule opération le contrôle final de disponibilité et la création `EN_ATTENTE` avec blocage des dates. | R02, R03 |
| Paiement | Accepte ou refuse le paiement, rien d'autre. | R04, R05 |

Le paiement n'est demandé qu'après la création de la réservation, donc jamais sur les branches « dates invalides » et « indisponible ». Dans les deux issues du paiement, l'API **fait enregistrer l'état avant de répondre** au navigateur, puis au client ; au refus, la libération des dates est demandée dans la même opération d'enregistrement.

**Différence avec le flowchart.** Le flowchart montre la *logique de décision* du point de vue du parcours (quelles issues existent), sans dire qui agit. La séquence montre la *répartition des responsabilités et l'ordre des messages* entre composants, mais ne détaille pas le cycle de vie de la réservation. Les deux vues se complètent : on peut suivre le même cas, par exemple le paiement refusé, dans l'une puis dans l'autre.

**Règles couvertes :** R01 à R05 et R10. R03 suppose que le stockage est atomique : c'est un contrat que l'implémentation réelle devra respecter, le diagramme ne le prouve pas.

## Vérification

- Aucune flèche directe Navigateur → Stockage ni Navigateur → Paiement.
- Aucune demande à `Paiement` sur les branches « dates invalides » et « indisponible ».
- Trois `alt` ouverts, trois `end` : toutes les alternatives sont fermées.
- Exactement cinq participants. La note n'en ajoute pas.
- Dans les deux issues du paiement, l'enregistrement (messages vers `Stockage`) précède la réponse au navigateur.

Environnement de rendu : voir le [README](../README.md).
