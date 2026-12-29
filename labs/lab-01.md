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
