# Wazuh SOC Lab

Built an end-to-end Wazuh lab with a Windows endpoint, Sysmon telemetry, and a Wazuh server on Google Cloud. I investigated a detection gap for suspicious `mshta.exe` execution, created custom rule **100100**, mapped it to MITRE ATT&CK **T1218.005**, and verified the level-12 alert.

- [Read the full lab walkthrough](README.md)
- [View the sanitized verified alert](evidence/mshta-alert-100100.json)
- [View the custom rule](rules/local_rules.xml)

**Skills:** Wazuh, Sysmon, Windows event collection, detection engineering, MITRE ATT&CK mapping, alert validation, cloud troubleshooting.
