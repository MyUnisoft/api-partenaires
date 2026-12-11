---
prev:
  text: 🐤 Introduction
  link: documentation.md
next: false
---

<span id="readme-top"></span>

# Récupérer le solde des comptes de regroupement

Les comptes de regroupement totalisent les comptes auxiliaires situés sous leur racine, **sans compensation** entre les auxiliaires débiteurs et créditeurs. Ils sont propres aux dossiers de **ventes judiciaires**. Les écritures passées directement sur un compte de regroupement ne sont pas comptées : seuls les mouvements de ses comptes auxiliaires entrent dans le cumul.

| Compte | Racine | Intitulé normatif |
| --- | --- | --- |
| `4011100` | `40111` | Fournisseurs de l'office |
| `4011300` | `40113` | Fournisseurs liés aux comptes clients |
| `4120000` | `412` | Clients – prestations de service facturées |
| `4196300` | `41963` | Fonds détenus pour le compte des clients |
| `4671000` | `4671` | Compte créditeur de regroupement des comptes auxiliaires |
| `4672000` | `4672` | Compte débiteur de regroupement des comptes auxiliaires |

Le solde de ces comptes se récupère avec la route GET `https://api.myunisoft.fr/api/v1/balance_dynamique/v2` et le type `grouping_accounts`.

> [!WARNING]
> Le header `society-id` est requis avec un accès 🔹Cabinet.

```bash
curl --location \
--request GET 'https://api.myunisoft.fr/api/v1/balance_dynamique/v2?type=grouping_accounts&start_date=20250101&end_date=20251231' \
--header 'Authorization: Bearer {{API_TOKEN}}' \
--header 'X-Third-Party-Secret: {{X-Third-Party-Secret}}' \
--header 'society-id: 1'
```

## Liste des paramètres (querystring)

| Nom | Description | Type & format | Obligatoire |
| --- | --- | --- | --- |
| type | type de balance | `string`, `grouping_accounts` | ✔️ |
| start_date | date de début de la période, incluse | `string`, "YYYYMMDD" | ✔️ |
| end_date | date de fin de la période, incluse | `string`, "YYYYMMDD" | ✔️ |

> [!IMPORTANT]
> Les dates s'écrivent sur huit chiffres, sans tiret (`20250101`). Une date au format `2025-01-01` est refusée.

