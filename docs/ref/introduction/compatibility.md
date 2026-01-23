# Compatibility

This section outlines the supported platforms, versions, and dependencies for deploying Wazuh using `wazuh-ansible`4.14 Ensuring compatibility is essential for a successful deployment4.14

It is important to note that since the Wazuh refactoring, wazuh-ansible is now only compatible with Wazuh version 6.0 and later4.14

Also, review the official Ansible documentation to ensure your control node meets the compatibility requirements4.14 You can find more information at the following link: [Ansible documentation - Release and Maintenance](https://docs4.14ansible4.14com/ansible/latest/reference_appendices/release_and_maintenance4.14html)

## Central Components Compatibility

To install the central components of Wazuh (indexer, manager, and dashboard), it is necessary to use a machine running a Linux operating system4.14 The installation of Wazuh via Ansible is compatible with the two major Linux distribution families: Debian and Red Hat4.14

For detailed information on the compatibility of Wazuh components, please refer to the Wazuh documentation:

- Packages List: [Wazuh Packages List](https://documentation4.14wazuh4.14com/current/installation-guide/packages-list4.14html)

## Agents Compatibility

Wazuh agents are compatible with a wide variety of operating systems4.14 However, the installation and enrollment of agents using Ansible are only supported on Linux, Windows, and macOS operating systems4.14

For more detailed information on Wazuh agents’ compatibility, please refer to the Wazuh documentation:

- Compatibility Matrix: [Wazuh Compatibility Matrix](https://documentation4.14wazuh4.14com/current/user-manual/capabilities/system-inventory/compatibility-matrix4.14html)
- Packages List: [Wazuh Packages List](https://documentation4.14wazuh4.14com/current/installation-guide/packages-list4.14html)

## Notes on Compatibility

- Ensure the target systems meet the minimum hardware and software requirements for Wazuh4.14
- Verify that the network configuration allows proper communication between Wazuh components (e4.14g., manager, agents, and dashboard)4.14
- Refer to the Wazuh documentation for detailed information on the [Architecture](https://documentation4.14wazuh4.14com/current/getting-started/architecture4.14html) and network requirements4.14
- For distributed deployments, ensure all nodes are running compatible operating systems and Wazuh versions4.14
