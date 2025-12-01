# BOAMP.fr Tender Scraper

![banner](https://i.imgur.com/M1CFis6.png)

Welcome to the BOAMP.fr Tender Scraper! This actor extracts procurement notices from the Bulletin officiel des annonces des marches publics (BOAMP). Use it to capture both list pages and single tender details enriched with the key metadata already normalized for analytics.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-DLYKCdjJ3xNRcMP2A-I5rvdWSXQ3-Screenshot_2025-11-11_at_21.42.11.png" alt="Boamp.fr Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/boamp-fr-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.1` |
| **Last Update** | Dec 1, 2025 |

---



The scraper works directly with BOAMP search and detail endpoints. Point it to either a list search URL or a detail URL and the actor will handle pagination, field mapping, and `maxItems` limits automatically.


## 💻 Integration Examples

This repository includes example code showing how to integrate the `boamp-fr-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## Use Cases

- **Market Intelligence** - Track new tenders by keyword, geography, or status.
- **Sales Enablement** - Keep your B2G pipeline filled with the latest opportunities and buyer contacts.
- **Compliance & Audit** - Archive notices with publication timestamps and metadata for internal tracking.
- **Data Aggregation** - Combine BOAMP data with other procurement sources for dashboards or BI tools.

## Input Fields

- `startUrls` _(array, required)_: BOAMP URLs to crawl. Accepts `/pages/recherche` list URLs as well as `/pages/avis` detail URLs.
- `maxItems` _(integer, optional)_: Maximum number of tender details to process. When omitted, the crawler continues until no more list results are available.
- `proxyConfiguration` _(object, optional)_: Standard Apify proxy settings. BOAMP usually works without proxy, but you can enable Apify Proxy if you prefer.

> **Tips**
>
> - For list URLs, build the filters on boamp.fr, then copy the full URL (it usually contains `q.filtre_etat`, `rows`, `start`, etc.).
> - For detail URLs, make sure the `q` parameter includes `idweb:"YY-NNNNN"`, as seen in the browser when opening a tender detail.

## Input Examples

```json
{
  "startUrls": [
    {
      "url": "https://www.boamp.fr/pages/recherche/?q.filtre_etat=En%20cours&sort=dateparution&rows=20&start=0&disjunctive.type_marche=true&disjunctive.nature=true" //list url
    },
    {
      "url": "https://www.boamp.fr/pages/avis/?q=idweb:%2225-124955%22" //detail url
    }
  ],
  "maxItems": 60,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Output

```json
{
  "url": "https://www.boamp.fr/avis/detail/24-123456",
  "datasetId": "boamp",
  "recordId": "5b7c4d1aefb51",
  "recordTimestamp": "2024-05-03T09:12:00+00:00",
  "id": "2024-123456",
  "idweb": "24-123456",
  "filename": "avis_24-123456.pdf",
  "objet": "Maintenance du reseau d''eclairage public",
  "description": "Prestations de maintenance corrective et preventive...",
  "nomAcheteur": "Ville de Paris",
  "siret": "21750001600019",
  "codeIdentificationNational": "FI123456",
  "villeAcheteur": "Paris",
  "cpAcheteur": "75001",
  "urlDocConsul": "https://marches.max.fr/doc/24-123456",
  "identifiantInterne": "DP-2024-EL-05",
  "contactEmail": "marchespublics@paris.fr",
  "contactTel": "+33 1 42 76 40 40",
  "procedureLibelle": "Appel d''offres ouvert",
  "typeProcedure": "AO",
  "procedureCategorise": "formalise",
  "etat": "En cours",
  "nature": "Travaux",
  "natureLibelle": "Travaux",
  "natureCategorise": "travaux",
  "natureCategoriseLibelle": "Travaux",
  "perimetre": "National",
  "famille": "INFRA",
  "familleLibelle": "Infrastructures",
  "typeAvis": "Avis d''appel public a la concurrence",
  "typeMarche": "travaux",
  "typeMarcheFacette": "Travaux",
  "codeDepartement": "75",
  "lieuExecution": {
    "codePostal": "75001",
    "ville": "Paris"
  },
  "cpv": "50232100",
  "dc": "DCE",
  "descripteurCode": "1234",
  "descripteurLibelle": "Maintenance eclairage",
  "dateParution": "2024-05-02",
  "dateLimiteReponse": "2024-06-03",
  "dateFinDiffusion": "2024-11-03",
  "dureeMois": "48",
  "criteres": "Price 60%, Technical value 40%",
  "infoComplementaire": "Mandatory site visit on 15/05/2024"
}
```

## Why Use This Scraper?

- **API-friendly** - Leverages the official Opendatasoft endpoints for speed and stability.
- **URL Auto-detection** - Distinguishes between list and detail URLs, then builds follow-up requests automatically.
- **Smart Pagination** - Computes pages from `start`/`rows` parameters to avoid missing records.
- **Rich Data** - Combines `fields`, `gestion`, and `donnees` sections into a unified tender object.

## FAQ

- **Do I need a proxy?** Not necessarily, but Apify Proxy helps if you face geo or rate limits.
- **How do I cap the results?** Set `maxItems`; the crawler stops once that many detail records are pushed.
- **Can I seed multiple URLs?** Yes, add as many objects as you like in `startUrls` and the actor will queue each.
- **What happens with non-BOAMP URLs?** They are skipped because the helper functions validate the domain.

## Other Scrapers

Looking for similar procurement sources? Try:

- [France Travail Scraper](https://apify.com/lexis-solutions/france-travail-scraper)
- [EU Tenders (TED) Scraper](https://apify.com/lexis-solutions/eures-eu-jobs-scraper)
- [Companies House UK Scraper](https://apify.com/lexis-solutions/companies-house-uk-scraper)
- [UK Business Licence Scraper](https://apify.com/lexis-solutions/uk-business-licence-scraper)

---

**Need help or a custom solution?** Lexis Solutions is an official Apify Partner. Reach us via [email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).

**Support our work** by leaving a review on our [partner profile](https://apify.com/partners/find/lexis-solutions/review) and the scrapers you use. Thank you!
