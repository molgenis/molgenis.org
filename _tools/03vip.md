---
name: vip
permalink: /vip/
title: "MOLGENIS VIP: variant interpretation pipeline for rare disease"
excerpt: "Variant interpretation for rare disease diagnostics: an open-source pipeline for short- and long-read sequencing data, with CAPICE pathogenicity prediction, variant prioritization and interactive reports."
repository: https://github.com/molgenis/vip
logo: /images/noun_Workflow_1110086_blue.svg
---

MOLGENIS VIP is an open-source pipeline for variant interpretation for rare disease. It takes short- and long-read sequencing data, annotates and prioritizes the variants with best-practice annotations, classification trees and CAPICE pathogenicity prediction, and produces interactive reports for diagnostic decision support.

It is for clinical geneticists, laboratory specialists and bioinformaticians in genome diagnostics, and for researchers who look for the cause of a rare disease.

## Features

- Short- and long-read sequencing data.
- Best-practice annotations and classification trees.
- CAPICE pathogenicity prediction.
- Variant prioritization for rare disease diagnostics.
- Interactive reports for decision support.
- Runs its tools in Apptainer containers, on your own computer or on an HPC cluster.

## How to get it

- [Our team runs VIP for you](/services/#hpc) on our HPC and AI clusters.
- Run it yourself: [install](https://molgenis.github.io/vip/get_started/installation/) VIP, which runs its tools in Apptainer containers, create a [sample sheet](https://molgenis.github.io/vip/usage/input/) that describes your data, and start [running](https://molgenis.github.io/vip/get_started/start_running/).

## Docs

- [VIP manual](https://molgenis.github.io/vip/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
