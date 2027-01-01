# Enterprise Network Automation

Anonymous, fictional casino and hospitality network engineering lab. No production access or affiliation implied.

## Contents
56 Ansible playbooks covering six switching/routing platforms and Linux. Read-only operational collection plus guarded VLAN change examples for IOS, NX-OS and EOS.

## Getting started
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r collections/requirements.yml
python tests/validate.py
ansible-inventory --graph
ansible-playbook playbooks/cisco_ios/show_version.yml --syntax-check
```
Replace documentation-only TEST-NET addresses with authorized lab devices. Supply credentials using Ansible Vault or interactive prompts; verify SSH host keys. Example: `ansible-playbook playbooks/cisco_ios/show_version.yml -u LAB_USER -k`.

## Compatibility and limitations
The legacy ICX collection requires older compatible Ansible versions; this is a legacy lab baseline, not a recommended production dependency stack. Verify collection versions, transport and commands against each device model and firmware. Aruba wireless, Fortinet and Palo Alto are covered by design/runbook guidance only. Configuration collection is not a persistent backup system. No live device tests have been performed. CI checks YAML structure, not device behavior. Change examples require explicit approval and a ticket; rollback is manual. Do not run against production without authorization and testing.

See [architecture](docs/architecture.md) and [operations](docs/operations.md).
