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

MOLGENIS Catalogue is an open-source data catalog and metadata management tool for health research. It makes health data, samples and tools findable, interoperable and requestable. As a health data catalogue, it describes cohorts, biobanks, registries and other data sources, the variables they collect and how they are harmonised, so researchers can find data for their study. The catalogue holds metadata only, never the data values themselves.

It is for consortia, data stewards and data managers who must make their data findable, and for researchers who search for cohorts, samples and variables. With each partner, we grow and refine the metadata options for the benefit of all. To not be overwhelmed, you can run a personal profile that suits your organisation.

You can run it yourself, join our open access [European catalogue](https://molgeniscatalogue.org), or get a private catalogue as a service.

The catalogue publishes its metadata in standard formats, so that national and European portals can collect it automatically. It uses DCAT-AP, the European standard for describing datasets, HealthDCAT-AP, the health version of DCAT-AP for the European Health Data Space (EHDS). Each catalogue can also serve as a [FAIR Data Point (FDP)](https://specs.fairdatapoint.org/), a standard web service that makes metadata findable. Health-RI, the Dutch national health data infrastructure, already collects the metadata of MOLGENIS catalogues this way. This is also how data holders under the EHDS can publish their dataset descriptions to a health data access body.

To see exactly what we support, read the [SHACL shapes](https://github.com/molgenis/molgenis-emx2/tree/master/data/_shacl) in our code: the machine-readable rules that a metadata export must pass. The [RDF manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_rdf) explains them.

## Features

- Describe collections, such as cohorts, biobanks, registries and data sources, and the networks they belong to: contents, design, contacts, and access and usage conditions.
- Data dictionaries: the variables each collection collects.
- Common data models and harmonisations: how source variables map to the variables of a network.
- Search and filter across catalogues, collections, networks and variables.
- A separate workspace for each data source, where it fills out its own metadata before it is published.
- Upload variable metadata from spreadsheets.
- Researchers select the collections they need and request access.

<figure><a href="/images/tools/catalogue-network.jpg"><img class="screenshot" src="/images/tools/catalogue-network.jpg" width="1600" height="835" alt="The catalogue of the EU Child Cohort Network on molgeniscatalogue.org: 49 data and sample collections, 3 networks and 2405 harmonised variables, each with a button to browse them."></a><figcaption>The catalogue of the EU Child Cohort Network on molgeniscatalogue.org.</figcaption></figure>

## How to get it

- Join the [shared MOLGENIS data catalogue](/communities.html#multi-center-cohort-studies): any consortium can.
- Get your own catalogue: [hosting by our team](/services/#hosting), [start it on SURF Research Cloud](/services/#surf), or [run the MOLGENIS Research Data Platform](/platform/) yourself and create a database from the 'Data catalogue' template.

## Public instances

- [European health data and sample network catalogue](https://molgeniscatalogue.org/)
- [UMCG Research Data Catalogue](https://umcgresearchdatacatalogue.nl/)
- [European directory of biobank collections (BBMRI-ERIC)](http://directory.bbmri-eric.eu)
- [Dutch catalogue of human data and sample collections (BBMRI-NL)](http://catalogue.bbmri.nl)
- [Catalogue of rare disease samples (RD-Connect)](http://samples.rd-connect.eu)
- [Dutch catalogue of pathology samples (PALGA)](http://www.palgaopenbaredatabank.nl/)
- [Health data space Utrecht Catalogue](https://catalogue.hdsu.nl/)
- [Datapoort Metadata Catalogus](https://catalogue.datapoortnoord.nl/)

## Docs

- [Catalogue manual](https://molgenis.github.io/molgenis-emx2/#/catalogue/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
