# Cloud-Mediated File Transfer and Windows Search: An Experimental Study of Provenance Visibility and Security Cues

**Author:** Niloy Suter  
**Affiliation:** Department of Computer Science and Engineering, University of Barishal, Bangladesh  
**Publication:** December 23, 2026  
**Version:** 1.1

[**Read the research paper — Zenodo**](https://doi.org/10.5281/zenodo.25575297) · [GitHub Repository](https://github.com/niloy-cse8-uni-of-barishal/cloud-mediated-file-transfer-windows-search)

---

## Overview

This research experimentally examines the interaction between cloud-mediated file transfer, Microsoft's Mark of the Web (MOTW), and browser-initiated Windows Search presentation.

It investigates how files transferred through cloud-storage services can become locally available on another Windows computer, how their observable provenance information changes during the tested transfer workflows, and how browser-initiated `search-ms:` requests can present those files through Windows File Explorer.

The study focuses on the security implications of the relationship between **file provenance visibility and file presentation**. In particular, it considers whether a file that has become locally available through cloud synchronization can be presented through Windows Search without the user having manually downloaded it to the receiving computer.

## Research question

How do cloud-mediated file transfer workflows affect the observable Mark of the Web state of locally available files, and how does browser-initiated Windows Search interact with those files and the security cues presented by Windows?

The study examines the interaction of three areas:

- **Cloud-mediated file transfer:** Local file availability through Microsoft OneDrive and Google Drive for desktop.
- **File provenance:** The presence or absence of the `Zone.Identifier` alternate data stream associated with Mark of the Web.
- **Windows Search presentation:** Browser-initiated `search-ms:` requests that present matching files through Windows File Explorer.

## Experimental scope and methodology

The experiments used two Windows computers and examined workflows involving:

- Microsoft OneDrive synchronization.
- Google Drive for desktop and its mounted storage location.
- Google Chrome as the browser initiating Windows Search requests.
- Windows `Zone.Identifier` alternate data stream inspection.
- Selected Windows security indicators under tested MOTW-present and MOTW-absent conditions.

The investigation considered both the state of files after cloud-mediated transfer and their subsequent presentation through Windows Search.

The objective was to observe the behaviour of the tested systems, rather than to infer undocumented internal mechanisms of the cloud services.

## Key findings

The experiments produced the following observations:

1. **OneDrive and observable MOTW state:** Receiving copies in the tested OneDrive workflows did not retain the observable `Zone.Identifier` stream found on their corresponding source copies.

2. **Google Drive and ADS inspection:** Direct inspection of the Google Drive mounted location was inconclusive. However, copies transferred from that location to conventional local filesystem paths did not expose the stream in the tested cases.

3. **Local file availability:** Files transferred through the tested cloud-storage workflows could become available in the receiving computer's cloud-associated storage location without requiring a separate conventional browser download by the receiver.

4. **Windows Search presentation:** Browser-initiated `search-ms:` requests presented matching files from local OneDrive synchronization and Google Drive-associated storage locations through Windows File Explorer, following the browser permission prompt.

5. **Security indicators:** Selected downloaded-file warnings and SmartScreen indicators differed between the tested MOTW-present and MOTW-absent conditions.

These observations are specific to the experimental configurations and workflows described in the paper. They should not be interpreted as proof that every cloud transfer removes MOTW or that all Windows security protections are bypassed.

## Research contribution and distinction from previous work

Previous security research has examined Windows Search URI abuse, remote file presentation, WebDAV-based delivery, and weaknesses in the preservation of Mark of the Web information during cloud-mediated file transfers.

This study investigates a related but distinct combination: **cloud-mediated local file materialization, observable MOTW state, and browser-initiated Windows Search presentation of files already associated with storage locations on the receiving computer.**

The distinction is important. The investigation is not limited to presenting a remote resource through a network location. It examines the interaction between a file's prior availability through cloud storage, its observable provenance state on the receiving system, and its subsequent presentation through Windows Search.

The paper discusses the potential security implications of this interaction, including the possibility of misleading file-trust cues.

## Terminology

| Term | Meaning in this study |
|---|---|
| MOTW | Mark of the Web, a Windows security marking associated with files originating from certain external sources. |
| `Zone.Identifier` | An NTFS alternate data stream used to store zone-related information associated with MOTW. |
| `search-ms:` | A Windows Search URI scheme capable of initiating searches and presenting results through File Explorer. |
| Cloud-mediated file transfer | File transfer or availability through cloud-storage synchronization or mounted storage services. |
| Provenance visibility | The observable information that indicates or helps establish a file's origin. |

## Limitations

The findings should be interpreted within the boundaries of the experiment:

- The study involved two Windows computers and a limited set of tested configurations.
- The cloud-storage services examined were Microsoft OneDrive and Google Drive for desktop.
- Exact application versions were not consistently recorded.
- Direct ADS inspection of the Google Drive mounted location was inconclusive.
- The experiments did not isolate every factor affecting SmartScreen or other Windows security mechanisms.
- Windows Search presentation was examined for the tested local OneDrive synchronization and Google Drive-associated storage locations.
- The research did not conduct a user study or examine the internal implementation of cloud-service synchronization mechanisms.

The results therefore describe observed behaviour in the tested environment, not a universal guarantee of behaviour across all Windows versions, cloud services, or configurations.

## What this research does not claim

To avoid overstating the findings:

- It does not claim that OneDrive or Google Drive universally remove MOTW.
- It does not claim that `search-ms:` independently executes a file merely by presenting it.
- It does not establish that the absence of MOTW guarantees the absence of all Windows security warnings.
- It does not claim that every file presented through Windows Search is automatically executed or that every receiving computer is vulnerable.

The paper distinguishes file presentation, file provenance, and subsequent user-initiated file opening.

## Citation

If you use or refer to this research, please cite the version-specific record:

**Suter, N. (2026).** *Cloud-Mediated File Transfer and Windows Search: An Experimental Study of Provenance Visibility and Security Cues* (Version 1.1). Zenodo. https://doi.org/10.5281/zenodo.25575297

**DOI:** [10.5281/zenodo.25575297](https://doi.org/10.5281/zenodo.25575297)

For the latest version, use the all-versions DOI:

https://doi.org/10.5281/zenodo.25564572

## Full paper

The complete research paper is available through the Zenodo record:

[**Access the full paper and archived release**](https://zenodo.org/records/25575297)

## Copyright and permissions

Copyright © 2026 Niloy Suter. All Rights Reserved.

This work is publicly available for reading and academic citation. No general permission is granted to reproduce, redistribute, modify, adapt, or otherwise reuse the work. Uses permitted by applicable copyright law remain unaffected.

See [LICENSE](LICENSE) for the rights statement.

---

**Repository:** https://github.com/niloy-cse8-uni-of-barishal/cloud-mediated-file-transfer-windows-search  
**Permanent research record:** https://doi.org/10.5281/zenodo.25575297
