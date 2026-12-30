---
name: vip
permalink: /vip/
title: "MOLGENIS VIP: open-source variant interpretation for rare disease"
excerpt: "Open-source variant interpretation pipeline for rare disease and genome diagnostics: short-read and long-read whole genome sequencing, with interactive reports."
repository: https://github.com/molgenis/vip
logo: /images/noun_Workflow_1110086_blue.svg
icon: '<path d="M8 2c0 5 8 5 8 10s-8 5-8 10"/><path d="M16 2c0 5-8 5-8 10s8 5 8 10"/><path d="M9 6h6M9 18h6"/>'
screenshot: /images/tools/vip-report.png
get_started:
  - {name: Install, url: "https://molgenis.github.io/vip/get_started/installation/"}
  - {name: Source code, url: "https://github.com/molgenis/vip"}
---

MOLGENIS VIP is an open-source genome diagnostics bioinformatics pipeline for variant interpretation in rare disease. It takes your sequencing data, such as short-read or long-read whole genome sequencing, and returns the annotated, classified and filtered variants, with an interactive report that ranks them by CAPICE score: a machine-learning prediction of how likely a variant causes disease. It works for single patients, families and cohorts.

It is for clinical geneticists, laboratory specialists and bioinformaticians in genome diagnostics, and for researchers who look for the cause of a rare disease.

## What is variant interpretation?

Every patient has millions of DNA variants, and almost all are harmless. Variant interpretation is the step in DNA variant analysis that finds the few that may cause the disease. VIP adds what is known about each variant, filters out those that are unlikely to matter, and ranks the rest, so that a specialist can judge a short list.

## Features

- Input as fastq, bam, cram, g.vcf or vcf.
- Short-read data (Illumina) and long-read data (Oxford Nanopore, PacBio HiFi).
- Detects short variants, structural variants and short tandem repeats, and copy number variants in long-read data.
- Variant prioritization with CAPICE pathogenicity prediction.
- Phenotype matching with HPO terms, and inheritance matching.
- Classification and filtering with decision trees that you can change.
- An interactive HTML report with a genome browser, from report templates that you can change.
- GRCh38, and GRCh37 and T2T through liftover.
- Built with Nextflow. It runs its tools in Apptainer containers on Linux, and uses Slurm when the system has it.

<figure><a href="/images/tools/vip-report.png"><img class="screenshot" src="/images/tools/vip-report.png" width="1600" height="547" alt="VIP report for sample HG002: the reported variants with their position, genotypes of the trio, effect, gene, inheritance pattern and HPO phenotype, sorted by CAPICE score, with filters for variant type, locus, gene and phenotype."></a><figcaption>A VIP report for sample HG002, with the variants ranked by CAPICE score.</figcaption></figure>

## How it compares to other solutions

- **Variant prioritisation tools**, such as Exomiser, start from a VCF file and the patient's phenotypes in HPO terms, and rank the variants.
- **Variant calling pipelines**, such as nf-core/raredisease, start from sequencing data, call the variants, annotate them and rank them.
- **MOLGENIS VIP** starts from sequencing data or from a VCF file, with short-read or long-read data. It classifies each variant with a decision tree that you can change, and gives you an interactive report with a genome browser that shows how each variant got its class.

## How to get it

- [Try VIP online](https://vip.molgeniscloud.org/) with your own variants.
- [Our team runs VIP for you](/services/#hpc) on our HPC and AI clusters.
- Run it yourself: check the [requirements](https://molgenis.github.io/vip/get_started/requirements/), [install](https://molgenis.github.io/vip/get_started/installation/) VIP, create a [sample sheet](https://molgenis.github.io/vip/usage/input/) that describes your data, and start [running](https://molgenis.github.io/vip/get_started/start_running/).

## Examples

- [Example report](https://molgenis.github.io/vip/vip_giab_hg002.html) for the Genome in a Bottle sample HG002.
- [The VIP article](https://doi.org/10.1093/nargab/lqaf087) in NAR Genomics and Bioinformatics.

## Docs

- [VIP manual](https://molgenis.github.io/vip/)
- Source code: [{{ page.repository | remove: 'https://' }}]({{ page.repository }}), free and open source under the LGPLv3 licence.

{% include tool-news.html tool=page.name %}
