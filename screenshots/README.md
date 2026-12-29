# Investigation screenshots

Selected authentic screenshots from the two academic investigations, copied byte-for-byte from the archived report annexes. The figure references correspond to the original reports. Images are not generated or retouched. Captures containing direct personal or machine identifiers or raw evidence hashes were excluded from this selection.

## Lab 01 - Acquisition and forensic correlation

### Memory acquisition (original figure 1)

FTK Imager confirms that the memory capture finished successfully. The acquisition happened after the VM reboot.

![FTK Imager confirms successful memory capture](lab01-memory-acquisition.png)

### Master File Table (original figure 4)

FTK Imager displays the NTFS partition and selected MFT record for metadata examination.

![FTK Imager and NTFS MFT inspection](lab01-mft-inspection.png)

### Timestamp comparison (original figure 21)

The Standard Information and File Name creation timestamps differ for the two controlled test files; these differences were corroborated by additional artifacts.

![SI and FN timestamp differences](lab01-si-fn-timestamps.jpg)

### Memory process records (original figure 32)

Process records were compared using Volatility and displayed in Timeline Explorer. Residual entries alone do not prove concealment or malicious activity.

![Memory process records viewed in Timeline Explorer](lab01-memory-processes.jpg)

### Correlated timeline (original figure 37)

UTC events corroborated using Windows registry, Security, Sysmon, Prefetch, and NTFS artifacts.

![Correlated forensic timeline](lab01-correlated-timeline.jpg)

## Lab 02 - Advanced disk forensics

### Autopsy timeline (original figure 3)

Daily activity peaks in the GMT/UTC timeline. The screenshot also documents Autopsy's 5,000-event display limit for the selected interval.

![Autopsy timeline in UTC](lab02-autopsy-timeline.png)

### NTFS timestamp examination (original figure 5)

The SI and FN creation timestamp discrepancy supports the controlled timestamp-manipulation finding when correlated with the USN journal.

![NTFS timestamp comparison](lab02-ntfs-timestamp-comparison.png)

### File recovery examination (original figure 9)

Sleuth Kit output shows NTFS attributes, a resident DATA attribute and two deleted entries with the same file name. The subsequent recovery verification is documented in the report.

![Sleuth Kit file and NTFS attribute examination](lab02-ntfs-file-recovery.png)

### Alternate data streams (original figure 14)

Nine filesystem objects with alternate data streams. The existence of an ADS is not, in itself, proof of malicious concealment.

![Alternate data stream artifact inspection](lab02-alternate-data-streams.png)

[Return to project overview](../README.md)
