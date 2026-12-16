# Vérifications, cohérence et revue

## Questions de découverte

### Les trois modifications du premier diagramme

Exemple recopié, puis modifié de trois façons : libellé changé (« Demander des précisions au client »), étape ajoutée sur la branche `Oui` (« Enregistrer la demande »), orientation passée temporairement de `TD` à `LR`.

Version `LR` (temporaire) : le diagramme se lit de gauche à droite. Il devient large et les libellés longs se serrent, c'est moins lisible ici.

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
flowchart LR
    A["Lire la demande"] --> B{"Demande complète ?"}
    B -->|Oui| C["Examiner la demande"]
    C --> E["Enregistrer la demande"]
    B -->|Non| D["Demander des précisions au client"]
```

Version conservée (`TD`, plus lisible pour un parcours avec décisions) :

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
flowchart TD
    A["Lire la demande"] --> B{"Demande complète ?"}
    B -->|Oui| C["Examiner la demande"]
    C --> E["Enregistrer la demande"]
    B -->|Non| D["Demander des précisions au client"]
```

### Réponses

1. **Identifiant et libellé.** `A` est l'identifiant : un nom stable, utilisé par Mermaid pour relier les éléments (`A --> B`). `Lire la demande` est le libellé : le texte affiché dans la case. On peut changer le libellé sans toucher aux flèches, alors que changer l'identifiant oblige à modifier toutes les lignes qui le citent.
2. **Source et capture.** La source textuelle se versionne avec Git : le `git diff` montre exactement ce qui a changé, la revue en Pull Request est possible, on corrige une faute en une ligne et on peut chercher un mot. Une capture est une image figée : pas de diff lisible, pas de modification sans la redessiner, et elle peut ne plus correspondre au texte.
3. **Erreur syntaxique et erreur métier.** Une erreur syntaxique empêche Mermaid de comprendre le texte, donc le diagramme ne s'affiche pas (exemple : l'accolade fermante oubliée dans `B{"Dates valides ?"`). Une erreur métier laisse le diagramme s'afficher mais contredit les règles (exemple : `EN_ATTENTE --> CONFIRMEE: paiement refuse`). Le moteur détecte la première, jamais la seconde.

## Diagnostics et corrections

### Extrait A : erreur de syntaxe

Code initial :

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

**Diagnostic.** Sur la ligne 2, la décision `B{"Dates valides ?"` s'ouvre avec `{` mais l'accolade fermante `}` manque. Mermaid ne sait plus où s'arrête le nœud et signale une erreur d'analyse (`Parse error`).

**Correction.** Ajouter la seule `}` manquante, sans ajouter de contrôle métier :

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

**Justification.** C'est une simple faute de frappe : le sens du diagramme n'est pas modifié. Le fragment reste volontairement partiel : la sortie `Non` est traitée dans le vrai parcours, [01-parcours.md](01-parcours.md).

### Extrait B : erreur métier malgré un rendu possible

Code initial :

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Diagnostic.** Le diagramme s'affiche, mais la transition `EN_ATTENTE --> CONFIRMEE` est déclenchée par « paiement refuse ». Or R04 dit qu'une réponse *acceptée* confirme, et R05 qu'une réponse *refusée* mène à `REFUSEE`. Le diagramme dit donc qu'un refus confirme la réservation : c'est une contradiction avec le contrat.

**Correction.** Remplacer l'événement par « paiement accepte » :

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Justification.** Seule l'erreur est corrigée. Ce fragment ne couvre **pas** tout le cycle de vie : il manque `REFUSEE`, `ANNULEE` et `EXPIREE`. Le diagramme complet est dans [03-etats.md](03-etats.md).

### Extrait C : multiplicité incorrecte

Code initial :

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

**Diagnostic.** Les multiplicités sont inversées. Lue côté `Client` : « une réservation correspond à zéro à plusieurs clients » ; lue côté `Reservation` : « un client a exactement une réservation ». Cela contredit R09 : une réservation appartient à exactement un client, et un client peut avoir zéro à plusieurs réservations.

**Correction.**

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#000000","primaryColor":"#000000","primaryBorderColor":"#ffffff","primaryTextColor":"#ffffff","lineColor":"#ffffff","textColor":"#ffffff","secondaryColor":"#000000","tertiaryColor":"#000000","mainBkg":"#000000","nodeBorder":"#ffffff","edgeLabelBackground":"#000000","transitionColor":"#ffffff","transitionLabelColor":"#ffffff","stateLabelColor":"#ffffff","stateBkg":"#000000","labelBackgroundColor":"#000000","specialStateColor":"#ffffff","innerEndBackground":"#ffffff","classText":"#ffffff"}}}%%
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

