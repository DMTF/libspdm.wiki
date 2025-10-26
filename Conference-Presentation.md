# Motivation

At the 2024 OCP Global Summit the DMTF hosted a well-attended [Manageability Workshop](https://www.youtube.com/playlist?list=PLAG-eekRQBSjm7dTq2M7S6ZTf185DQ5c_) that allowed for more thorough exploration of topics, such as Redfish and SPDM. libspdm and [SPDM-Responder-Validator](https://github.com/DMTF/SPDM-Responder-Validator) are good candidates for such a workshop. In addition during the Security track there were a few questions about libspdm and a higher level presentation and introduction would fit well there.

# Abstract

`libspdm: Past, Present, and Future`

libspdm is the DMTF's reference implementation of the Security Protocol and Data Model (SPDM) and its related specifications. While its development began in 2020 as a proof-of-concept of the SPDM specification, the repository has since grown in features, robustness, and adoption to become a substantial open source project that is utilized by many companies and other open source projects. This high-level talk presents the history of libspdm, its architecture and development processes, and its contributions back to SPDM specifications. It also covers security issues and vulnerabilities and the ways in which they were handled. Finally, it looks forward to new technologies such as the implementation of post-quantum cryptography in SPDM.

# Status

**[19-Aug-2025]** The presentation has been allocated ten minutes for the DMTF Manageability Workshop at OCP Summit 2025, so it needs to be high-level and sized appropriately.

**[26-Oct-2025]** The presentation was delivered on 13-Oct-2025 and is [now available to view on YouTube](https://youtu.be/Cs8krXCP_6c?list=PLAG-eekRQBSjiHyhrr3_y-BYbaf-ISBKU&t=318).

# Outline

* History
   * Initial development by [@jyao1](https://github.com/jyao1) on [openspdm](https://github.com/jyao1/openspdm) in 2020.
   * Donation to DMTF and formation of the SPDM Code Task Force.
   * Overview of releases.
* Projects that use libspdm
   * UEFI reference implementation - edk2
   * Arm Realm Management Monitor reference implementation.
   * QEMU
* Architecture and Dependencies
   * Core libraries like `spdm_responder_lib`.
   * Cryptography libraries.
* Development
   * Release process and schedule.
   * Contributors and their companies.
* Testing and Security
   * Unit and fuzz testing.
   * Static analysis.
   * Formal verification.
   * Offensive security activities.
   * CVEs.
* Relationship with SPDM Working Group
   * Development of libspdm highlighted many issues in specification.
   * All work is done in GitHub which makes it straightforward to cross-reference code issues and specification issues.
