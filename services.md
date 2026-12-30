---
title: "Services: data partner, hosting and compute for your research projects"
intro: "The MOLGENIS team at UMCG helps you write the data part of research grant proposals, and builds and runs the data and compute infrastructure of your projects."
layout: blue
permalink: /services/
excerpt: "The MOLGENIS team at UMCG helps you write the data part of research grant proposals, and builds and runs the data and compute infrastructure of your projects."
offers:
  - id: data-work-package
    name: The data work package for your project
    description: Our team leads or contributes to the data work package of a research project, as a funded project partner. We help write the proposal, and design, build and run the data infrastructure.
  - id: hosting
    name: Hosting by our team
    description: The MOLGENIS team at UMCG operates a private MOLGENIS or Armadillo server for you, for a price per year.
  - id: storage
    name: Large data storage
    description: The MOLGENIS team at UMCG stores large data files, such as omics and imaging data, next to its high performance compute clusters. Priced per terabyte per year.
  - id: hpc
    name: High performance compute and AI
    description: High performance compute (HPC) clusters with GPUs for large-scale genomic analysis and AI, in a secure research environment. Priced per terabyte per year, or included in a project.
  - id: sustainability
    name: Sustainability after your project
    description: When your project ends, the MOLGENIS team at UMCG keeps its catalogue or database running for at least 5 years. Included when we are a project partner; otherwise fee for service.
  - id: training
    name: FAIR data management and training
    description: We model, load and harmonise your data so that it is FAIR, and give training sessions. Priced per hour, or paid by a project.
  - id: own-infrastructure
    name: Technical management and help for your IT
    description: On your own servers or on SURF Research Cloud, our team does the technical management of MOLGENIS for a fixed amount per year, or helps your IT do it, priced per hour.
  - id: surf
    name: Start it yourself on SURF Research Cloud
    description: Start your own virtual machine from our MOLGENIS template on SURF Research Cloud. You pay SURF, or a SURF grant can cover it.
---

<a id="top"></a>