Les montants sont cumulés de `start_date` à `end_date`. Pour obtenir le cumul de l'exercice, à-nouveaux compris, renseignez la date de début de l'exercice dans `start_date` (voir [Récupérer les exercices d'un dossier](../folder/exercices.md)).

Comme la balance générale, les montants incluent les écritures non validées (brouillard).

Les autres paramètres de la balance dynamique (`filter`, `cumul`, `compare`, `id_cycle`…) sont ignorés avec ce type.

## Réponse

La réponse contient les bornes retenues et une ligne par compte de regroupement, triées par numéro de compte. Un compte de regroupement sans mouvement sur la période est renvoyé avec des montants à zéro.

| Propriété | Description | Type & format |
| --- | --- | --- |
| start_date | date de début retenue | `string`, "YYYY-MM-DD" |
| end_date | date de fin retenue | `string`, "YYYY-MM-DD" |
| accounts | comptes de regroupement | `array` |
| accounts[].account_number | numéro du compte de regroupement | `string` |
| accounts[].label | intitulé du compte au plan comptable du dossier (peut différer de l'intitulé normatif) | `string` |
| accounts[].debit | cumul des débits des comptes auxiliaires | `number` |
| accounts[].credit | cumul des crédits des comptes auxiliaires | `number` |
| accounts[].debit_balance | somme des soldes débiteurs des comptes auxiliaires, en valeur absolue | `number` |
| accounts[].credit_balance | somme des soldes créditeurs des comptes auxiliaires, en valeur absolue | `number` |
| accounts[].auxiliary_accounts_with_entries | nombre de comptes auxiliaires mouvementés sur la période | `integer` |
| accounts[].auxiliary_accounts_unbalanced | nombre de comptes auxiliaires dont le solde n'est pas nul | `integer` |

> [!NOTE]
> Les soldes ne sont pas compensés : avec un auxiliaire du `4672000` débiteur de 1 000 et un autre créditeur de 200, la ligne renvoie `debit_balance` à 1 000 et `credit_balance` à 200. Les deux soldes peuvent donc être non nuls en même temps.

Les caractères non ASCII des intitulés sont échappés au format `\uXXXX` (par exemple `\u2013` pour le tiret demi-cadratin, `\u00e9` pour `é`). Tout parseur JSON décode ces séquences.

<details class="details custom-block">
  <summary>Retour JSON de l'API</summary>

```json
{
  "start_date": "2025-01-01",
  "end_date": "2025-12-31",
  "accounts": [
    {
      "account_number": "4011100",
      "label": "Fournisseurs de l'office",
      "debit": 0,
      "credit": 0,
      "debit_balance": 0,
      "credit_balance": 0,
      "auxiliary_accounts_with_entries": 0,
      "auxiliary_accounts_unbalanced": 0
    },
    {
      "account_number": "4011300",
      "label": "Fournisseurs li\u00e9s aux comptes clients",
      "debit": 0,
      "credit": 0,
      "debit_balance": 0,
      "credit_balance": 0,
      "auxiliary_accounts_with_entries": 0,
      "auxiliary_accounts_unbalanced": 0
    },
    {
      "account_number": "4120000",
      "label": "Clients \u2013 prestations de service factur\u00e9es",
      "debit": 10812,
      "credit": 11412,
      "debit_balance": 0,
      "credit_balance": 600,
      "auxiliary_accounts_with_entries": 4,
      "auxiliary_accounts_unbalanced": 2
    },
    {
      "account_number": "4196300",
      "label": "Fonds d\u00e9tenus pour le compte des clients",
      "debit": 0,
      "credit": 0,
      "debit_balance": 0,
      "credit_balance": 0,
      "auxiliary_accounts_with_entries": 0,
      "auxiliary_accounts_unbalanced": 0
    },
    {
      "account_number": "4671000",
      "label": "Ventes judiciaires \u2013 Compte cr\u00e9diteur de regroupement des comptes auxiliaires",
      "debit": 9876,
      "credit": 0,
      "debit_balance": 9876,
      "credit_balance": 0,
      "auxiliary_accounts_with_entries": 1,
      "auxiliary_accounts_unbalanced": 1
    },
    {
      "account_number": "4672000",
      "label": "Ventes judiciaires \u2013 Compte d\u00e9biteur de regroupement des comptes auxiliaires",
      "debit": 0,
      "credit": 9000,
      "debit_balance": 0,
      "credit_balance": 9000,
      "auxiliary_accounts_with_entries": 1,
      "auxiliary_accounts_unbalanced": 1
    }
  ]
}
```

</details>

<details class="details custom-block">
  <summary>Interface TypeScript</summary>

```ts
export interface GroupingAccountsBalance {
  /** Format YYYY-MM-DD */
  start_date: string;
  /** Format YYYY-MM-DD */
  end_date: string;
  accounts: GroupingAccountBalance[];
}

export interface GroupingAccountBalance {
  account_number: string;
  label: string;
  debit: number;
  credit: number;
  debit_balance: number;
  credit_balance: number;
  auxiliary_accounts_with_entries: number;
  auxiliary_accounts_unbalanced: number;
}
```

</details>

## Erreurs

| Code | Cas |
| --- | --- |
| `GBL21` | `start_date` invalide |
| `GBL22` | `end_date` invalide |
| `DATE3` | `start_date` postérieure à `end_date` |
| `GBL7` | dossier hors ventes judiciaires |

Le détail des codes est disponible dans la [gestion des codes d'erreurs](../../erreurs.md).

<p align="right">(<a href="#readme-top">retour en haut de page</a>)</p>
