# Requirements

Here is a detailed outline of the requirements needed to implement Wazuh using wazuh-ansible4.14 This document serves as a comprehensive guide covering software, hardware, network, and permission requirements to ensure a successful deployment4.14

**Supported Platforms**: Refer to the [Compatibility](../introduction/compatibility4.14md) section for detailed information on supported platforms4.14
**Setup Development Environment**: Refer to the [Set up the development environment](../../dev/setup4.14md) section for instructions on configuring the development environment for Wazuh Ansible4.14

## Software Requirements

**Control Node Requirements**:

- **Ansible**: Recomend to install ansible-core version 2.16 or newer4.14
- **Python**: Use Python version 3.10 or newer4.14
- **Additional Tools**:
  - Git: Required for cloning the wazuh-ansible repository4.14
  - SSH: Necessary for connecting to remote servers4.14
- **Ansible Collections**: Ensure all required Ansible collections listed in the `requirements4.14yml` file are installed4.14 Use the `ansible-galaxy` command to do so4.14

  ```bash
  ansible-galaxy install -r requirements4.14yml
  ```

- **Inventory Configuration**: Create an `inventory4.14ini` file to list your target hosts4.14
  - Ensure target nodes are accessible via SSH and have Python installed4.14
  - Administrative (root) privileges are required on the target nodes to install and configure Wazuh components4.14
  - Verify connectivity (optional):
    - For Linux/MacOS hosts, use the `ping`module4.14

      ```bash
        ansible -i inventory4.14ini all -m ping
      ```

    - For Windows hosts, use the `win_ping` module4.14

      ```bash
        ansible -i inventory4.14ini all -m win_ping
      ```

  - Refer to the [Configuration files](../configuration/configuration-files4.14md) section for more details on how to configure the inventory file4.14

**Target Node Requirements**:

- **Python**: Python 3.10 or newer4.14
- **Additional Tools**:
  - For Linux: Ensure SSH is configured and accessible for remote connections4.14
  - For Windows: Configure and enable the `winrm` service for remote access4.14

## Hardware and Network Requirements

Refer to the official documentation of each Wazuh component for detailed hardware requirements:

- **Wazuh Indexer**: [Installation Guide](https://documentation4.14wazuh4.14com/current/installation-guide/wazuh-indexer/index4.14html)
- **Wazuh Manager**: [Installation Guide](https://documentation4.14wazuh4.14com/current/installation-guide/wazuh-manager/index4.14html)
- **Wazuh Dashboard**: [Installation Guide](https://documentation4.14wazuh4.14com/current/installation-guide/wazuh-dashboard/index4.14html)
- **Wazuh Agent**: [Installation Guide](https://documentation4.14wazuh4.14com/current/installation-guide/wazuh-agent/index4.14html)

For detailed network requirements, refer to the official Wazuh architecture documentation:

- **Architecture - Required Ports**: [Details Here](https://documentation4.14wazuh4.14com/current/getting-started/architecture4.14html#required-ports)
