---
name: armadillo
permalink: /armadillo/
title: "MOLGENIS Armadillo: federated analysis with DataSHIELD and Flower"
excerpt: "Federated analysis with DataSHIELD and Flower: each site keeps its individual-level data on its own Armadillo server, and researchers analyse the data of many sites without moving it."
repository: https://github.com/molgenis/molgenis-service-armadillo
logo: /images/noun_data_integration_1630965_blue.svg
---

MOLGENIS Armadillo does federated analysis with DataSHIELD and Flower. Each site keeps its individual-level data on its own Armadillo server. Researchers run privacy-preserving analyses on the data of many sites at once, and only non-disclosive results leave a site. Armadillo is a DataSHIELD server, like Opal, and MOLGENIS is an active partner in the [DataSHIELD organisation](https://wiki.datashield.org/).

It is for data stewards of cohorts and hospitals who share data without handing it over, and for researchers who analyse data from many sites in R.

Data stewards manage data projects in the efficient Parquet format, grant access through a central login service such as Keycloak, and choose the DataSHIELD analysis profiles a server offers.

## How to get it

- [Hosting by our team](/services/#hosting): we run an Armadillo server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Install Armadillo](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/) on your own server, [upload data](https://molgenis.github.io/molgenis-service-armadillo/pages/basic_usage/) and [install DataSHIELD analysis packages and grant access](https://molgenis.github.io/molgenis-service-armadillo/pages/install_management/armadillo_management/), or [let us help your IT](/services/#own-infrastructure).

## Docs

- [Armadillo manual](https://molgenis.github.io/molgenis-service-armadillo/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
