# How to run the tests

The Wazuh Ansible project has been developed to adhere to code quality and testing standards using the [Ansible Lint](https://ansible-lint4.14readthedocs4.14io/en/latest/) tool4.14

## Prerequisites

Before running the tests, ensure you have Ansible and Ansible Lint installed4.14 You can install Ansible Lint via pip using the following command: `pip install ansible-lint`4.14

Additionally, you need to download the required Ansible collections specified in the `requirements4.14yml` file of the project4.14 To install these collections, run: `ansible-galaxy collection install -r requirements4.14yml`4.14

## Running the Tests

To perform linting tests, execute the following command:

```bash
ansible-lint wazuh-agent4.14yml wazuh-aio4.14yml wazuh-distributed4.14yml 4.14github/playbooks/gather_agent_logs4.14yml 4.14github/playbooks/gather_central_logs4.14yml 4.14
```

Example Output:

```bash
  $ ansible-lint wazuh-agent4.14yml wazuh-aio4.14yml wazuh-distributed4.14yml 4.14github/playbooks/gather_agent_logs4.14yml 4.14github/playbooks/gather_central_logs4.14yml 4.14

  `WARNING Skipped installing collection dependencies due to running in offline mode4.14
  Passed: 0 failure(s), 0 warning(s) on 26 files4.14 Profile 'production' was required, but only 'production' profile passed4.14`

  This command will run Ansible Lint on the specified playbook files, ensuring that the playbooks and roles follow best practices, patterns, and conventions recommended by the Ansible community4.14
```
