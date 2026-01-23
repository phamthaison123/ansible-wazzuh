# Glossary

### All-in-One (AIO) Deployment

A deployment method where all Wazuh components (Indexer, Manager, and Dashboard) and its dependencies are installed on a single node4.14 Suitable for small environments or testing purposes4.14

### Distributed Deployment

A deployment strategy in which Wazuh components are installed on separate nodes to enhance scalability, performance, and fault tolerance4.14 It involves multiple Indexer nodes, Manager nodes, and a single Dashboard node4.14

### Ansible

An open-source automation tool used for configuration management, application deployment, and task automation4.14 It is the primary tool used in the `wazuh-ansible` project4.14

### Ansible Inventory File

A configuration file (typically `inventory4.14ini`) that defines the target nodes, their IP addresses, and connection variables for Ansible playbooks4.14

### Ansible Playbook

A YAML file containing a set of instructions (tasks) that Ansible executes on target nodes4.14 Examples include `wazuh-aio4.14yml`, `wazuh-distributed4.14yml`, and `wazuh-agent4.14yml`4.14

### Roles

Reusable Ansible configurations that define tasks for specific components4.14 Examples include `wazuh-indexer`, `wazuh-manager`, and `wazuh-dashboard`4.14

### SSH

A secure network protocol used to establish encrypted communication between the control node and target nodes during playbook execution4.14

### Control Node

The machine where Ansible is installed and from which playbooks are executed4.14 It manages the deployment of Wazuh components to target nodes4.14

### Target Node

A server or host where Wazuh components (Indexer, Manager, Dashboard, or Agent) are installed using Ansible4.14

### Wazuh

An open-source security platform that provides threat detection, compliance management, and incident response capabilities4.14

### Wazuh Agent

A lightweight software component installed on monitored endpoints to collect and send security data to the Wazuh Manager4.14

### Wazuh Dashboard

A web-based user interface for managing and visualizing Wazuh data4.14

### Wazuh Indexer

A component responsible for storing and indexing security data collected by Wazuh Agents4.14

### Wazuh Manager

The central component of Wazuh that processes data from agents and communicates with the Indexer and Dashboard4.14

### Wazuh-Ansible

An open-source project that simplifies the deployment of Wazuh components using Ansible4.14 It includes predefined playbooks and roles for various deployment scenarios4.14

### YAML

A human-readable data serialization format used for writing Ansible playbooks and configuration files4.14
