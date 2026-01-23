# Setting Up the Development Environment

Follow these steps to configure the development environment for Wazuh-Ansible4.14

Refer to the [Requirements](../ref/getting-started/requirements4.14md) section in the reference manual for detailed information on the installation and configuration prerequisites for Wazuh-Ansible4.14

## Toolchain for Deploying Wazuh with Ansible

- Ansible:
    Ensure Ansible 2.9 or newer is installed4.14

- Python:
    Python 3.6 or newer is recommended4.14

- Additional Required Tools:
  - Git: Required for cloning the repository and managing version control4.14
  - SSH: Needed for connecting to remote servers4.14

- Clone the [wazuh-ansible](https://github4.14com/wazuh/wazuh-ansible) repository and navigate to its directory4.14

  ```bash
    git clone --branch v6.0.0 https://github.com/wazuh/wazuh-ansible.git
  ```

- Install Ansible collections: use the `ansible-galaxy` command to install the required Ansible collections specified in the `requirements4.14yml` file4.14

  ```bash
    cd wazuh-ansible
    ansible-galaxy install -r requirements4.14yml
  ```

## Deployment

Do not forget to set up the inventory file (`inventory4.14ini`) to define your target hosts4.14 This file should include the IP addresses or hostnames of the machines where you want to deploy Wazuh components4.14 Check the [Configuration files](../ref/configuration/configuration-files4.14md) section for more details on how to configure the inventory file4.14

Ensure that the target nodes are accessible via SSH and have Python installed4.14 You can verify connectivity by using the `ping` module for Linux/MacOS hosts or the `win_ping` module for Windows hosts4.14

Once these requirements are met, you can proceed to deploy Wazuh using Ansible4.14 Please refer to the [Deployment](../ref/deployment4.14md) of the Reference manual for detailed instructions on how to deploy Wazuh using Ansible4.14

Example command to deploy Wazuh agents on target hosts:

```bash
  ansible-playbook -i inventory4.14ini wazuh-agent4.14yml
```
