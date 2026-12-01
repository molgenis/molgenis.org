---
name: platform
permalink: /tools/platform/
title: "MOLGENIS Research Data Platform: open-source FAIR data management from your data model"
excerpt: "Create a custom data model, then capture, query and manage your data, with upload templates generated from your model and user-friendly forms."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_RELATIONAL DATABASE_1875885_blue.svg
---

MOLGENIS Research Data Platform is also known as MOLGENIS EMX2.

EMX2 platform is the backend for many of MOLGENIS applications. It provides ability to create a custom data schema.
Using this model, you get tools to capture, query and manage your data.
Quickly upload data files using templates generated from your model.
Or enter data via user friendly forms.

Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

Getting started:
1. install [molgenis platform](https://molgenis.github.io/molgenis-emx2/#/molgenis/)
2. create new database and select no template
3. use the [schema](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_schema) editor to create your model or [upload](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_updownload) a schema template

Examples:
- [Prospectively study of 1000 IBD patients from the Northern provinces of the Netherlands](http://1000ibd.org)
- [Human Functional Genomics Project](http://hfgp.bbmri.nl)
- [WormQTL - Public archive and analysis web portal for natural variation data in Caenorhabditis spp](http://www.wormqtl.org)

{% include tool-news.html tool=page.name %}