- Are you writing a research grant proposal? We write the [data work package](#data-work-package) with you, and join your project as its data partner.
- Do you need a server, storage or compute? We run [hosting](#hosting), [large data storage](#storage) and [high performance compute](#hpc) for you, and [keep your catalogue or database running](#sustainability) after your project.
- Do you want help with your data or with your own server? We do [FAIR data management and training](#training), and [technical management](#own-infrastructure). You can also run MOLGENIS yourself: for free on [your own servers](#run-it-yourself), or on [SURF Research Cloud](#surf). And you can [build your own application](#build-your-own) on it.

Manuals and issue trackers are in [Docs](/docs.html).

<h2 id="data-work-package">{{ page.offers[0].name }}</h2>

The data work package is the part of a research grant proposal about data. The MOLGENIS team at UMCG leads it or contributes to it, as a funded partner in your project.

In the proposal, the partner is University Medical Center Groningen (UMCG), the Netherlands. Our group there is the Genomics Coordination Center (GCC).

What we do:

- **Proposal.** We help write the data management plan and the text of the work package.
- **Design.** We design the data architecture and a FAIR data model.
- **Build.** We build the [registry or research database](/registry/) or the [catalogue](/catalogue/), set up servers at each centre, and load and harmonise the data.
- **Run.** We run the [hosting](#hosting), [large data storage](#storage), [high performance compute](#hpc), the [catalogue](/catalogue/) that takes data access requests, and [federated analysis](/armadillo/).
- **After.** We give [training](#training), and [keep the catalogue or database running](#sustainability) for at least 5 years after the project.

The centres enter and pseudonymise their own data. We help with the legal and ethics documents and with the data analysis.

We lead or led the data work package in research projects, for example in [ERDERA](/communities.html#erdera), [INTERCEPT](/communities.html#intercept-ihi), [ATHLETE](/communities.html#athlete) and [LongITools](/communities.html#longitools).

Price: part of the project budget. We estimate it with you, from the data you collect and the number of centres that take part.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a> as soon as you know the call. Tell us the call and its deadline, what data you collect, how much, and how many centres take part. If you know one of our project managers or principal investigators (PIs), please include them.

<p style="text-align: right;"><a href="#top">Back to top ↑</a></p>

<h2 id="we-run-it-for-you">We run it for you</h2>

MOLGENIS is free and open source, so you can always host it yourself, [on your own servers](#run-it-yourself) or, for Dutch research institutions, on [SURF Research Cloud](#surf). There you manage it yourself, or our team does the [technical management](#own-infrastructure) for you.

If you prefer that we host it, or if you need storage or compute, our team runs these services for you.

<h3 id="hosting">{{ page.offers[1].name }}</h3>

You do not need your own bioinformaticians to run MOLGENIS. The MOLGENIS team at UMCG runs a private server for you as managed hosting. It includes daily backups and support during office hours, with a first response within half a working day.

Our team operates your MOLGENIS or Armadillo server in UMCG's Microsoft Azure environment, under UMCG's information security policies, which include ISO 27001 certification.

We also host [patient registries](/registry/) for European consortia, such as European Reference Networks. The hospitals enter their data in one registry, and you can give each hospital access to only its own patients. After your project, we can [keep the registry running](#sustainability) for at least 5 years.
{: #consortium-registry}

Only need a catalogue for your consortium? Any consortium can join the [shared European catalogue](/catalogue/#join-the-shared-european-catalogue).

Price: a MOLGENIS or Armadillo server costs from €5,000 per year. Extra work, such as configuration, data management and support, is per hour.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a> for a quote.

Conditions: [Acceptable Use Conditions (AUP)](/attachments/MOLGENIS_AUP.pdf). You get the service agreement with your quote.

<h3 id="storage">{{ page.offers[2].name }}</h3>

The MOLGENIS team at UMCG stores large data files for your project, such as omics and imaging data. The storage is part of the same platform as our [high performance compute](#hpc), so you can analyse the data where it is stored.

The hardware is in the data centre of the University of Groningen (CIT). Our team runs it under the supervision of UMCG. The CIT is not ISO 27001 certified yet.

Price: per terabyte per year. See the [UMCG page on high performance computing](https://umcgresearch.org/w/high-performance-computing). For projects outside UMCG, ask us for a quote.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h3 id="hpc">{{ page.offers[3].name }}</h3>

The MOLGENIS team at UMCG runs high performance compute (HPC) clusters for large-scale genomic analysis, data processing and AI. The clusters have GPUs for AI work. You can run Nextflow pipelines, Jupyter notebooks, RStudio and containers, and schedule large jobs with Slurm. Our team also runs [VIP](/vip/), our pipeline for genome diagnostics, on these clusters for you.

Do you have sensitive data? There are two ways to analyse it:

- **Choose the HPC** when pseudonymised data may come together in one place. Together with our [large data storage](#storage), it is a secure research environment: you analyse the data where it is stored.
- **Choose [Armadillo](/armadillo/)** when the data must stay at each centre. Researchers then analyse it with federated analysis.

The hardware is in the data centre of the University of Groningen (CIT). Our team runs it under the supervision of UMCG. The CIT is not ISO 27001 certified yet.

The [manual](https://docs.gcc.rug.nl/) explains how to use the HPC. The [Ansible playbooks](https://github.com/rug-cit-hpc/league-of-robots) that deploy and run it are open source, and so are our [EasyBuild recipes](https://github.com/molgenis/take-it-easyconfigs) for the bioinformatics tools.

Price: per terabyte of storage per year, with the compute included. See the [UMCG page on high performance computing](https://umcgresearch.org/w/high-performance-computing).

First step: researchers of UMCG and the University of Groningen [request access](https://umcgresearch.org/w/high-performance-computing) with the UMCG form. Others use the HPC with us as a project partner, or after a quote: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h3 id="sustainability">{{ page.offers[4].name }}</h3>

When your project ends, its catalogue or database keeps running for at least 5 years. Our team runs it, so its data stays findable and available. You can still change the data, under the normal [hosting conditions](#hosting).

After that period, we archive the data. If the data is large, or if you prefer it, we transfer the data to its original owner, who is then responsible for it.

Price: included when we are a partner in your project. Otherwise it is fee for service.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<p style="text-align: right;"><a href="#top">Back to top ↑</a></p>

<h2 id="we-help-you">We help you</h2>

You have your own data or your own server, and our team does the part that you need help with. We help you load and maintain your data, and we train your data managers. We can also do the technical management of your server. Small questions are free, and we offer a first call to scope the work: see [Support](/docs.html#support).

<h3 id="training">{{ page.offers[5].name }}</h3>

We help you make your data FAIR: findable, accessible, interoperable and reusable. We model your data, load it, maintain it, and harmonise it with the data of other centres. We also give training sessions.

Price: per hour, or paid by a project.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a>.

<h3 id="own-infrastructure">{{ page.offers[6].name }}</h3>

MOLGENIS can run on your own Linux servers or Kubernetes, or on SURF Research Cloud. There you have two options:

- **Technical management.** Our team does it for you. We install MOLGENIS, keep it up to date, and solve technical problems. We regularly install it at other hospitals.
- **Help for your IT.** Your IT runs MOLGENIS, in one of the [ways below](#run-it-yourself), and we help them.

The access that we need depends on the level of support: SSH access to the server, or only an admin account in the application.

Price: technical management is a fixed amount per year. Help for your IT and extra work, such as configuration, are per hour, or paid by a project.

First step: email <a href="mailto:support@molgenis.org">support@molgenis.org</a> for a quote.

<p style="text-align: right;"><a href="#top">Back to top ↑</a></p>

<h2 id="you-run-it-yourself">You run it yourself</h2>

All our tools are free and open source. You install and manage them yourself, and you do not need a contract with us. If you want help later, our team can still do the [technical management](#own-infrastructure).

<h3 id="run-it-yourself">Run it yourself on your own servers</h3>

MOLGENIS is free and open source (LGPLv3), so you can self-host it. Try it on your own computer with Docker Compose: download, run and log in, in about 3 minutes.

We ship MOLGENIS in four ways:
- a Linux package for Ubuntu (apt) and Red Hat (yum) that runs as a system service
- Docker Compose
- a [Helm chart](https://github.com/molgenis/molgenis-emx2/tree/master/helm-chart) for Kubernetes
- for developers, a single Java jar: `java -jar molgenis-emx2-<version>-all.jar`

Price: free.

First step: read the [Run section of the platform manual](https://molgenis.github.io/molgenis-emx2/#/molgenis/run).

<h3 id="surf">{{ page.offers[7].name }}</h3>

For Dutch research institutions. Start your own virtual machine (VM) from our MOLGENIS template on SURF Research Cloud. Manage it yourself, or let our team do the [technical management](#own-infrastructure).

Price: you pay SURF, or a SURF grant can cover it.

First step: log in to [SURF Research Cloud](https://www.surf.nl/en/services/compute/surf-research-cloud) and, in its catalog, search for MOLGENIS.

<h3 id="build-your-own">Build your own application on MOLGENIS</h3>

Use MOLGENIS as the database behind your own user interface. You describe your data model, and MOLGENIS gives you the database, the access rights and the APIs. You build the screens that your users need, such as a landing page, a dashboard or a complete application:

- **Inside MOLGENIS.** Build a [frontend app](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_apps) and deploy it on your own MOLGENIS server.
- **Outside MOLGENIS.** Let your own software read and write the data through the [GraphQL API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_graphql), the [REST API](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_batchapi) or the [Python client](https://molgenis.github.io/molgenis-emx2/#/molgenis/use_usingpyclient).

Price: free.

First step: read [Building frontend apps](https://molgenis.github.io/molgenis-emx2/#/molgenis/dev_apps) in the platform manual.

<p style="text-align: right;"><a href="#top">Back to top ↑</a></p>
