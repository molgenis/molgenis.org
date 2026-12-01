---
name: registry
permalink: /registry/
title: "MOLGENIS Registry: open-source patient registry software"
excerpt: "Open-source patient registry software for rare disease and other patient groups: data capture forms, follow-up over time and a public dashboard."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_Security_1980517_blue.svg
screenshot: /images/tools/registry-rd3.jpg
---

MOLGENIS Registry is open-source patient registry software. It records patients or cases over time. Registries for rare diseases and European Reference Networks run on it.

It is for principal investigators, project managers and data managers who set up a registry for a disease or a network of hospitals. It is also an open-source REDCap alternative for a registry.

You do not need your own bioinformaticians. Our team can host and support it.

## Features

- A ready-made patient registry template that you adapt to your disease.
- Data capture forms and upload templates for the hospitals that take part.
- Follow patients over time.
- Link each patient's samples, experiments and result files, as RD3 does for rare disease.
- Role-based permissions, and a changelog of every edit when you switch it on.
- A catalogue of the registry, so researchers can find it.
- A public registry dashboard: counts, charts such as sex, age at inclusion and enrolment over time, and a map of the hospitals that take part.

<figure><a href="/images/tools/registry-rd3.jpg"><img class="screenshot" src="/images/tools/registry-rd3.jpg" width="1600" height="1155" alt="MOLGENIS-RD3, the rare disease database: an overview that counts the individuals, samples, experiments and files it holds."></a><figcaption>RD3, the rare disease database.</figcaption></figure>

## How to get it

- [Hosting by our team](/services/#hosting): we run a private server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Run the MOLGENIS Research Data Platform](/platform/) yourself, create a database from the 'Patient registry' template, and adapt the disease details.

## Examples

- [Deb-central: patient registry for Epidermolysis Bullosa](http://www.deb-central.org)
- [International registry of Microvillus Inclusion Disease (MVID) patients and associated MYO5B, STX3 and STXBP2 mutations](http://www.mvid-central.org)
- [Arrhythmogenic Right Ventricular Dysplasia/Cardiomyopathy (ARVD/C) Genetic Variants Database](https://arvc.molgeniscloud.org)
- [Open-access database on CHD7 mutations](http://www.CHD7.org)

## Docs

- [Platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
