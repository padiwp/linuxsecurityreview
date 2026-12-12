# Vulnerability Scan Evidence and User Comfort Preferences Across Five Linux Distributions: An Exploratory Study

## Overview

This repository accompanies the research paper entitled *Vulnerability Scan Evidence and User Comfort Preferences Across Five Linux Distributions: An Exploratory Study*.

The repository is intended to support research transparency, analytical reproducibility, and subsequent studies on secure and usable Linux-based office workstations.

The study examines five Linux distributions:

- Alpine Linux
- Arch Linux
- Debian
- Fedora
- Ubuntu

## Research Objectives

This exploratory study investigates two independent evidence streams:

1. Historical vulnerability scan evidence, including vulnerability matches, affected software components, severity distributions, fix availability, and scanner coverage limitations.
2. User comfort preferences derived from 54 forced-ranking questionnaire responses.

The study also proposes a reproducible experimental protocol for future security and usability evaluations of functionally equivalent Linux office workstations.

## Research Data

### Vulnerability Scan Reports

The security analysis is based on five historical JSON vulnerability scan reports generated on 11–12 October 2026 using:

- Trivy version 0.75.0
- Grype version 0.120.1

The scanned artifacts comprise one Alpine filesystem and four minimal container images. Differences in artifact composition, scanner coverage, and vulnerability data sources limit direct cross-distribution comparisons.

The reported findings should therefore be interpreted descriptively rather than as a definitive security ranking of Linux distributions.

### User Comfort Questionnaire

The questionnaire was conducted between 12 and 16 October 2026 and comprised 54 complete responses.

Respondents ranked the five Linux distributions according to perceived ease of use or comfort. Prior hands-on experience with all five distributions was not required.

The statistical analysis employs:

- Friedman test
- Kendall's coefficient of concordance (W)
- Wilcoxon signed-rank tests
- Holm correction for multiple comparisons
- Matched-pairs rank-biserial correlation

The rankings represent stated user comfort preferences rather than experimentally measured operational usability.

## Reproducibility

The repository is designed to provide supporting research materials, including:

- Historical vulnerability scan reports, where redistribution is permitted.
- Questionnaire documentation and aggregate results.
- Vulnerability counting and statistical analysis scripts.
- Supplementary scan metadata.
- Statistical analysis outputs.
- A proposed workstation evaluation protocol.

These materials are intended to support the reproduction of the reported analytical results. However, exact reproduction of the original vulnerability scans is limited by the absence of fully documented historical scanner commands and vulnerability database snapshots.

The proposed experimental protocol describes future experiments and does not represent completed experimental work.

## Data Privacy and Availability

The questionnaire collected demographic information exclusively for research purposes.

Publicly released questionnaire materials are limited to aggregate results and other data approved for disclosure. Personally identifiable information is not included in the public repository.

Access to individual-level research data, where permissible, may be requested from the corresponding author and is subject to applicable ethical, institutional, and privacy requirements.

## Citation

If you use the research materials or analysis scripts provided in this repository, please cite the associated research paper.

Publication details and the DOI will be added following publication.

## License

Original source code is licensed under the MIT License.

Author-owned research documentation and approved public research datasets are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), unless otherwise specified.

Third-party materials remain subject to their respective licenses and terms of use. Restricted participant data are excluded from the open licenses.

## Acknowledgments

The authors would like to express their sincere gratitude to all faculty members and students of the Laboratory of Secure Software Engineering, Politeknik Siber dan Sandi Negara, for their valuable support and contributions throughout this research.
