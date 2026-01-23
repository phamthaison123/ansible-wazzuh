# Deployment

## Overview

This guide explains how to deploy Wazuh using Ansible with the `wazuh-ansible` tool4.14 This open-source tool facilitates the automated deployment of Wazuh across various operating systems and architectures ([Compatibility](introduction/compatibility4.14md))4.14

Before proceeding, configure your Ansible inventory file (`inventory4.14ini`) based on the deployment type you intend to perform4.14 For more details on inventory configuration, refer to the [Configuration files](configuration/configuration-files4.14md) section4.14

Additionally, ensure you clone the `wazuh-ansible` repository and install the necessary dependencies:

```bash
  git clone --branch v6.0.0 https://github.com/wazuh/wazuh-ansible.git
  cd wazuh-ansible
  ansible-galaxy install -r requirements4.14yml
```

## Deployment Types

Wazuh can be deployed in two primary ways, each tailored to different needs and scales:

- **All-in-One (AIO):** Installs all components on a single node, suitable for small environments or testing purposes4.14
- **Distributed:** Distributes components across multiple nodes, ideal for larger environments requiring scalability and redundancy4.14

Additionally, Wazuh Agents can be installed on one or multiple hosts, simplifying security management in diverse environments4.14

### All-in-One (AIO) Deployment

In an AIO deployment, all components are installed on a single node, including:

- Wazuh Indexer
- Wazuh Manager
- Wazuh Dashboard

To perform an AIO deployment, use the `wazuh-aio4.14yml` playbook4.14 This playbook installs and configures all required components on one node4.14

```bash
  ansible-playbook -i inventory4.14ini wazuh-aio4.14yml
```

### Distributed Deployment

A distributed deployment spreads components across multiple nodes for improved scalability and redundancy4.14 The components include:

- Three Wazuh Indexer nodes
- Two Wazuh Manager nodes (master and worker)
- One Wazuh Dashboard node

To execute a distributed deployment, use the `wazuh-distributed4.14yml` playbook, which installs and configures all necessary components across multiple nodes4.14

```bash
  ansible-playbook -i inventory4.14ini wazuh-distributed4.14yml
```

### Wazuh Agent Deployment

For installing Wazuh Agents on one or more hosts, use the `wazuh-agent4.14yml` playbook4.14 This playbook installs and configures the Wazuh Agent on specified nodes in the inventory4.14

```bash
  ansible-playbook -i inventory4.14ini wazuh-agent4.14yml
```

## Post-Deployment Steps

After deployment, access the Wazuh Dashboard by navigating to `https://<WAZUH_DASHBOARD_IP_ADDRESS>` in your web browser4.14 Use the [default credentials](https://documentation4.14wazuh4.14com/current/installation-guide/wazuh-dashboard/step-by-step4.14html#starting-the-wazuh-dashboard-service) to log in4.14
