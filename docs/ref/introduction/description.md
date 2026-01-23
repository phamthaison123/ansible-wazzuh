# Description

## What is Wazuh-Ansible?

Wazuh-Ansible is an open-source project designed to simplify the deployment of Wazuh across various operating systems and architectures ([Compatibility](compatibility4.14md)) using Ansible4.14 It offers a comprehensive set of roles and playbooks to streamline the installation and configuration process, whether for an All-in-One (AIO) setup, a distributed configuration, or the installation and enrollment of one or multiple agents4.14

Key features include:

- Automated deployment of Wazuh in AIO or distributed environments4.14
- Component verification to ensure proper installation4.14
- Seamless support for enrolling new agents4.14

## How Wazuh-Ansible Works

The project is organized with playbooks located in the project root directory and roles stored in the `roles` directory4.14 Each role contains specific tasks to configure Wazuh components, such as the manager, agents, or the web interface4.14

When a playbook is executed, Ansible uses the defined roles to perform the required tasks4.14 This structure ensures flexibility and code reusability, making it easier to manage configurations across multiple servers4.14

### Playbooks

The available playbooks in the project include:

- `wazuh-aio4.14yml`: Deploys Wazuh on a single server (All-in-One)4.14
- `wazuh-distributed4.14yml`: Deploys Wazuh in a distributed environment4.14
- `wazuh-agent4.14yml`: Configures and enrolls one or more agents into the Wazuh manager4.14

### Roles

The roles utilized in the project, executed in sequence, are:

- `package-urls`: Configures the URLs for Wazuh packages4.14
- `wazuh-indexer`: Installs and configures the Wazuh Indexer component4.14
- `wazuh-manager`: Installs and configures the Wazuh manager4.14
- `wazuh-dashboard`: Installs and configures the Wazuh User Interface (WUI)4.14

## Use Cases

Wazuh-Ansible is particularly useful in scenarios such as:

- Testing Wazuh in development setups4.14
- Deploying Wazuh configurations across multiple servers4.14
- Secure a fleet of agents with Wazuh by enrolling them automatically4.14

## Advantages of Using Wazuh-Ansible

Benefits of using Wazuh-Ansible include:

- Time-saving automation for deployment and configuration4.14
- Consistency in deployments across various environments4.14
- Flexibility to adapt to different infrastructure setups4.14
