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

## How to get it

1. [Install](https://molgenis.github.io/vip/get_started/installation/) VIP. It runs its tools in Apptainer containers.
2. Create a [sample sheet](https://molgenis.github.io/vip/usage/input/) that describes your data.
3. Start [running](https://molgenis.github.io/vip/get_started/start_running/).

To run it at scale, use [our HPC and AI clusters](/services/#hpc).

## Docs

- [VIP manual](https://molgenis.github.io/vip/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }})

{% include tool-news.html tool=page.name %}
