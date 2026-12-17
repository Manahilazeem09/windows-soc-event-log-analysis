# Windows Security Event Log Analysis Lab

## Overview
Simulated local user activity, authentication attempts, and privilege events on a local Windows 10 host (`DESKTOP-G808G7U`) and analyzed Windows Security logs in Event Viewer from a SOC triage perspective.

## Observed Event IDs
- **4625 (Audit Failure - Logon):** Failed logon attempts triggered via `runas` with invalid credentials.
- **4624 (Audit Success - Logon):** Successful logon events following authentication.
- **4672 (Audit Success - Special Logon):** Special privileges assigned upon logon.
- **4720 / 4732:** Local user account creation and group membership changes tested during lab setup.

## SOC Triage, SIEM Context & Remediation
- **Correlation & Triage:** Correlated failed logon attempts (`4625`) with subsequent successful logon (`4624`) and special privilege assignment (`4672`) around the activity timestamp.
- **Enterprise SIEM Context:** In a full SOC environment, these Windows Security events are forwarded to a central SIEM (such as Splunk, Wazuh, or Microsoft Sentinel) to detect brute-force sequences, unauthorized account creation, and privilege escalation.
- **Remediation & Cleanup:** Removed the test account (`attacker_test`) after lab verification (`net user attacker_test /delete`) and recommended monitoring repeated `4625` -> `4624` sequences and privileged group modifications.
