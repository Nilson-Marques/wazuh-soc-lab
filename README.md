# Wazuh SOC Lab: Custom Mshta Detection

I built this lab to practice the SOC detection workflow: collecting endpoint telemetry, confirming what Wazuh receives, identifying a detection gap, and writing and validating a custom alert.

## Lab architecture

- **Windows 11 endpoint:** Sysmon and Wazuh Agent
- **Cloud host:** Ubuntu 24.04 VM on Google Cloud
- **SIEM:** Wazuh Manager, Indexer, and Dashboard
- **Detection:** Custom rule 100100 for suspicious `mshta.exe` script execution
- **ATT&CK mapping:** T1218.005 — Mshta

## What I did

1. Deployed the Wazuh server components on the Ubuntu VM and enrolled the Windows endpoint.
2. Troubleshot agent connectivity after the VM's ephemeral external IP changed. The agent log and manager's agent list confirmed the connection after the configuration was updated.
3. Configured the Wazuh Agent to collect `Microsoft-Windows-Sysmon/Operational` and checked the log collector state to confirm events were arriving without drops.
4. Ran a local, benign `.sct` test that launched Calculator through `mshta.exe`. The test did not require a remote payload.
5. Confirmed that Sysmon process-creation telemetry was collected, but the default rules did not produce the alert I needed.
6. Added a custom rule, validated the ruleset, repeated the test, and confirmed a level-12 alert.

## Custom rule

The rule matches Sysmon process-creation events for `mshta.exe` when the command line contains script or URL indicators. The rule is provided in [rules/local_rules.xml](rules/local_rules.xml).

> This is a lab rule. Review and tune it for the environment before deploying it in production; legitimate uses of `mshta.exe` can produce false positives.

## Verified alert

The alert was found in the VM's rotated Wazuh alert log. The excerpt below is sanitized: the endpoint agent name has been redacted.

```json
{
  "timestamp": "2026-12-11T17:45:20.782+0000",
  "agent": "[redacted]",
  "rule": {
    "level": 12,
    "description": "Mshta executing script content (T1218.005)",
    "id": "100100",
    "mitre": {
      "id": ["T1218.005"],
      "tactic": ["Defense Evasion"],
      "technique": ["Mshta"]
    },
    "firedtimes": 1,
    "groups": ["sysmon", "windows", "attack"]
  }
}
```

The same verified excerpt is saved as [evidence/mshta-alert-100100.json](evidence/mshta-alert-100100.json).

## Troubleshooting lessons

- An enrolled agent is not necessarily connected. Check both the endpoint agent log and the manager's agent list.
- Confirm the actual Sysmon event channel is being collected before investigating missing detections.
- **Collected does not mean detected.** Archives confirmed the telemetry; the custom rule made the event actionable in alerts.
- GCP ephemeral external IPs can change after a VM restart. Recheck connectivity before changing agent settings.

## Security notes

- I used this lab only on systems I control.
- The lab initially used a broad GCP ingress source range while troubleshooting. That is not a recommended steady-state configuration: restrict access to trusted sources and remove temporary firewall rules.
- Log archiving was enabled temporarily to inspect events. Confirm it is disabled when it is no longer needed, and avoid publishing raw logs or identifiers.

## Existing setup evidence

These earlier screenshots document VM setup and initial telemetry checks:

- [VM machine type](screenshots/01-vm-machine-type.png)
- [VM storage and network tag](screenshots/02-vm-storage-and-network-tag.png)
- [Initial agent status](screenshots/03-agent-never-connected.png)
- [Endpoint telemetry dashboard](screenshots/04-wazuh-endpoint-telemetry.png)

## Tools and skills practiced

Google Cloud Compute Engine · Ubuntu · Wazuh · Sysmon · Windows Event Channels · custom Wazuh rules · MITRE ATT&CK · alert validation · troubleshooting
