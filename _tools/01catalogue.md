---
name: catalogue
permalink: /catalogue/
title: "MOLGENIS Catalogue: open-source health data catalogue software"
excerpt: "Open-source research data catalogue software for health: make cohorts, biobanks and samples findable and requestable, with HealthDCAT-AP terms."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_Share_2020990_blue.svg
icon: '<circle cx="11" cy="11" r="8"/><path d="m21 21-4.35-4.35"/>'
screenshot: /images/tools/catalogue-network.jpg
get_started:
  - {name: Live catalogue, url: "https://molgeniscatalogue.org/"}
  - {name: Docs, url: "https://molgenis.github.io/molgenis-emx2/#/catalogue/"}
  - {name: Install, url: "https://molgenis.github.io/molgenis-emx2/#/molgenis/run"}
  - {name: Source code, url: "https://github.com/molgenis/molgenis-emx2"}
---

MOLGENIS Catalogue is open-source research data catalogue software for health. It makes cohorts, biobanks, registries and their samples findable, so that researchers can find data for their study and ask to use it. The catalogue holds metadata only, never the data values themselves.

It is for consortia, data stewards and data managers who must make their data findable, and for researchers who search for cohorts, samples and variables. With each partner, we grow and refine the metadata options for the benefit of all. To not be overwhelmed, you can run a personal profile that suits your organisation.

There are two ways to use it. [Join the shared European catalogue](#join-the-shared-european-catalogue) and build it together with other organisations, or [get your own catalogue](#how-to-get-it).

The catalogue publishes its metadata in standard formats, so that national and European portals can collect it automatically. It uses DCAT-AP, the European standard for describing datasets, with terms from HealthDCAT-AP, the health version for the European Health Data Space (EHDS). Each catalogue can also serve as a [FAIR Data Point (FDP)](https://specs.fairdatapoint.org/), a standard web service that makes metadata findable. Health-RI, the Dutch national health data infrastructure, already collects the metadata of MOLGENIS catalogues this way. This is also how data holders under the EHDS can publish their dataset descriptions to a health data access body.

To see exactly what we support, read the [SHACL shapes](https://github.com/molgenis/molgenis-emx2/tree/master/data/_shacl) in our code: the machine-readable rules that a metadata export must pass. The [RDF manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_rdf) explains them.

## What is a research data catalogue?

A research data catalogue describes the data that an organisation or a network holds, so that others can find it and reuse it. It is also called a metadata catalogue or a data catalog. For each study you read who took part, what was collected, whom to contact and under which conditions you can use the data. The data itself stays where it is.

MOLGENIS Catalogue goes down to the variables that each study collects, and shows how they map to the common data model of a network. You can compare studies before you ask for access.

Example research data catalogues that run on MOLGENIS:

- [UMCG Research Data Catalogue](https://umcgresearchdatacatalogue.nl/): clinical studies, cohorts, databanks and biobanks
- [Health Data Space Utrecht](https://catalogue.hdsu.nl/): research projects with health data from the Utrecht region
- [Datapoort Noord](https://catalogue.datapoortnoord.nl/): data sources in the north of the Netherlands

## Join the shared European catalogue

Research networks, projects and institutions build one public catalogue together: the [European Health Research Data and Samples Catalogue](https://molgeniscatalogue.org/). It describes more than 1,100 collections and 3,500 harmonised variables.

Each network or project has its own catalogue in it, such as the [EU Child Cohort Network](https://molgeniscatalogue.org/EUChildNetwork) and the [Netherlands Cohorts Consortium](https://molgeniscatalogue.org/NCC). Researchers search one of these catalogues, or all of them at once.

Any consortium can join, and so can an institution that is not part of one. A group of active consortia pays for the catalogue. To join, email [support@molgenis.org](mailto:support@molgenis.org).

Get your own catalogue instead if you want it private or on your own web address.

## Features

- Describe collections, such as cohorts, biobanks, registries and data sources, and the networks they belong to: contents, design, contacts, and access and usage conditions.
- Record the tools and services that an organisation offers, next to its data.
- Data dictionaries: the variables each collection collects.
- Common data models and harmonisations: how source variables map to the variables of a network.
- Search and filter across catalogues, collections, networks and variables.
- A separate workspace for each data source, where it fills out its own metadata before it is published.
- Upload variable metadata from spreadsheets.
- Researchers select the collections they need and request access, where the catalogue has this turned on.

<figure><a href="/images/tools/catalogue-network.jpg"><img class="screenshot" src="/images/tools/catalogue-network.jpg" width="1600" height="835" alt="The catalogue of the EU Child Cohort Network on molgeniscatalogue.org: 49 data and sample collections, 3 networks and 2405 harmonised variables, each with a button to browse them."></a><figcaption>The catalogue of the EU Child Cohort Network on molgeniscatalogue.org.</figcaption></figure>

## How it compares to other solutions

- **Data portals**, such as CKAN, describe each dataset with general fields that you can extend, and hold the files or links to them.
- **Data repositories**, such as Dataverse, Figshare and Zenodo, keep datasets as files that others can find and cite.
- **Company data catalogues**, such as DataHub and OpenMetadata, describe the tables, dashboards and pipelines in the IT systems of an organisation.
- **MOLGENIS Catalogue** describes the study behind the data: who took part, which variables and samples were collected, and how the variables compare with other studies. You can add your own fields and tables in the [schema editor](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema), which then show in the forms, the tables and the API. It runs on the [MOLGENIS Platform](/platform/), so one server can hold your catalogue and also the data of your registry or study.

## How to get it

- [Join the shared European catalogue](#join-the-shared-european-catalogue): any consortium can.
- Get your own catalogue: [hosting by our team](/services/#hosting), [start it on SURF Research Cloud](/services/#surf), or [run the MOLGENIS Platform](/platform/) yourself and create a database from the 'Data catalogue' template.

## More public catalogues

- [European directory of biobank collections (BBMRI-ERIC)](http://directory.bbmri-eric.eu)
- [Dutch catalogue of human data and sample collections (BBMRI-NL)](http://catalogue.bbmri.nl)
- [Catalogue of rare disease samples (RD-Connect)](http://samples.rd-connect.eu)
- [Dutch catalogue of pathology samples (PALGA)](http://www.palgaopenbaredatabank.nl/)

## Docs

- [Catalogue manual](https://molgenis.github.io/molgenis-emx2/#/catalogue/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
