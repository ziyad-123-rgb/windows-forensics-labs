# Windows Forensics Labs

> Digital Forensics & Incident Response | Academic portfolio | December 2026

A two-part investigation of an authorized Windows 10 virtual machine, from evidence acquisition and artifact correlation to advanced NTFS and recovery analysis.

## Case studies

| Case study | Focus |
| --- | --- |
| [Lab 01 — Evidence acquisition and forensic investigation](labs/lab-01.md) | RAM, disk, Windows artifacts, timeline reconstruction |
| [Lab 02 — Advanced disk forensics](labs/lab-02.md) | Autopsy, NTFS, deleted files, file carving |

## Investigation methodology

```mermaid
flowchart LR
 A[Controlled lab] --> B[Evidence acquisition]
 B --> C[Integrity verification]
 C --> D[Disk and memory analysis]
 D --> E[Timeline correlation]
 E --> F[Findings and limitations]
```

## Toolset

FTK Imager · The Sleuth Kit · Volatility 3 · Eric Zimmerman Tools · Timeline Explorer · Autopsy

## Key outcomes

- Correlated registry, event logs, Prefetch and NTFS artifacts to reconstruct controlled activity.
- Examined memory after reboot and distinguished observation from proof of malicious activity.
- Recovered a deleted file using two independent tools with matching file hashes.
- Identified limitations of file carving and timestamp interpretation.

## Scope and evidence handling

This work was performed in an academic lab. This repository contains a public-facing technical summary, not raw case evidence. Disk images, memory dumps, original logs, private identifiers and unreviewed reports are excluded. Conclusions are limited to the evidence available at acquisition time.
