---
title: "Services: hosting, HPC and AI, training and help for MOLGENIS"
intro: "You do not need your own bioinformaticians to run MOLGENIS."
layout: blue
permalink: /services/
excerpt: "You do not need your own bioinformaticians to run MOLGENIS. Our team hosts it, you run it yourself, you start it on SURF, or we help your IT run it."
offers:
  - id: hosting
    name: Hosting by our team
    description: The Genomics Coordination Center, UMCG, runs a private MOLGENIS server for you, fee for service.
  - id: surf
    name: Start it yourself on SURF Research Cloud
    description: Start your own virtual machine from our MOLGENIS template on SURF Research Cloud. You pay SURF, or a SURF grant can cover it.
  - id: own-infrastructure
    name: Help for your IT
    description: We help your IT run MOLGENIS on your own Linux servers or Kubernetes, paid by a project.
  - id: training
    name: Training and data-management help
    description: Training and data-management help on request, paid by a project.
  - id: hpc
    name: HPC and AI clusters
    description: High performance computing clusters with GPUs for large-scale genomic analysis and AI. UMCG users get a free base tier; larger use and use by others is fee for service or included in a project.
  - id: storage
    name: Large data storage
    description: The Genomics Coordination Center, UMCG, stores large data files, such as omics and imaging data, on the platform of its HPC and AI clusters. UMCG users get a free base tier; otherwise it is fee for service.
  - id: sustainability
    name: Sustainability after your project
    description: When your project ends, the Genomics Coordination Center, UMCG, keeps its catalogue or database running for at least 5 years. Included when we are a project partner; otherwise fee for service.
---

Our team [hosts it](#hosting), you [run it yourself](#run-it-yourself), you [start it on SURF](#surf), or we [help your IT run it](#own-infrastructure). We also offer [HPC and AI clusters with GPUs](#hpc), [large data storage](#storage) and [sustainability after your project](#sustainability), and give [training and data-management help](#training).

Manuals and issue trackers are in [Docs](/docs.html).

<h2 id="hosting">{{ page.offers[0].name }}</h2>

The **Genomics Coordination Center (GCC)**, University Medical Center Groningen (UMCG), runs a private MOLGENIS server for you as managed hosting, starting from €5,000 per year. It includes daily backups and support during office hours, with a first response within half a working day. Contact us for a quote: <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

It runs at UMCG, under UMCG's information security policies, which include ISO 27001 certification.

Only need a catalogue for your consortium? Any consortium can join the [shared MOLGENIS data catalogue](/communities.html#multi-center-cohort-studies).

Conditions: [Acceptable Use Conditions (AUP)](/attachments/MOLGENIS_AUP.pdf), [Example service agreement](/attachments/MOLGENIS_DVO_annex4_20201120.pdf)

<h2 id="consortium-registry">Host a patient registry for a European consortium</h2>

Our team hosts [patient registries](/registry/) for European consortia, such as European Reference Networks. The hospitals enter their data in one registry, and you can give each hospital access to only its own patients. The [hosting terms](#hosting) are the same as above. After your project, we can [keep the registry running](#sustainability) for at least 5 years.

<h2 id="run-it-yourself">Run it yourself</h2>

MOLGENIS is free and open source (LGPLv3), so you can self-host it. Try it on your own computer with Docker Compose: download, run and log in, in about 3 minutes.

We ship MOLGENIS in four ways:
- a Linux package for Ubuntu (apt) and Red Hat (yum) that runs as a system service
- Docker Compose
- a Helm chart for Kubernetes
- for developers, a single Java jar: `java -jar molgenis-emx2-<version>-all.jar`

Read the [Run section of the platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/run) or take the [Helm chart](https://github.com/molgenis/molgenis-emx2/tree/master/helm-chart).

<h2 id="surf">{{ page.offers[1].name }}</h2>

For Dutch research institutions. Start your own virtual machine (VM) from our MOLGENIS template on SURF Research Cloud. You pay SURF, or a SURF grant can cover it.

First step: log in to [SURF Research Cloud](https://www.surf.nl/en/services/compute/surf-research-cloud) and, in its catalog, search for MOLGENIS.

<h2 id="own-infrastructure">{{ page.offers[2].name }}</h2>

We regularly install MOLGENIS at other hospitals. We help your IT run MOLGENIS on your own Linux servers or Kubernetes, in the [ways above](#run-it-yourself). The help is paid by a project. For free help on fair use, see [Support](/docs.html#support).

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h2 id="training">{{ page.offers[3].name }}</h2>

We give training and data-management help on request. Work planned as a project (modelling, loading data, training sessions) is paid by a project. For free help on fair use, see [Support](/docs.html#support).

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h2 id="hpc">{{ page.offers[4].name }}</h2>

Our team, the Genomics Coordination Center (GCC) at UMCG, runs high performance computing (HPC) clusters for large-scale genomic analysis, data processing and AI. The clusters have GPUs for AI work. The clusters run on OpenStack with Rocky Linux and use Slurm for workload management. Multiple clusters are available for different research groups, including Hyperchicken and Nibbler. The Center for Information Technology (CIT) of the University of Groningen supports us. Together with our large data storage, the clusters form a secure research environment: you analyse sensitive data where it is stored.

The HPC environment supports a wide range of bioinformatics tools via EasyBuild modules, Conda/Bioconda, containers (Apptainer/Singularity), Nextflow pipelines, Jupyter notebooks, and RStudio.

UMCG and project funding pay for the HPC. UMCG users get a free base tier. Larger use, and use by others, is fee for service or included in a project.

The Ansible playbooks that deploy and run these clusters are open source: [league-of-robots](https://github.com/rug-cit-hpc/league-of-robots). Our EasyBuild recipes for the bioinformatics tools: [github.com/molgenis/take-it-easyconfigs](https://github.com/molgenis/take-it-easyconfigs).

Getting started:
1. [Request access](https://umcgresearch.org/w/high-performance-computing) with the UMCG request form
2. [Learn how to use the HPC](https://docs.gcc.rug.nl/)
3. Generate an SSH key pair and connect via jumphost

<h2 id="storage">{{ page.offers[5].name }}</h2>

Our team, the Genomics Coordination Center (GCC) at UMCG, stores large data files for your project, such as omics and imaging data. The storage is part of the same platform as our [HPC and AI clusters](#hpc), so you can analyse the data where it is stored. The storage runs at UMCG, under UMCG's information security policies.

UMCG users get a free base tier. Otherwise large data storage is fee for service. Contact us for a quote.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h2 id="sustainability">{{ page.offers[6].name }}</h2>

When your project ends, its catalogue or database keeps running for at least 5 years. Our team, the Genomics Coordination Center (GCC) at UMCG, runs it, so its data stays findable and available.

Sustainability is included when we are a partner in your project. Otherwise it is fee for service.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.
