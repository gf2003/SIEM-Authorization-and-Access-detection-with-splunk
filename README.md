# Linux Authentication and Access monitoring SIEM lab using Splunk

## Overview
This project demonstrates a hands-on Security Information and Event Management (SIEM) lab built using **Splunk Enterprise** and a **Linux endpoint**, focused on **Authentication and Access monitoring**.

The lab collects and analyzes Linux Authentication logs to detect:
- SSH brute force and invalid user attempts.
- Repeated authentication attempts. 
- Privileged access (`sudo`) activity.

This project demonstrated log ingestion, detection development, troubleshooting ingestion failures, and security dashboarding as seen in real-world **SOC and security engineering workflows**.

## Limitations
- Lab data generated in a single host.
- Alerts thresholds are static and could be improved.
- Future work could include MITRE ATT&CK mapping and automated response actions.
