<h1 align="center">Windows 10 Forensics</h1>
<p align="center"><strong>Digital Forensics &amp; Incident Response</strong><br>Memory acquisition, artifact correlation and advanced disk investigation</p>

<p align="center">
  <img alt="Windows 10" src="https://img.shields.io/badge/Environment-Windows%2010-0078D4?style=flat-square">
  <img alt="DFIR" src="https://img.shields.io/badge/Track-DFIR-0D9488?style=flat-square">
  <img alt="Academic lab" src="https://img.shields.io/badge/Scope-Academic%20Lab-475569?style=flat-square">
  <img alt="2026" src="https://img.shields.io/badge/Year-2026-64748B?style=flat-square">
</p>

<p align="center"><a href="labs/lab-01.md">Lab 01 — Memory &amp; artifacts</a> &nbsp; | &nbsp; <a href="labs/lab-02.md">Lab 02 — Advanced disk forensics</a></p>

---

## Investigation overview

A two-part forensic investigation of an authorized Windows 10 virtual machine, conducted in December 2026. The objective was to acquire evidence, reconstruct controlled activity and evaluate suspicious artifacts without modifying the acquired evidence.

| Evidence acquired | Timeline correlation | Signature recovery |
| :--- | :--- | :--- |
| **2 GiB RAM** and **60 GiB virtual disk** | **43** correlated milestones | **493** carved objects |
| One memory capture and six compressed disk image segments | **29,848** targeted artifact rows in the detailed timeline | Signature-based recovery results; not necessarily intact or unique files |

Numbers are taken from the completed lab reports, not estimated. The timeline contains artifact records rather than an equivalent number of distinct actions.

## Case studies

| Case study | Techniques | Deliverable |
| --- | --- | --- |
| **Lab 01** — Acquisition & forensic investigation | FTK Imager, Volatility 3, Windows logs and registry, NTFS metadata, artifact correlation | [Read the investigation](labs/lab-01.md) |
| **Lab 02** — Advanced disk analysis | Autopsy, Sleuth Kit, file recovery, file carving, NTFS SI/FN timestamps | [Read the investigation](labs/lab-02.md) |

## Portfolio report

[View the two-page PDF case study](publication/Windows-Forensics-Portfolio.pdf) - a concise, shareable summary of both investigations, with evidence-based findings and limitations.

## Detailed academic reports (French)

| Report | Public edition |
| --- | --- |
| Lab 01 - Evidence acquisition and forensic investigation | [Read the anonymized report (PDF)](publication/Lab-01-Report-Public.pdf) |
| Lab 02 - Advanced disk forensics | [Read the anonymized report (PDF)](publication/Lab-02-Report-Public.pdf) |

These editions are adapted from the original academic reports. Text, tables and figure captions are retained; identifying details and original screenshots have been removed. Original pagination was recalculated. Raw evidence and private annexes remain excluded.

## Investigation workflow

```mermaid
flowchart LR
 A["01 · Controlled lab"] --> B["02 · Acquisition"]
 B --> C["03 · Hash verification"]
 C --> D["04 · Offline analysis"]
 D --> E["05 · Correlation"]
 E --> F["06 · Findings"]
 classDef entry fill:#163e55,stroke:#38bdf8,color:#f0f9ff
 classDef step fill:#17334a,stroke:#64748b,color:#f0f9ff
 classDef exit fill:#0f4c45,stroke:#2dd4bf,color:#f0fdfa
 class A entry
 class B,C,D,E step
 class F exit
```

## Evidence and findings

| Evidence source | What the investigation established |
| --- | --- |
| Registry and scheduled task records | Corroborated controlled persistence and test account activity |
| Windows Security logs, Sysmon and Prefetch | Correlated execution activity and log clearing |
| NTFS MFT and USN journal | Timestamp discrepancies supported by independent artifacts |
| RAM | Compared active and scanned process records; differences alone do not prove concealment |
| Deleted-file recovery | Two separate tools recovered a selected file with matching hashes |
| File carving | Recovered an XML object; original filename and time metadata remained unconfirmed |

## Selected investigation screenshots

| Lab 01 - Correlated Windows artifacts | Lab 02 - Autopsy timeline |
| --- | --- |
| [![Correlated forensic timeline](screenshots/lab01-correlated-timeline.jpg)](screenshots/lab01-correlated-timeline.jpg) | [![Autopsy daily timeline](screenshots/lab02-autopsy-timeline.png)](screenshots/lab02-autopsy-timeline.png) |

[View the full gallery of nine original investigation screenshots](screenshots/README.md). Each capture is linked to the original report figure and accompanied by an evidence-based interpretation.

## Technical toolset

| Acquisition & integrity | Memory | Disk & artifacts |
| --- | --- | --- |
| FTK Imager | Volatility 3 | Autopsy |
| SHA-256 verification | Process and memory analysis | The Sleuth Kit |
| E01 evidence handling | Network and file artifacts | Eric Zimmerman Tools / Timeline Explorer |

## Skills demonstrated

- Digital evidence acquisition and integrity verification
- Windows memory and NTFS forensic analysis
- Windows registry, event log and user activity analysis
- Timeline correlation, deleted-file recovery and file carving
- Evidence-based reporting and clear documentation of limitations

## Scope and evidence handling

This repository is a technical portfolio summary of two academic lab reports. Raw disk images, memory dumps, original logs, unreviewed screenshots and private identifiers are intentionally excluded. The memory acquisition took place after a reboot, and the second lab reused the original disk image. Atypical activity was not conclusively attributed to the controlled tests.

**Author:** [ziyad-123-rgb](https://github.com/ziyad-123-rgb)
