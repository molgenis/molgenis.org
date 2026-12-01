---
name: platform
permalink: /platform/
title: "MOLGENIS Research Data Platform: open-source research data management from your data model"
excerpt: "Open-source research data management software: describe your data model, and get data capture forms, upload templates, search and a GraphQL API for it."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_RELATIONAL DATABASE_1875885_blue.svg
---

MOLGENIS Research Data Platform is open-source research data management software, also known as MOLGENIS EMX2. You describe your data model, and the platform gives you the database for it: data capture forms, upload templates for CSV and Excel, search and filters, and a GraphQL API. It stores your data in PostgreSQL, and it can log every change in a changelog.

It is for data managers and principal investigators who run a research database for a study, a hospital department or a consortium, and for research software engineers who build apps on top of it. Researchers looking for an open-source REDCap alternative for data capture in observational studies and registries use it too.

## Features

- Model your data in the [schema editor](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema) or as a spreadsheet, with ontology terms.
- [Data capture forms](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_forms) generated from your model.
- [Upload and download](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_updownload) your data as CSV or Excel.
- [Search and filter](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_tables) every table.
- [Role-based permissions](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_permissions) per database.
- A changelog of every edit, when you switch it on.
- A [GraphQL API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_graphql), a [batch API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_batchapi) and a [Python client](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_usingpyclient) for your scripts.
- FAIR data sharing through [RDF](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_rdf) and [Beacon v2](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_beaconv2).
- [Scripts and jobs](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_scripts_jobs) on the server, and [reports](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_reports) in SQL.

## How to get it

- [Hosting by our team](/services/#hosting): we run a private server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Run it yourself](/services/#run-it-yourself) with Docker Compose, a Linux package or a Helm chart, or [let us help your IT](/services/#own-infrastructure).

When you create a database, you start empty and design your model in the [schema editor](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema), or you pick a template:

- Data catalogue: describe cohorts, data sources and their variables. See [MOLGENIS Catalogue](/catalogue/).
- Data catalogue aggregates: counts per data collection, for a catalogue.
- Patient registry: a registry with its own catalogue. See [MOLGENIS Registry](/registry/).
- FAIR Genomes: the semantic metadata schema for reuse of NGS data in research and healthcare.
- Biobank directory: the model of the BBMRI-ERIC directory of biobanks and collections.
- ERN dashboard: a dashboard for European Reference Network registries.
- Pages: custom pages for your database.

## Examples

- [Prospective study of 1000 IBD patients from the Northern provinces of the Netherlands](http://1000ibd.org)
- [Human Functional Genomics Project](http://hfgp.bbmri.nl)
- [WormQTL: public archive and analysis web portal for natural variation data in Caenorhabditis spp](http://www.wormqtl.org)

## Docs

- [Platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/): run, use and program it, including the [GraphQL API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_graphql) and [RDF](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_rdf).
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
