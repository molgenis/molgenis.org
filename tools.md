---
title: Tools
intro: "MOLGENIS promotes best practice tools and services to implement Open Science and FAIR principles:"
layout: blue
permalink: /tools/
excerpt: "MOLGENIS tools: data catalogue, patient registry, federated analysis, variant interpretation pipeline, and HPC."
---

<a id="top"/>
<p>
{% for item in site.tools  %}
  <a href="#{{ item.name | strip | slugify }}">
    {{ item.name }}</a> -
{% endfor %}
  <a href="#hpc">hpc</a>
</p>

{% for item in site.tools %}
  <h2 id="{{ item.name | strip | slugify }}"><a href="{{ item.url }}">{{ item.title }}</a></h2>
  <p>{{ item.excerpt }} <a href="{{ item.url }}">Read more about {{ item.title | split: ":" | first }}</a></p>
{% include tool-news.html tool=item.name %}
{% endfor %}

<h2 id="hpc">HPC</h2>

MOLGENIS provides high performance computing (HPC) clusters for large-scale genomic analysis and data processing. The clusters run on OpenStack with Rocky Linux and use Slurm for workload management. Multiple clusters are available for different research groups, including Hyperchicken and Nibbler (UMCG Research IT).

The HPC environment supports a wide range of bioinformatics tools via EasyBuild modules, Conda/Bioconda, containers (Apptainer/Singularity), Nextflow pipelines, Jupyter notebooks, and RStudio.

Source code: [github.com/rug-cit-hpc/league-of-robots](https://github.com/rug-cit-hpc/league-of-robots)

Getting started:
1. [Request access](https://umcgresearch.org/w/high-performance-computing)
2. [Learn how to use the HPC](https://docs.gcc.rug.nl/)
3. Generate an SSH key pair and connect via jumphost

{% include tool-news.html tool="hpc" %}
