---
prev:
  text: 🐤 Introduction
  link: documentation.md
next: false
---

<span id="readme-top"></span>

# Création, modification et suppression d'écritures en lot (JSON)

Documentation sur la création et la modification de plusieurs écritures comptables en un seul appel, et sur la suppression d'une écriture.

Les routes HTTP concernées;

- <https://api.myunisoft.fr/api/v1/entry/batch> (`POST` création, `PUT` modification)
- <https://api.myunisoft.fr/api/v1/entry/batch/{batch_id}> (`GET` suivi d'un lot)
- <https://api.myunisoft.fr/api/v1/entry/{entry_id}> (`DELETE` suppression d'une écriture)

> [!NOTE]
> Pour envoyer une seule écriture, utilisez la route `POST /entry` décrite dans le guide [Création d'une entrée comptable avec le format JSON](./json.md).

## Fonctionnement d'un lot

Un lot est une liste ordonnée d'écritures, traitée **en arrière-plan**. L'appel qui envoie le lot répond immédiatement avec l'identifiant du lot (`batchId`). Les écritures sont ensuite enregistrées **une par une, dans l'ordre d'envoi**, ce qui garantit leur numérotation dans le journal.

Le parcours type est le suivant :

1. Envoyer le lot avec `POST /entry/batch` (ou `PUT /entry/batch` pour des modifications) : la réponse `202` contient le `batchId`.
2. Interroger `GET /entry/batch/{batch_id}` jusqu'à ce que l'état du lot soit `DONE` (ou `FAILED`).
3. Pour chaque écriture en échec (`failed`), corriger l'écriture et la renvoyer, dans un nouveau lot ou avec `POST /entry`.

> [!IMPORTANT]
>
> - Un lot contient **au maximum 100 écritures**.
> - Un seul lot peut être en cours **par dossier**. Un second lot envoyé sur le même dossier est refusé tant que le premier n'est pas terminé.
> - Un lot n'est **pas une transaction** : chaque écriture est enregistrée ou refusée indépendamment des autres. Un lot de 10 écritures dont la 3e est refusée en enregistre 9.
> - Le rapport d'un lot est conservé **24 heures** après la fin du traitement. Pensez à récupérer les identifiants des écritures créées avant ce délai.

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>

## Créer des écritures en lot

```bash
$ curl --location \
--request POST 'https://api.myunisoft.fr/api/v1/entry/batch' \
--header 'Authorization: Bearer {{API_TOKEN}}' \
--header 'X-Third-Party-Secret: {{X-Third-Party-Secret}}' \
--header 'Content-Type: application/json' \
--data-raw '{ "entries": [ ... ] }'
```

> [!IMPORTANT]
> Avec un jeton cabinet, pensez à préciser l'en-tête **society-id** : il identifie le dossier dans lequel les écritures sont enregistrées.

Le corps de la requête est décrit par l'interface TypeScript suivante :

```ts
interface NewEntryBatch {
  /**
   * Écritures à enregistrer, dans l'ordre d'enregistrement (1 à 100).
   * Chaque élément a exactement le format du corps de la route POST /entry (NewEntry).
   */
  entries: NewEntry[];
}
```

La définition de `NewEntry` est détaillée dans le guide [Création d'une entrée comptable avec le format JSON](./json.md#entree-comptable). Chaque écriture est transmise telle que vous l'avez écrite, sans arrondi ni reformatage.

<details class="details custom-block">
<summary>Visualiser un exemple de body JSON</summary>

```json
{
  "entries": [
    {
      "date_piece": "2026-11-24",
      "diary_id": 398,
      "etablissement_id": 3,
      "entry_origin_partner_id": "name-0aad3319-2aa7-400a-b709-6942562a200e",
      "entry_list": [
        {
          "account_id": 50639,
          "label": "Vente produits",
          "piece2": "FAC2026532211",
          "deadline": "2026-12-24",
          "debit": 1200,
          "credit": 0
        },
        {
          "account_id": 51091,
          "label": "Prestations de services",
          "piece2": "FAC2026532211",
          "deadline": "2026-12-24",
          "debit": 0,
          "credit": 1200
        }
      ]
    },
    {
      "date_piece": "2026-11-25",
      "diary_id": 398,
      "etablissement_id": 3,
      "entry_origin_partner_id": "name-5c1d8a4e-9b2f-4a61-8e3d-2f7b6c0a9d14",
      "entry_list": [
        {
          "account_id": 50639,
          "label": "Vente produits",
          "piece2": "FAC2026532212",
          "deadline": "2026-12-25",
          "debit": 480,
          "credit": 0
        },
        {
          "account_id": 51091,
          "label": "Prestations de services",
          "piece2": "FAC2026532212",
          "deadline": "2026-12-25",
          "debit": 0,
          "credit": 480
        }
      ]
    }
  ]
}
```

</details>

En cas de succès, l'API retourne un status code `202` : le lot est en file d'attente.

```json
{
  "batchId": "5b0c7f0e-3d1e-4f4b-9f3a-7c1f0b8e2a91",
  "entryCount": 2
}
```

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>

## Modifier des écritures en lot

La route `PUT /entry/batch` fonctionne exactement comme la création : même corps, même réponse `202`, même suivi. Chaque écriture est envoyée comme une modification, et l'écriture visée est identifiée depuis son contenu.

```bash
$ curl --location \
--request PUT 'https://api.myunisoft.fr/api/v1/entry/batch' \
--header 'Authorization: Bearer {{API_TOKEN}}' \
--header 'X-Third-Party-Secret: {{X-Third-Party-Secret}}' \
--header 'Content-Type: application/json' \
--data-raw '{ "entries": [ ... ] }'
```

Une écriture introuvable passe en échec (`failed`) dans le rapport du lot, sans bloquer les écritures suivantes.

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>

## Suivre un lot

```bash
$ curl --location \
--request GET 'https://api.myunisoft.fr/api/v1/entry/batch/5b0c7f0e-3d1e-4f4b-9f3a-7c1f0b8e2a91' \
--header 'Authorization: Bearer {{API_TOKEN}}' \
--header 'X-Third-Party-Secret: {{X-Third-Party-Secret}}'
```

Le retour de la route est un JSON décrit par l'interface TypeScript suivante :

```ts
interface EntryBatchReport {
  batchId: string;

  /** create pour un lot envoyé en POST, update pour un lot envoyé en PUT. */
  action: "create" | "update";

  /** Voir le tableau des états ci-dessous. */
  state: "PENDING" | "PROCESSING" | "DONE" | "FAILED";

  /** Nombre d'écritures envoyées dans le lot. */
  entryCount: number;

  /** Une entrée par écriture déjà traitée. */
  results: EntryBatchResult[];
}

interface EntryBatchResult {
  /** Position de l'écriture dans le tableau entries, à partir de 0. */
  index: number;

  status: "succeeded" | "failed";

  /** Statut HTTP de la réponse obtenue pour cette écriture. */
  statusCode?: number;

  /**
   * Réponse obtenue pour cette écriture, identique à celle de POST /entry :
   * l'identifiant de l'écriture en cas de succès, l'erreur sinon.
   * Objet JSON quand la réponse est en JSON, texte brut sinon.
   */
  response?: unknown;

  /** Présent quand aucune réponse n'a pu être obtenue pour cette écriture. */
  error?: string;
}
```

| état | signification |
| --- | --- |
| `PENDING` | le lot est en file d'attente, aucune écriture n'a encore été traitée |
| `PROCESSING` | les écritures sont en cours d'envoi ; `results` est plus court que `entries` |
| `DONE` | toutes les écritures ont été traitées |
| `FAILED` | le traitement s'est arrêté ; `results` liste les écritures déjà traitées |

> [!WARNING]
> L'état `DONE` ne signifie pas que toutes les écritures ont été enregistrées. Il faut lire le `status` de chaque résultat.

<details class="details custom-block">
<summary>Visualiser un exemple de rapport</summary>

```json
{
  "batchId": "5b0c7f0e-3d1e-4f4b-9f3a-7c1f0b8e2a91",
  "action": "create",
  "state": "DONE",
  "entryCount": 2,
  "results": [
    {
      "index": 0,
      "status": "succeeded",
      "statusCode": 201,
      "response": { "entry_id": 45 }
    },
    {
      "index": 1,
      "status": "failed",
      "statusCode": 400,
      "response": {
        "error": {
          "code": "ECR1",
          "message": "L'écriture n'est pas équilibrée"
        }
      }
    }
  ]
}
```

</details>

Un résultat `failed` sans `statusCode` signifie qu'aucune réponse n'a pu être obtenue pour cette écriture : vérifiez qu'elle n'existe pas déjà (par exemple avec son `entry_origin_partner_id`) avant de la renvoyer.

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>

## Supprimer une écriture

```bash
$ curl --location \
--request DELETE 'https://api.myunisoft.fr/api/v1/entry/45' \
--header 'Authorization: Bearer {{API_TOKEN}}' \
--header 'X-Third-Party-Secret: {{X-Third-Party-Secret}}'
```

La suppression applique les mêmes contrôles que la suppression manuelle d'une écriture dans MyUnisoft : la période et l'exercice doivent être ouverts, l'écriture ne doit pas être verrouillée, et ses lignes ne doivent être ni lettrées ni pointées. Si l'un de ces contrôles échoue, l'erreur est renvoyée et rien n'est modifié.

Une fois supprimée, l'écriture disparaît de la saisie, de la balance et du FEC.

> [!TIP]
> L'identifiant `entry_id` d'une écriture peut être retrouvé à partir de son id partenaire avec la route `GET /entry/id?id_origin=...`, voir [Gestion d'un id partenaire](./json.md#gestion-d-un-id-partenaire).

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>

## Gestion des erreurs

Les erreurs des routes de lot suivent le format décrit dans la page [Gestion des retours erreurs](../../../erreurs.md) : `{ "error": { "code", "message", "details" } }`.

| code | statut HTTP | signification et action |
| --- | --- | --- |
| `ERR-INVALID-ENTRY-BATCH` | 400 | `entries` est absent, vide ou contient un élément qui n'est pas un objet. Corrigez selon `details.violations`, rien n'a été mis en file. |
| `ERR-ENTRY-BATCH-TOO-LARGE` | 400 | Le lot dépasse `details.maxEntries` écritures. Découpez-le en plusieurs lots. |
| `ERR-MISSING-ACCOUNTING-FOLDER` | 400 | Aucun dossier identifié. Utilisez un jeton de dossier, ou précisez l'en-tête `society-id` avec un jeton cabinet. |
| `ERR-ENTRY-BATCH-RUNNING` | 409 | Un lot est déjà en cours sur ce dossier. Attendez sa fin avec `GET /entry/batch/{batch_id}`, puis renvoyez le lot. |
| `ERR-ENTRY-BATCH-NOT-FOUND` | 404 | Identifiant inconnu, rapport de plus de 24 heures, ou lot d'un autre dossier. |

Un corps de requête qui n'est pas un JSON valide est refusé avec un statut `400`.

Pour `DELETE /entry/{entry_id}`, le statut, les en-têtes et le corps de la réponse sont ceux de la suppression dans MyUnisoft, relayés tels quels. Un statut `502` indique que la suppression n'a pas pu être traitée : rien n'a été modifié, réessayez plus tard.

<details class="details custom-block">
<summary>Visualiser des exemples d'erreur</summary>

```json
{
  "error": {
    "code": "ERR-INVALID-ENTRY-BATCH",
    "message": "The entry batch is malformed.",
    "details": {
      "violations": ["'entries[1]' must be an object."]
    }
  }
}
```

```json
{
  "error": {
    "code": "ERR-ENTRY-BATCH-TOO-LARGE",
    "message": "An entry batch holds at most 100 entries.",
    "details": {
      "maxEntries": 100
    }
  }
}
```

```json
{
  "error": {
    "code": "ERR-ENTRY-BATCH-RUNNING",
    "message": "Another entry batch is running on this accounting folder: wait for its end."
  }
}
```

</details>

## Points d'attention

- **Ordre et numérotation** : les écritures sont enregistrées dans l'ordre du tableau `entries`. C'est ce qui garantit leur numérotation, et c'est aussi pourquoi un seul lot à la fois est accepté par dossier.
- **Pas de reprise automatique d'un compte en doublon** : contrairement à `POST /entry`, une écriture dont un compte existe déjà avec le même code passe en `failed` dans le rapport.
- **Cabinets de commissaires-priseurs** : les contrôles des règles CNCJ appliqués par `POST /entry` (voir [Cabinets de commissaires-priseurs](./json.md#cabinets-de-commissaires-priseurs)) ne sont pas appliqués aux écritures d'un lot.
- **Interruption** : si le traitement d'un lot est interrompu côté MyUnisoft, il reprend à l'écriture suivant la dernière traitée, sans renvoyer celles déjà enregistrées.

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>
