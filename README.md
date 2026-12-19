<p align="center">
  <img src="docs/assets/header.gif" alt="Wazuh EDR in Azure: planned guide to deploy Wazuh on an Azure Linux VM" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Wazuh-5.0.0-3FB950" alt="Wazuh 5.0.0">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-Linux%20VM-0078D4?logo=microsoftazure&logoColor=white" alt="Microsoft Azure Linux VM">
  <img src="https://img.shields.io/badge/status-not%20written%20yet-orange" alt="Status: not written yet">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT licence">
</p>

# Wazuh EDR Deploy in Azure

> [!NOTE]
> **This guide has not been written yet.** The repo only holds this page and the licence. Until it is, use the official Wazuh quickstart linked below. The facts on this page were checked against the Wazuh documentation on 19 December 2026.

The plan is a walkthrough of installing **Wazuh** (an open-source security platform for endpoint detection, log analysis and compliance) on a Linux virtual machine in **Microsoft Azure**, then connecting endpoints to it.

<p align="center">
  <img src="docs/assets/usage.gif" alt="Terminal: sudo bash ./wazuh-install-5.0.0.sh -a -id" width="80%">
</p>

## Current official install (Wazuh 5.0.0)

From the [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html):

- **Server OS (64-bit, x86_64 or ARM64):** Amazon Linux 2023, Ubuntu 24.04 LTS or 26.04 LTS, Red Hat Enterprise Linux 9 or 10.
- **Size for an all-in-one server with up to 25 agents:** 4 vCPU, 8 GB RAM, 120 GB disk (about 90 days of data). All-in-one supports up to 100 endpoints; beyond that Wazuh recommends a distributed deployment.
- **Install command** (run on the VM):

  ```bash
  curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
  sudo bash ./wazuh-install-5.0.0.sh -a -id
  ```

  `-a` installs the Wazuh manager, indexer and dashboard on one host. `-id` installs the packages they depend on.
- **Agents reaching the server by a public IP or DNS name** (common in Azure): add `-as <ADDRESS>` to the install command so the agent listener certificate includes that address.
- **After install:** the script prints the dashboard address and the `admin` password. Open `https://<VM public IP or DNS name>` in a browser. Expect a certificate warning, because Wazuh creates its own certificate authority.

Check the quickstart's **required ports** list before you create the Azure network security group rules, and allow those ports only from the address ranges that need them.

## Azure notes

- Pick an image from the supported OS list above and a VM size with at least 4 vCPU and 8 GB RAM.
- Don't expose the dashboard or SSH to the whole internet. Limit the network security group rules to your own IP range, or use Azure Bastion or a VPN.
- Store the admin password the installer prints in a password manager, not in this repo.

## License

MIT. See [LICENSE](LICENSE).