**Justification.** Lecture : un client effectue zéro à plusieurs réservations ; une réservation est effectuée par exactement un client. Règle pratique : le nombre écrit près d'une classe dit combien d'objets de *cette* classe sont liés à *un* objet de l'autre côté.

## Scénarios de vérification

Ces scénarios sont des **spécifications de tests** préparées à partir des modèles. Aucun site n'a été exécuté et aucun résultat de test n'est présenté ici. Dates de référence : 10/03/2027 → 15/03/2027 (valides), 10/03/2027 → 10/03/2027 (invalides). Ces dates ne sont pas des contraintes à coder.

| ID | Règle | Données ou événement | Précondition | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- | --- |
| T01 | R01 | Arrivée et départ le 10/03/2027 | Logement disponible | Message demandant de corriger les dates. Aucune réservation, aucun paiement, aucun blocage de dates. | Parcours, Séquence |
| T02 | R01 | Arrivée le 15/03/2027, départ le 10/03/2027 | Logement disponible | Même résultat que T01 : le départ doit être *strictement* postérieur à l'arrivée. | Parcours, Séquence |
| T03 | R02 | Nouvelle demande du 10 au 15/03/2027 | Dates déjà bloquées par une autre réservation du même logement | Demande refusée. Aucune nouvelle réservation, aucun paiement demandé. | Parcours, Séquence |
| T04 | R03 | Demande du 10 au 15/03/2027 | Dates valides, logement disponible | Une réservation `EN_ATTENTE` existe, les dates du logement sont bloquées, aucune confirmation n'est encore affichée. | États, Séquence |
| T05 | R04 | Réponse de paiement acceptée | Réservation `EN_ATTENTE` | Statut `CONFIRMEE`, dates toujours bloquées, confirmation affichée, une seule tentative de paiement associée. | Parcours, Séquence, États |
| T06 | R05 | Réponse de paiement refusée | Réservation `EN_ATTENTE` | Statut `REFUSEE`, dates libérées, refus affiché. Une nouvelle demande sur les mêmes dates n'est plus refusée pour indisponibilité, mais crée une *nouvelle* réservation. | Parcours, Séquence, États |
| T07 | R06 | Abandon du client | Réservation `EN_ATTENTE` | Statut `ANNULEE`, dates libérées. | États |
| T08 | R07 | 15 minutes écoulées sans issue (délai simulé) | Réservation `EN_ATTENTE` | Statut `EXPIREE`, dates libérées. | États |
| T09 | R08 | Fin du séjour | Réservation `CONFIRMEE` | Statut `TERMINEE`. | États |
| T10 | R05, R08 | Tentative de confirmer, d'annuler ou de réactiver | Réservation `REFUSEE` (état final) | Opération refusée, statut inchangé `REFUSEE` : transition interdite. | États, Classes |
| T11 | R04, R09 | Demande d'une seconde tentative de paiement | Réservation ayant déjà une tentative de paiement | Seconde tentative refusée : au plus une tentative par réservation. | Classes, Parcours |
| T12 | R10 | Relecture du scénario nominal (T05) | Séquence complète disponible | Aucun message du navigateur vers le stockage ou le prestataire : tout passe par l'API. | Séquence |

## Matrice des règles R01 à R10

| Règle | Où elle est représentée et couverture | Scénarios |
| --- | --- | --- |
| R01 | Parcours (décision sur les dates) et Séquence (alternative « dates invalides »). Couverture complète. | T01, T02 |
| R02 | Parcours (décision sur la disponibilité) et Séquence (retour « indisponible » de `creerSiDisponible`). Couverture complète. | T03 |
| R03 | Parcours (création `EN_ATTENTE`), Séquence (`creerSiDisponible`), États (entrée du cycle). L'atomicité reste un contrat du stockage : le diagramme ne prouve pas l'absence de doubles réservations dans une vraie base. | T04 |
| R04 | Parcours (sortie `Acceptée`), Séquence (branche acceptée), États (`EN_ATTENTE` → `CONFIRMEE`), Classes (`confirmer()`, association `0..1`). | T05, T11 |
| R05 | Parcours (sortie `Refusée`, libération), Séquence (branche refusée), États (`REFUSEE`), Classes (`refuser()`). | T06, T10 |
| R06 | États (`ANNULEE`) et Classes (`annuler()`). Absente du parcours et de la séquence, par choix de périmètre. | T07 |
| R07 | États (`EXPIREE`) et Classes (`expirer()`). Délai simulé, sans minuteur. Absente du parcours et de la séquence. | T08 |
| R08 | États (`TERMINEE`, absence de transitions sortantes) et Classes (`terminer()`). | T09, T10 |
| R09 | Classes (trois associations et multiplicités). Le parcours n'en montre que la « tentative unique ». | T11 |
| R10 | Séquence (cinq participants, aucun accès direct du navigateur au stockage ou au prestataire). Non représentée ailleurs. | T12 |

