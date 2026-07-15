Fermilab's HEPCloud facility expands the laboratory's computing capacity by provisioning resources beyond the local clusters, using [GlideinWMS](https://glideinwms.fnal.gov/) to deliver pilots (Glideins) to test and prime nodes where experiments such as CMS and DUNE run. The High-Performance Computing (HPC) facilities of the DOE Office of Advanced Scientific Computing Research (ASCR) are a growing part of that pool. HEPCloud currently provisions NERSC's Perlmutter over SSH, but NERSC is moving away from that path as it adopts multi-factor authentication and directs automated access to its Superfacility API and the DOE Integrated Research Infrastructure (IRI) APIs. Maintaining and extending access across the ASCR ecosystem now requires provisioning through these interfaces. 

This page describes GlideinWMS development efforts to provide new pilot submission paths to GlideinWMS.
Specifically for the NERSC Superfacility API, IRI API, and Globus Compute. Each uses the provisioning model GlideinWMS already applies to batch resources, so experiments can run on ASCR computing resources without changes to their existing workflows. 

This page will present a comparison of the paths to guide which interfaces are best suited for different workflows.

### NERSC Superfacility API

https://github.com/glideinWMS/glideinwms/pull/674 by [Meghanto Majumder](https://github.com/meghanto)

Documents:
- [NERSC tutorial](https://www.nersc.gov/news-and-events/calendar-of-events/sfapi-may2025)
- [Pegasus implementation](https://pegasus.isi.edu/docs/5.1.3-dev.0/user-guide/deployment-scenarios.html#nersc-perlmutter-via-sfapi)
- [Pegasus reference for SFAPI](https://pegasus.isi.edu/docs/5.1.3-dev.0/reference-guide/nersc-sfapi-submission.html)

### Globus Compute

https://github.com/glideinWMS/glideinwms/pull/682 by [Meghanto Majumder](https://github.com/meghanto)


### IRI API

Coming soon