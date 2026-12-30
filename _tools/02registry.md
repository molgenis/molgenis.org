---
name: registry
permalink: /registry/
title: "MOLGENIS Registry: open-source patient and rare disease registry"
excerpt: "Open-source patient registry software for hospitals and rare disease networks: link clinical, sample, omics and imaging data. Self-hosted or hosted for you."
repository: https://github.com/molgenis/molgenis-emx2
logo: /images/noun_Security_1980517_blue.svg
icon: '<path d="M9 12h6m-6 4h6m2 5H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5.586a1 1 0 0 1 .707.293l5.414 5.414a1 1 0 0 1 .293.707V19a2 2 0 0 1-2 2z"/>'
screenshot: /images/tools/registry-rd3.jpg
get_started:
  - {name: Example registry, url: "https://arvc.molgeniscloud.org"}
  - {name: Docs, url: "https://molgenis.github.io/molgenis-emx2/#/molgenis/"}
  - {name: Install, url: "https://molgenis.github.io/molgenis-emx2/#/molgenis/run"}
  - {name: Source code, url: "https://github.com/molgenis/molgenis-emx2"}
---

MOLGENIS Registry is open-source patient registry software, also used as a research database. It manages the clinical data, samples, omics and imaging data of patients and healthy research participants, over time. Several European Reference Networks use it as their rare disease registry. Several consortia use it to describe their cohorts, samples and experiments in detail, down to the files in their data lake. You can then search across all of it at once, and select data for analysis. Our team can also [store your large omics and imaging files](/services/#storage).

It is for principal investigators, project managers and data managers who set up a registry for a disease or a network of hospitals. It is also open-source EDC software, for electronic data capture in observational clinical research, and a REDCap alternative. If your patients fill in questionnaires in REDCap, you can load that data into MOLGENIS with a script, and link it to their samples, images and omics data.

Our team can host it for you, with daily backups and support during office hours, so you need no IT staff of your own.

## What is a patient registry?

A patient registry collects the same information about every patient with a certain disease or treatment, often from several hospitals, and follows them over the years. Researchers use it to learn how a disease develops and how well treatments work. This matters most for rare diseases, where one hospital sees only a few patients.

## Features

- A ready-made registry template that you adapt to your study or disease.
- Data capture forms and upload templates for the hospitals that take part.
- Follow patients over time.
- Link each patient's samples, experiments and result files, like RD3, the rare disease database, does (see figure).
- Role-based permissions, and a changelog of every edit when you switch it on.
- A catalogue of the registry, so researchers can find it.
- A public registry dashboard: counts, charts such as sex, age at inclusion and enrolment over time, and a map of the hospitals that take part.

<figure><a href="/images/tools/registry-rd3.jpg"><img class="screenshot" src="/images/tools/registry-rd3.jpg" width="1600" height="1155" alt="MOLGENIS-RD3, the rare disease database: an overview that counts the individuals, samples, experiments and files it holds."></a><figcaption>RD3, the rare disease database.</figcaption></figure>

## How it compares to other solutions

- **Data capture systems**, such as Castor, OpenClinica and REDCap, collect the data of a study with forms.
- **Rare disease registry software**, such as OSSE, builds a registry for one disease, with web forms.
- **Mutation database software**, such as LOVD, collects and shows the variants found in each gene, with their phenotypes.
- **MOLGENIS Registry** also has forms, and links each patient to their samples, experiments, files and gene variants. You can change the data model yourself, and the registry comes with a catalogue so that researchers can find it.

## How to get it

- [Hosting by our team](/services/#hosting): we run a private server for you.
- [Start it yourself on SURF Research Cloud](/services/#surf), for Dutch research institutions.
- [Run the MOLGENIS Platform](/platform/) yourself, create a database from the 'Patient registry' template, and adapt the disease details.

## A registry for a university hospital

A university hospital can run all its research registries on one MOLGENIS server.

- **On your own servers, or hosted by us.** Your IT installs it on Linux or Kubernetes, and [we can help](/services/#own-infrastructure). Or [our team operates it for you](/services/#hosting) in UMCG's Microsoft Azure environment, under UMCG's information security policies, which include ISO 27001 certification.
- **Access rights per registry.** Each registry is its own database, with its own managers, editors and viewers. Some users can see only counts, not patients. Staff sign in with their hospital account through OpenID Connect.
- **Several hospitals in one registry.** Give each hospital a role that sees and edits only its own patients, while the coordinating centre sees all of them. Or give each hospital its own registry, as NESTOR does for hereditary cancer risk.

## Gene variant and mutation databases

A gene variant database, also called a mutation database, collects the variants found in one or more genes and what they mean for patients. The 'Patient registry' template has tables for variants and for their interpretation. They record the gene, the HGVS notation, the classification, the disease and the patient.

Example gene variant databases that run on MOLGENIS:

- [DEB registry (deb-central)](https://deb-central.org/): patients with dystrophic epidermolysis bullosa and their variants in COL7A1
- [ARVD/C Genetic Variants Database](https://arvc.molgeniscloud.org): variants in the genes that cause arrhythmogenic right ventricular cardiomyopathy
- [CHD7 database](https://www.chd7.org): variants in the CHD7 gene, which causes CHARGE syndrome, with the phenotype of the patients
- [MVID registry](http://www.mvid-central.org): patients with microvillus inclusion disease and their variants in MYO5B, STX3 and STXBP2

## Used by

- [ERDERA](https://erdera.org/), the European Rare Diseases Research Alliance
- [UNCAN-connect](/communities.html#uncan-connect), a data deposition template for cancer research data (planned)
- [ERN CRANIO registry](https://www.ern-cranio.eu/ern-cranio-registry/), for rare craniofacial anomalies and ear, nose and throat disorders
- [ERN GENTURIS registry](https://www.genturis.eu/l=eng/research/genturis-registry.html), for genetic tumour risk syndromes
- [ERN ITHACA registry](https://ern-ithaca.eu/our-research-activities/iliad/), for rare malformation syndromes and intellectual disability
- [ERN ReCONNET](https://ern-reconnet.eu/), for rare connective tissue and musculoskeletal diseases (registry planned)
- [ERN-Skin ERRAS registry](https://ern-skin.eu/erras-registry/), for rare and undiagnosed skin diseases
- NESTOR, the Dutch registry of hereditary cancer risk, with a registry in each university medical centre

## Docs

- [Platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