## Cohérence entre les vues

Les quatre diagrammes décrivent la même réservation à des niveaux différents. Voici les points qui doivent rester identiques d'une vue à l'autre, et l'écart assumé quand il y en a un.

| Point à garder cohérent | Parcours | Séquence | États | Classes |
| --- | --- | --- | --- | --- |
| La confirmation n'existe qu'après un paiement accepté | sortie `Acceptée` | branche « paiement accepté » | `EN_ATTENTE` → `CONFIRMEE` | `confirmer()` |
| Le refus libère les dates et clôt la réservation | `REFUSEE` et dates libérées | « REFUSEE et libérer les dates » | `REFUSEE` (final) | `refuser()` |
| Une seule tentative de paiement par réservation | « une seule tentative » | un seul appel à `Paiement` | (non représenté) | multiplicité `0..1` |
| Les dates invalides ne créent rien | `B` → `C` → retour à la saisie | alternative « dates invalides » | pas d'état (pas de réservation) | (non représenté) |
| Mêmes noms de statuts | `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE` | idem | les six statuts | `StatutReservation` |

**Écarts assumés :** l'abandon et l'expiration (R06, R07) n'existent que dans les états et les classes, car le parcours et la séquence décrivent uniquement un paiement immédiat. La règle R10 n'est visible que dans la séquence, seule vue où les composants apparaissent.

## Revue

Relecteur : **auto-revue** (pas de binôme disponible pour cet exercice). À remplacer par une relecture croisée si un binôme est trouvé.

### Observation 1 (retenue)

| Élément | Contenu |
| --- | --- |
| Emplacement | [02-sequence.md](02-sequence.md), message `API->>Stockage: enregistrer le statut REFUSEE et libérer les dates` |
| Observation | Le message regroupe deux actions (changement de statut et libération des dates). Est-ce une seule opération ou deux, et que se passe-t-il si la seconde échoue ? |
| Raison | Le contrat (R05) lie la libération au refus, mais les pannes sont hors périmètre du tronc commun : cette limite n'était pas écrite sur le diagramme. |
| Proposition | Indiquer dans la réponse « état enregistré, dates libérées » pour montrer qu'il s'agit d'une seule opération du stockage. |
| Décision | **Retenue** et appliquée dans le diagramme de séquence. Ce n'est pas une garantie d'atomicité réelle : une vraie API devra la faire respecter. |

### Observation 2 (retenue en partie)

| Élément | Contenu |
| --- | --- |
| Emplacement | [04-classes.md](04-classes.md), précondition de `terminer()` ; [03-etats.md](03-etats.md), événement « fin du séjour » |
| Observation | « Fin du séjour » n'est pas définie précisément. La classe `Reservation` a une `dateDepart`, mais le contrat ne dit pas si le séjour se termine le jour du départ ou après. |
| Raison | R08 donne l'événement sans l'instant exact. Deux développeurs pourraient implémenter deux comportements différents. |
| Proposition | Écrire le moment exact dans la précondition. |
| Décision | **Retenue en partie** : on n'invente pas de règle absente du contrat. Les documents écrivent désormais que l'instant exact n'est pas fixé, et la question reste à poser à l'équipe métier. |

### Observation 3 (non retenue)

Proposition d'ajouter un participant « Horloge » pour l'expiration. **Rejetée** : l'exercice 2 impose exactement cinq participants, et l'expiration n'appartient pas à la séquence du tronc commun.

### Nouvelle vérification

Après ces corrections, tous les blocs Mermaid du dépôt ont été regénérés avec `mmdc` sans erreur, et les trois `alt` de la séquence sont toujours fermés par trois `end`.

## Aides utilisées

- Sujet du TP et fiche de syntaxe fournie (tronc commun R01 à R10).
- Documentation Mermaid officielle (flowchart, séquences, états, classes).
- Une IA (Claude, Anthropic) a produit une première version des diagrammes et des textes, puis une seconde version améliorée : fins explicites dans le parcours, numérotation et note dans la séquence, tableau des transitions, scénarios en colonnes séparées, cohérence entre vues, revue. Les blocs Mermaid ont été vérifiés avec `mermaid-cli` (voir le [README](../README.md)).
- Corrections et validations faites par l'étudiant après relecture : **à compléter avant le rendu**.
