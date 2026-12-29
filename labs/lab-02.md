# Lab 02 — Advanced Windows disk forensics

## Objective

Use the existing E01 evidence from Lab 01 for a deeper offline investigation of NTFS, deleted entries, file carving and timeline correlation.

## Method

1. Ingest the evidence into Autopsy and review artifact categories.
2. Examine the NTFS Master File Table and compare Standard Information and File Name timestamps.
3. Correlate metadata with USN journal records.
4. Review deleted-file entries and recover a selected file.
5. Compare recovery outputs with independent tools and validate file hashes.
6. Inspect file-carving results and document provenance limits.

## Findings

| Observation | Interpretation |
| --- | --- |
| Timestamp inconsistencies corroborated by USN records | Confirmed manipulation in the controlled scenario |
| Deleted file recovered by two tools with matching hashes | Demonstrated reproducible recovery |
| XML recovered by signature-based carving | Original filename and timestamps could not be established |
| Extension mismatch and alternate data streams | Indicators for further review, not standalone proof of malicious intent |

## Limitations

Autopsy result counts describe artifacts rather than unique user actions. Carved files may be incomplete or duplicated. The prior acquisition hashes were retained as references; a new full-image hash was not claimed for Lab 02.

## Tools

Autopsy, PhotoRec Carver, The Sleuth Kit and NTFS artifact analysis tools.

## Autopsy and recovery results

| Result category | Reported count |
| --- | ---: |
| Run Programs artifacts | 869 |
| Recent document artifacts | 21 |
| USB traces | 13 |
| Web history entries | 9 |
| Extension mismatches | 203 |
| Carved objects | 493 |

The carving output included 474 DLL, 18 TXT and one XML object. These are signature-based records, not necessarily intact or distinct files. Artifact counts should not be interpreted as unique user actions.

[Return to project overview](../README.md)

[View the four original Lab 02 screenshots](../screenshots/README.md#lab-02---advanced-disk-forensics).
