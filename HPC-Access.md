Fermilab's HEPCloud facility expands the laboratory's computing capacity by provisioning resources beyond the local clusters, using [GlideinWMS](https://glideinwms.fnal.gov/) to deliver pilots (Glideins) to test and prime nodes where experiments such as CMS and DUNE run. The High-Performance Computing (HPC) facilities of the DOE Office of Advanced Scientific Computing Research (ASCR) are a growing part of that pool. HEPCloud currently provisions NERSC's Perlmutter over SSH, but NERSC is moving away from that path as it adopts multi-factor authentication and directs automated access to its Superfacility API and the DOE Integrated Research Infrastructure (IRI) APIs. Maintaining and extending access across the ASCR ecosystem now requires provisioning through these interfaces. 

This page describes GlideinWMS development efforts to provide new pilot submission paths to GlideinWMS.
Specifically for the NERSC Superfacility API, IRI API, and Globus Compute. Each uses the provisioning model GlideinWMS already applies to batch resources, so experiments can run on ASCR computing resources without changes to their existing workflows. 

This page will present a comparison of the paths to guide which interfaces are best suited for different workflows.

### Condor Remote Cluster (aka BOSCO)

Currently supported by GlideinWMS and HTCondor. Uses ssh to connect to a submit node and runs there HTCondor commands that via BLAHP are converted to the locally available batch system. A special exemption is required to run on NERSC Perlmutter.

Documents:
- https://github.com/glideinWMS/containers/blob/a98915e6222559975fea9cc0f13a6ab517de1177/workspaces/factory-workspace/config/glideinWMS.xml#L109
- https://glideinwms.fnal.gov/doc.prd/recipes/batch.html
- https://htcondor.readthedocs.io/en/lts/man-pages/condor_remote_cluster.html

### NERSC Superfacility API

Preferred API to run on NERSC Perlmutter. It is a REST API for SLURM job submission and management using NERSC issued tokens for authentication.
Tested on Perlmutter.

https://github.com/glideinWMS/glideinwms/pull/674 by [Meghanto Majumder](https://github.com/meghanto)

Documents:
- [Superfacility API Documentation](https://docs.nersc.gov/services/sfapi/)
- [NERSC tutorial](https://www.nersc.gov/news-and-events/calendar-of-events/sfapi-may2025)
- [Pegasus implementation](https://pegasus.isi.edu/docs/5.1.3-dev.0/user-guide/deployment-scenarios.html#nersc-perlmutter-via-sfapi)
- [Pegasus reference for SFAPI](https://pegasus.isi.edu/docs/5.1.3-dev.0/reference-guide/nersc-sfapi-submission.html)
- [Token request and refresh used in HEPCloud Decision Engine](https://github.com/HEPCloud/decisionengine_modules/tree/master/src/decisionengine_modules/NERSC)

### Globus Compute

Personal or shared Globus Compute. Tested on a local setup.

https://github.com/glideinWMS/glideinwms/pull/682 by [Meghanto Majumder](https://github.com/meghanto)

Documents:
- https://www.globus.org/compute
- https://docs.globus.org/compute/

### IRI API

DOE Integrated Research Infrastructure (IRI) API to access ASCR facilities. REST interface, more batch system agnostic than SFAPI, initially using Globus Compute tokens, will then use AmSC tokens.
At least for NERSC it was recommended to use directly the REST interface and not the existing SDK/Python client. Use the API v2 if possible.
Will be tested initially on NERSC Perlmutter and then ALCF Aurora and/or Polaris.

Coming soon

Documents:
- [DOE Integrated Research Infrastructure (IRI)](https://iri.science/)
- [DOE IRI Facility API reference implementation](https://github.com/doe-iri/iri-facility-api-python)
- NERSC instance:
    - API docs: https://api.iri.nersc.gov/
    - API requests: https://api.iri.nersc.gov/api/v2/
- ALCF instance:
    - API docs: https://api.alcf.anl.gov/
    - API requests: https://api.alcf.anl.gov/api/v1/
    - Reference implementation: https://github.com/argonne-lcf/alcf-facility-api


<details>
  <summary>Click here to expand the Summer project specification</summary>

## Accessing more HPC resources using IRI and similar APIs

GlideinWMS (http://glideinwms.fnal.gov/) is a workload management system allowing experiments like CMS, DUNE, and others to access and efficiently use vast computing resources. HEPCloud (https://computing.fnal.gov/hep-cloud/) is a single managed portal that provides cost-effective access to several types of computing resources and will elastically expand the resource pool on short notice. Both can access HPC resources including Perlmutter at NERC and Frontera and Stampede at TACC, and would benefit from accessing more by using APIs like IRI (https://github.com/doe-iri/iri-facility-api-python/blob/main/README.md) or SfAPI (https://docs.nersc.gov/services/sfapi/), or Globus Compute (https://compute.api.globus.org/redoc).  

This project will demonstrate the integration of these APIs to expand HEPCloud resources  and evaluate and compare the different APIs presenting the results to the High Energy Physics - Center for Computational Excellence (HEP-CCE).

Beyond technical development, the internship emphasizes skill-building in modern DevOps practices and collaboration. The successful applicant will gain hands-on experience with container orchestration tools like Docker and Podman, while sharpening your use of Git, ticketing systems, and team communication platforms. Working alongside expert engineers and fellow interns, she/he will contribute to open-source development and make a real impact on scientific research, all within a dynamic and supportive environment at the intersection of computing and physics.
</details>