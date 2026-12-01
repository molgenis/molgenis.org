---
name: armadillo
permalink: /armadillo/
title: "MOLGENIS Armadillo: federated analysis with DataSHIELD"
excerpt: "Federated analysis with DataSHIELD: each site keeps its data on its own Armadillo server, and researchers analyse many sites at once."
repository: https://github.com/molgenis/molgenis-service-armadillo
logo: /images/noun_data_integration_1630965_blue.svg
screenshot: /images/tools/armadillo-setup.png
---

MOLGENIS Armadillo does federated analysis with DataSHIELD. Each site keeps its individual-level data on its own Armadillo server. Researchers run privacy-preserving analyses on the data of many sites at once, and only non-disclosive results leave a site. Armadillo is a DataSHIELD server, like Opal, and MOLGENIS is an active partner in the [DataSHIELD organisation](https://wiki.datashield.org/).

It is for data stewards of cohorts and hospitals who share data without handing it over, and for researchers who analyse data from many sites in R.

## Features

- Upload CSV or TSV files in the web interface or with the Armadillo R package. Armadillo stores them as Parquet files, and other files through DataSHIELD resources.
- Views that give a researcher only the variables of their project.
- Login with your institute account through a central login service, such as Keycloak or FusionAuth, or with a username and password.
- DataSHIELD analysis profiles: ready-made sets of DataSHIELD analysis packages that you choose per server.
- Researchers analyse the data of many servers at once from R, with the DSMolgenisArmadillo package, or from a Central Analysis Server, a web RStudio. The Armadillo servers then accept traffic from that one server only.
- Lighter and quicker than Opal, because it stores Parquet files instead of a relational database.
- Runs as a Java application or in Docker.
- Support for federated learning with Flower is in development.

<figure><a href="/images/tools/armadillo-setup.png"><img class="screenshot" src="/images/tools/armadillo-setup.png" width="778" height="694" alt="Federated analysis with DataSHIELD: a researcher sends DataSHIELD analysis commands from R to three biobanks, two running Armadillo and one running Opal, and gets back only non-disclosive statistics. The data stays at each biobank."></a><figcaption>A researcher sends DataSHIELD commands to Armadillo and Opal servers, and gets back only non-disclosive statistics.</figcaption></figure>

## How to get it

- [Hosting by our team](/services/#hosting): we run an Armadillo server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Install Armadillo](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/) on your own server, [upload data](https://molgenis.github.io/molgenis-service-armadillo/pages/basic_usage/) and [install DataSHIELD analysis packages and grant access](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/armadillo_management/), or [let us help your IT](/services/#own-infrastructure).

## Docs

- [Armadillo manual](https://molgenis.github.io/molgenis-service-armadillo/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
