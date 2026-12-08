# My First SOC Lab with Wazuh

I built this lab to learn how a security operations center (SOC) collects and reviews endpoint telemetry. I configured a Google Cloud VM for Wazuh, registered an endpoint agent, and used the Wazuh dashboard to confirm that endpoint data was arriving.

## 1. Prepare the cloud VM

I selected an E2 VM configuration with 4 vCPUs and 16 GB of memory. The instance settings show an Ubuntu 24.04 LTS Minimal boot image, a 50 GB disk, and the `wazuh-agent` network tag. I reviewed the VPC firewall settings as part of the setup.

![Google Cloud VM configuration with 4 vCPUs and 16 GB of memory](screenshots/01-vm-machine-type.png)

![Google Cloud VM settings showing the Ubuntu boot image, disk size, and network tag](screenshots/02-vm-storage-and-network-tag.png)

## 2. Check the agent status

The agent appeared in the Wazuh agent list with the status **never connected**. This gave me a concrete troubleshooting checkpoint: the agent record existed, and I still needed evidence that the endpoint was communicating with Wazuh.

![Wazuh agent list showing the initial never connected status](screenshots/03-agent-never-connected.png)

## 3. Verify endpoint telemetry

The later endpoint summary showed an event timeline, MITRE ATT&CK tactic mappings, and compliance breakdowns. I used the dashboard to confirm that Wazuh had received telemetry from the endpoint.

![Wazuh endpoint dashboard showing event counts, MITRE ATT&CK tactics, and compliance categories](screenshots/04-wazuh-endpoint-telemetry.png)

## What I learned

Registering an agent and verifying its telemetry are separate checkpoints. The agent list helped me track connection state, and the endpoint dashboard gave me a way to verify that data was flowing.

Tools used: Google Cloud Compute Engine, Ubuntu 24.04 LTS, and Wazuh.

