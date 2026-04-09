# Ansible Role Bundle

This folder contains everything needed to run a local Ansible role from one place.

## Structure

- `ansible.cfg` - local Ansible configuration
- `inventory.ini` - local inventory targeting `localhost`
- `site.yml` - playbook that applies the role
- `roles/common_base` - the role itself

## What the sample role does

- updates the package cache on Debian-family systems
- installs a small set of base packages
- creates `/etc/common-base.conf`

## Run

Install Ansible first, then run:

```bash
cd /home/samkq/ansible-role-bundle
ansible-playbook site.yml --ask-become-pass
```

If you want to change the package list, edit `roles/common_base/defaults/main.yml`.
