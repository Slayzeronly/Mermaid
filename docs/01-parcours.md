# Parcours de réservation

## Question traitée et périmètre

Quel chemin suit une demande de réservation sur Bibi Séjours, de la saisie des dates jusqu'à la confirmation ou au refus ?

Cette vue décrit **uniquement le parcours interactif avec un résultat de paiement immédiat**. L'abandon par le client (R06) et l'expiration après 15 minutes (R07) n'y sont pas représentés : ils sont traités dans le diagramme d'états ([03-etats.md](03-etats.md)), qui couvre aussi la fin de séjour (R08).

## Diagramme

Les rectangles sont des actions, les losanges des décisions, les formes arrondies les fins du parcours (trait épais : confirmation, trait pointillé : demande sans suite).

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","edgeLabelBackground":"#000000"}}}%%
flowchart TD
    A["Le client choisit un logement et des dates"] --> B{"Départ strictement postérieur à l'arrivée ?"}
    B -->|Non| C["Message : corriger les dates<br/>(aucune réservation, aucun paiement)"]
    C --> A
    B -->|Oui| D{"Logement disponible sur ces dates ?"}
    D -->|Non| E(["Fin : demande refusée<br/>(aucune réservation, aucun paiement)"])
    D -->|Oui| F["Créer la réservation EN_ATTENTE<br/>et bloquer les dates"]
    F --> G["Demander le paiement<br/>(une seule tentative)"]
    G --> H{"Réponse du paiement ?"}
    H -->|Acceptée| I["Réservation CONFIRMEE"]
    I --> J(["Fin : afficher la confirmation"])
    H -->|Refusée| K["Réservation REFUSEE<br/>et dates libérées"]
    K --> L(["Fin : un nouvel essai exige<br/>une nouvelle réservation"])
    classDef reussite fill:#000,stroke:#fff,stroke-width:3px,color:#fff
    classDef sanssuite fill:#000,stroke:#fff,stroke-dasharray:5 3,color:#fff
    class J reussite
    class E,L sanssuite
```

## Lecture et justification

Le parcours commence par deux contrôles successifs. Si le départ n'est pas strictement après l'arrivée (R01), un message demande de corriger et on retourne à la saisie : rien n'est créé. Si le logement n'est pas disponible (R02), la demande est refusée sans réservation ni paiement.

Ce n'est que lorsque les deux contrôles sont passés que l'on **crée** une réservation `EN_ATTENTE` et que l'on bloque les dates (R03). Cette étape est volontairement distincte de la confirmation : la réservation n'est pas encore acquise, elle attend le paiement.

La seule façon d'atteindre « Réservation CONFIRMEE » est de passer par la décision « Réponse du paiement ? » avec la sortie `Acceptée` (R04) : aucune flèche ne relie la création, l'indisponibilité ou le refus à la confirmation, ce qui bloque toute confirmation prématurée. Si le paiement est refusé, la réservation passe à `REFUSEE`, les dates sont libérées (R05) et le parcours s'arrête : le client doit refaire une demande, donc créer une nouvelle réservation.

**Règles couvertes :** R01, R02, R03, R04, R05, et R09 en partie (une seule tentative de paiement par réservation). **Non couvertes ici :** R06, R07, R08 (voir le diagramme d'états) et R10 (voir le diagramme de séquence).

## Vérification

Chemins relus à la main pour quatre clients :

| Client | Chemin suivi | Atteint « confirmation » ? |
| --- | --- | --- |
| Dates invalides (arrivée = départ) | A → B(Non) → C → A | Non |
| Dates indisponibles | A → B(Oui) → D(Non) → E | Non |
| Paiement accepté | A → B(Oui) → D(Oui) → F → G → H(Acceptée) → I → J | Oui, et seulement ainsi |
| Paiement refusé | A → B(Oui) → D(Oui) → F → G → H(Refusée) → K → L | Non |

Toutes les sorties des trois décisions sont légendées (`Oui` / `Non`, `Acceptée` / `Refusée`).

Environnement de rendu : voir le [README](../README.md).
