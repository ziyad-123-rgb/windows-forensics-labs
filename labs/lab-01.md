# Lab 01 — Windows forensic investigation

## Objective

Reconstruct controlled activity in a Windows 10 VM using acquired memory and disk evidence, maintaining integrity and separating confirmed findings from hypotheses.

## Acquisition and analysis

- Acquired a memory dump and a segmented E01 disk image with FTK Imager.
- Verified image integrity and recorded SHA-256 hashes of transferred evidence containers.
- Examined NTFS artifacts, Windows registry, event logs, Prefetch, Amcache, ShimCache, LNK files and Jump Lists with offline forensic tools.
- Analyzed the memory dump using Volatility 3.
- Correlated timestamps in UTC across independent artifacts.

## Findings

| Observation | Interpretation |
| --- | --- |
| Run value, scheduled task and test account artifacts | Corroborated controlled lab activity |
| PowerShell and related execution traces | Supported by multiple sources |
| Timestamp changes and Security log clearing | Evidence consistent with controlled anti-forensics tests |
| Additional process records in memory scans | Not sufficient on their own to establish concealment |
| Atypical activity predating the controlled tests | Requires further investigation; not attributed to the tests |

## Limitations

The memory capture occurred after a reboot. Volatile traces from earlier activity may be absent. Executable memory regions alone do not establish process injection. The atypical activity was not conclusively classified.

## Tools

FTK Imager, The Sleuth Kit, Eric Zimmerman Tools, Timeline Explorer and Volatility 3.

## Evidence volume and correlation

| Metric | Recorded result |
| --- | --- |
| Memory capture | 2 GiB, after VM reboot |
| Virtual disk | 60 GiB, six compressed E01 segments |
| Image verification | FTK MD5/SHA-1 matched; no bad blocks reported |
| Container integrity | SHA-256 hashes recorded for transferred files |
| Correlated timeline | 43 milestones; 29,848 targeted artifact rows |
| Volatility PsList | 79 valid process identities, 75 without an exit time |
| Volatility PsScan | 106 distinct process identities |

The process counts describe tool results, not confirmed malicious processes. Findings are based on corroboration, not an individual indicator.

[Return to project overview](../README.md)

[View the five original Lab 01 screenshots](../screenshots/README.md#lab-01---acquisition-and-forensic-correlation).
