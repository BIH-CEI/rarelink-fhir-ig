# RareLink-CDM FHIR Implementation Guide

The HL7 FHIR R4 Implementation Guide of the
[RareLink-CDM](https://rarelink.readthedocs.io/en/latest/2_rarelink_framework/2_2_rarelink_cdm.html).
It profiles the ontology-based rare disease common data model
([RD-CDM](https://rd-cdm.readthedocs.io)) on the International Patient Summary
2.0.0 and Genomics Reporting 3.0.0 guides.: 
- https://bih-cei.github.io/rarelink-fhir-ig/

This repository holds the guide's sources and the workflow that builds and
publishes it. It was split out of
[BIH-CEI/rarelink](https://github.com/BIH-CEI/rarelink) with its history. The
RareLink software framework (REDCap, LinkML, GA4GH Phenopackets) lives there.

| | |
|---|---|
| Canonical | `https://rarelink.bih-charite.de/fhir` |
| Package id | `rarelink-ig` |
| FHIR version | 4.0.1 |
| Status | draft |

## Layout

```
sushi-config.yaml     guide metadata and dependencies
ig.ini                IG Publisher configuration
input/fsh/            profiles, value sets and examples (FHIR Shorthand)
input/pagecontent/    narrative pages
input/images/         figures
```

## Build

You need Java 17, Node.js, Ruby with Jekyll, and
[SUSHI](https://fshschool.org/docs/sushi/installation/).

```bash
./_updatePublisher.sh
./_genonce.sh
```

The guide is written to `output/`; open `output/index.html`. `output/qa.html`
lists the publisher's findings.

Every pull request builds the guide and fails on publisher errors. A push to
`main` publishes it to GitHub Pages.

## Status

The guide is a draft and is not actively developed at the moment. It stays
available as a starting point for anyone who takes it on. Questions about
alignment with the HL7 Clinical Genomics work group are welcome as issues.

## Citation

Please cite the RD-CDM and RareLink publications listed in the
[rarelink README](https://github.com/BIH-CEI/rarelink#citing).

## License

See [LICENSE](LICENSE).
