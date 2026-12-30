---
name: platform
permalink: /platform/
title: "MOLGENIS Platform: open-source research database"
excerpt: "Open-source research data management software for health and other research: a database, forms and an API from your own data model."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_RELATIONAL DATABASE_1875885_blue.svg
icon: '<rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/>'
screenshot: /images/tools/platform-features.jpg
get_started:
  - {name: Docs, url: "https://molgenis.github.io/molgenis-emx2/#/molgenis/"}
  - {name: Install, url: "https://molgenis.github.io/molgenis-emx2/#/molgenis/run"}
  - {name: Source code, url: "https://github.com/molgenis/molgenis-emx2"}
---

MOLGENIS Platform is open-source research data management software, also known as MOLGENIS EMX2, the name of its code. You describe your data model, and the platform creates the database tables, the forms and the API for it right away, with no code to write. Your data is stored in PostgreSQL.

It is for data managers and principal investigators who run a research database for a study, a hospital department or a consortium. Data scientists and data engineers read and load the data with their own scripts and pipelines, and research software engineers build apps on top of it.

## What is a research data platform?

A research data platform is the place where a research team collects, links and shares its data while the study runs. MOLGENIS Platform is an open-source research data platform. It replaces separate spreadsheets and files with one research database that the whole team can search, each person with their own access rights.

## Features

- Model your data in the [schema editor](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema) or as a spreadsheet, with ontology terms.
- [Data capture forms](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_forms) generated from your model.
- [Upload and download](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_updownload) your data as CSV or Excel.
- [Search and filter](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_tables) every table.
- Dashboards with counts, bar, column, pie and scatter charts, and maps.
- [Role-based permissions](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_permissions) per database.
- A changelog of every edit, when you switch it on.
- A [GraphQL API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_graphql), a [REST API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_batchapi) for CSV, Excel and JSON, and a [Python client](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_usingpyclient) for your scripts.
- FAIR data sharing through [RDF](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_rdf) and [Beacon v2](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_beaconv2).
- [Scripts and jobs](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_scripts_jobs) on the server, and [reports](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_reports) in SQL.

<figure><a href="/images/tools/platform-features.png"><img class="screenshot" src="/images/tools/platform-features.jpg" width="1100" height="1098" alt="How the MOLGENIS Platform works. You describe your data model in the schema designer; the platform builds the database, the screens and the APIs, and stores your data in PostgreSQL. For data managers and researchers you get a table navigator, queries and filters, data entry forms, batch upload from CSV and Excel, dashboards and maps, custom home pages, login with OpenID, SURFconext or LS Login, and templates. For data scientists, data engineers and developers you get jobs and scripts in Python and bash, a Python client, a GraphQL and JSON API, and a semantic API with RDF and SHACL."></a><figcaption>How the platform turns your data model into a database, and what each kind of user gets.</figcaption></figure>

## Link your data with any data model

You decide which tables and fields you need, and how they link to each other. That can be patients and their visits, the collections of a biobank, or experiments on model organisms. Start with an empty database, or with one of our [templates](#templates-reusable-fair-data-models).

When your study changes, you change the model, and the database, the forms and the API change with it.

Most of our users work in health research, but the platform is not limited to health. Your data model decides what the database is about. WormQTL, for example, runs on an earlier version of MOLGENIS and holds genetic variation data of worms.

### Example: link genomics and other omics data to patients and samples

Link each patient to their samples, each sample to the experiments done on it, and each experiment to the files it produced, as RD3, the rare disease database on the [Registry page](/registry/), does. You can then ask one question across all of them, such as which RNA files you have from patients with a certain diagnosis.

The 'Patient registry' template has these tables ready, for short- and long-read genome sequencing, RNA sequencing and optical genome mapping. For other data, such as proteomics or imaging, you add your own tables. The files can stay on your own storage, or go to our [large data storage](/services/#storage). The database records where each one is.

## How it compares to other solutions

- **Data repositories**, such as Dataverse, Figshare and Zenodo, keep datasets as files that others can find and cite.
- **Data capture systems**, such as Castor, OpenClinica and REDCap, collect the data of a study with forms.
- **Lab data systems**, such as LabKey, keep track of samples, workflows and results in the lab.
- **Project data platforms**, such as FAIRDOM-SEEK, share the datasets, models and procedures of a research project.
- **Data modelling standards**, such as ISA-Tab and LinkML, describe how data is structured, in files that other tools can read.
- **Database API tools**, such as Directus and Hasura, generate an API on top of your database.
- **MOLGENIS** turns your data model into a working research database, with forms and APIs. It links patients, samples, experiments, files and whatever else you model. You enter data in forms, or upload CSV and Excel files. Other systems and your scripts use the GraphQL API or the REST API, which takes CSV, Excel and JSON. They can also read your data as RDF, for linked data.

## How to get it

- [Hosting by our team](/services/#hosting): we run a private server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Run it yourself](/services/#run-it-yourself) with Docker Compose, a Linux package or a Helm chart, or [let our team do the technical management](/services/#own-infrastructure).

## Templates: reusable FAIR data models

Every template is a reusable FAIR data model and metadata schema: a common data model that all databases built from it share. When you create a database, you start empty and design your model in the [schema editor](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema), or you pick a template:

- Data catalogue: describe cohorts, data sources and their variables. See [MOLGENIS Catalogue](/catalogue/).
- Data catalogue aggregates: counts per data collection, for a catalogue.
- Patient registry: a registry with its own catalogue. See [MOLGENIS Registry](/registry/).
- FAIR Genomes: the semantic metadata schema for reuse of NGS data in research and healthcare.
- Biobank directory: the model of the BBMRI-ERIC directory of biobanks and collections.
- Registry dashboard: counts, charts and a map for a registry.
- Pages: custom pages for your database.

## Run it yourself

- Try it on your own computer with [Docker Compose](https://molgenis.github.io/molgenis-emx2/#/molgenis/run_docker), in about 3 minutes.
- Run it in production with [Java 21 and PostgreSQL 15](https://molgenis.github.io/molgenis-emx2/#/molgenis/run_java), or on Kubernetes with the [Helm chart](https://molgenis.github.io/molgenis-emx2/#/molgenis/run_helm).
- Connect your institute login through [OIDC](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_permissions), and make daily [backups](https://molgenis.github.io/molgenis-emx2/#/molgenis/run_backup).

## Examples

- [Prospective study of 1000 IBD patients from the Northern provinces of the Netherlands](http://1000ibd.org)
- [Human Functional Genomics Project](http://hfgp.bbmri.nl)
- [WormQTL: public archive and analysis web portal for natural variation data in Caenorhabditis spp](http://www.wormqtl.org)

## Docs

- [Platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/): how to run, use and program it.
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
