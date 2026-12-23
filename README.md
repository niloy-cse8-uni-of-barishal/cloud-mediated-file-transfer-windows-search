# Cloud-Mediated File Transfer and Windows Search

**Author:** Niloy Suter  
**Affiliation:** Department of Computer Science and Engineering, University of Barishal, Bangladesh

## Paper

**Cloud-Mediated File Transfer and Windows Search: An Experimental Study of Provenance Visibility and Security Cues**

The full paper is available in this repository:

`Cloud-Mediated_File_Transfer_and_Windows_Search_revised(1).pdf`

## Abstract

This study experimentally examines the interaction between Mark of the Web (MOTW), cloud-mediated file transfer, and browser-initiated Windows Search presentation. Using two Windows systems and tested OneDrive and Google Drive workflows, it investigates observable `Zone.Identifier` state on transferred files, receiver-side access after the sender disconnects, and the presentation of matching files through browser-initiated `search-ms` requests. The results indicate differences in observable provenance and selected Windows security cues across the tested workflows. The findings are limited to the configurations and conditions documented in the paper and should not be interpreted as evidence of a universal security bypass or universal MOTW removal.

## Research focus

- Mark of the Web (MOTW) and the `Zone.Identifier` alternate data stream
- Cloud-mediated file transfer and local materialization
- Browser-initiated `search-ms` requests and Windows File Explorer presentation
- Visibility of file provenance and selected Windows security cues

## Citation

Niloy Suter, “Cloud-Mediated File Transfer and Windows Search: An Experimental Study of Provenance Visibility and Security Cues,” 2026.

A machine-readable citation record is provided in [`CITATION.cff`](CITATION.cff).

## Copyright and reuse

Copyright © 2026 Niloy Suter. All Rights Reserved.

This repository is publicly accessible for reading and citation. No general licence is granted to reproduce, redistribute, modify, adapt, or otherwise reuse the paper or its contents. Permission is required for uses beyond those permitted by applicable law. This notice does not restrict ordinary citation, linking, or legally permitted quotation and other exceptions.

## Scope note

The paper reports experimental observations under the specific systems, services, and conditions described in the paper. It does not claim that the observed behaviour applies universally to all Windows versions, cloud-storage providers, or configurations.
