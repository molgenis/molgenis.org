---
name: armadillo
permalink: /armadillo/
title: "MOLGENIS Armadillo: open-source federated analysis with DataSHIELD"
excerpt: "Open-source federated analysis with DataSHIELD: privacy-preserving analysis of cohort and hospital data that stays on each site's own Armadillo server."
repository: https://github.com/molgenis/molgenis-service-armadillo
logo: /images/noun_data_integration_1630965_blue.svg
icon: '<circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><path d="M8.59 13.51l6.83 3.98M15.41 6.51l-6.82 3.98"/>'
screenshot: /images/tools/armadillo-setup.png
get_started:
  - {name: Install, url: "https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/"}
  - {name: Source code, url: "https://github.com/molgenis/molgenis-service-armadillo"}
---

MOLGENIS Armadillo does federated analysis with DataSHIELD, the open-source R software for analysing data that stays where it is. Each site keeps its individual-level data on its own Armadillo server. Researchers analyse the data of many sites at once, and only summary results that cannot identify a person leave a site. DataSHIELD needs a server at each site: Armadillo is one, Opal from OBiBa is the other. MOLGENIS is an active partner in the [DataSHIELD organisation](https://wiki.datashield.org/).

We are extending Armadillo to federated learning with Flower, and piloting vantage6. Armadillo then covers privacy-preserving analysis of sensitive health data in one place.

It is for data stewards of cohorts and hospitals who share data without handing it over, and for researchers who analyse data from many sites in R.

## What is federated analysis?

Federated analysis is a way to analyse the data of several sites together when that data cannot be brought to one place, for legal, ethical or practical reasons. Together, the sites give a study more statistical power and a more diverse group of participants. They also make it possible to study rare outcomes, and to check whether a finding holds elsewhere.

The researcher sends the analysis to each site. Each site runs it on its own data and returns only summary results, which the researcher combines. The patient records stay where they are, so hospitals and cohorts can do one study together without sharing them.

## Features

- Privacy-preserving analysis: individual-level data never leaves the site. Each DataSHIELD function checks its result before it leaves, for example against a minimum cell count that the data owner sets, so researchers get only summary statistics that cannot identify a person.
- Upload CSV or TSV files in the web interface or with the Armadillo R package. Armadillo stores them as Parquet files, a compact file format for tables, and other files through DataSHIELD resources.
- Views that give a researcher only the variables of their project.
- Login with your institute account through a central login service, such as Keycloak or FusionAuth, or with a username and password.
- DataSHIELD analysis profiles: ready-made sets of DataSHIELD analysis packages that you choose per server.
- Researchers analyse the data of many servers at once from R, with the DSMolgenisArmadillo package, or from a Central Analysis Server, a web RStudio that we run. Each Armadillo server can then refuse every connection except the one from that analysis server.
- [Lighter and quicker than Opal](https://molgenis.github.io/molgenis-service-armadillo/pages/armadillo_vs_opal/) in a benchmark on equal machines, because it stores Parquet files instead of a relational database.
- Runs as a Java application or in Docker.
- Support for federated learning with Flower is in development.

<figure><a href="/images/tools/armadillo-setup.png"><img class="screenshot" src="/images/tools/armadillo-setup.png" width="778" height="694" alt="Federated analysis with DataSHIELD: a researcher sends DataSHIELD analysis commands from R to three biobanks, two running Armadillo and one running Opal, and gets back only non-disclosive statistics. The data stays at each biobank."></a><figcaption>A researcher sends DataSHIELD commands to Armadillo and Opal servers, and gets back only non-disclosive statistics.</figcaption></figure>

## How it compares to other solutions

- **Federated learning platforms**, such as Flower and vantage6, send algorithms to each site, for example to train a model.
- **Data management software with DataSHIELD**, such as Opal, imports, transforms and describes the data, and also lets researchers analyse it with DataSHIELD.
- **MOLGENIS Armadillo** is a compact server made for DataSHIELD. Researchers use ready-made analysis functions in R, and each function checks its result before it leaves the site.

## How to get it

- [Hosting by our team](/services/#hosting): we run an Armadillo server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Install Armadillo](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/) on your own server, with Java 21 and Docker, sized by the number of participants, [upload data](https://molgenis.github.io/molgenis-service-armadillo/pages/basic_usage/) and [install DataSHIELD analysis packages and grant access](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/armadillo_management/), or [let us help your IT](/services/#own-infrastructure).

## Used by

Networks use Armadillo for federated data analysis across their sites, among them the [Netherlands Cohorts Consortium (NCC)](/communities.html#ncc), the [EU Child Cohort Network](/communities.html#lifecycle) of the LifeCycle project, and [ATHLETE](/communities.html#athlete).

## Docs

- [Armadillo manual](https://molgenis.github.io/molgenis-service-armadillo/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
