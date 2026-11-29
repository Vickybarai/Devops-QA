Linux Server Patching Automation Using Ansible

Overview

Automate Linux server patching using Ansible. This playbook checks the current kernel version, updates installed packages, reboots servers, and verifies the system after patching.

Prerequisites

- Ansible installed on the control node.
- SSH connectivity to managed servers.
- Sudo privileges on remote servers.
- Internet or repository access.

1. Inventory Setup

Configure the inventory file at "/etc/ansible/hosts" and add your target servers.

[prodservers]
192.168.1.10
192.168.1.11

Test connectivity:

ansible prodservers -m ping

2. Create Ansible Playbook

Create a file named "patch.yml".

vi patch.yml

Add the following configuration:

---
- name: Perform Patching on Linux Servers
  hosts: prodservers
  become: yes
  gather_facts: yes

  tasks:
    - name: Check current kernel version
      command: uname -r
      register: kernel_before

    - name: Display current kernel version
      debug:
        msg: "{{ kernel_before.stdout }}"

    - name: Check system date
      command: date

    - name: Update all installed packages
      ansible.builtin.dnf:
        name: "*"
        state: latest
        update_only: yes

    - name: Reboot the server
      ansible.builtin.reboot:
        reboot_timeout: 600

    - name: Verify kernel version after patching
      command: uname -r
      register: kernel_after

    - name: Display updated kernel version
      debug:
        msg: "{{ kernel_after.stdout }}"

Note: This playbook uses DNF for RHEL-based Linux distributions. For older YUM-based systems, use "ansible.builtin.yum". For Ubuntu, use "ansible.builtin.apt".

3. Syntax Verification

Check the playbook for YAML and Ansible syntax errors.

ansible-playbook patch.yml --syntax-check

4. Set File Permissions

Provide read and write permissions to the owner and read permissions to others.

chmod 644 patch.yml

5. Test Connectivity

Verify SSH connectivity with all managed servers.

ansible prodservers -m ping

6. Execute Playbook

Run the playbook to start the patching process.

ansible-playbook patch.yml

Run against a specific server:

ansible-playbook patch.yml --limit 192.168.1.10

Perform a dry run:

ansible-playbook patch.yml --check

7. Verify Patching

Check the kernel version after patching.

ansible prodservers -m command -a "uname -r"

Check server uptime:

ansible prodservers -m command -a "uptime"

8. Execution Workflow

1. Configure server inventory.
2. Establish SSH connectivity.
3. Execute the Ansible playbook.
4. Check the current kernel version.
5. Update installed packages.
6. Reboot managed servers.
7. Verify kernel version and server availability.

9. Production Considerations

- Take server snapshots or backups before patching.
- Execute patching during approved maintenance windows.
- Use rolling updates to avoid simultaneous server downtime.
- Verify application health after reboot.
- Maintain a rollback and recovery plan.

Technologies Used

"Linux" | "Ansible" | "YAML" | "SSH" | "DNF/YUM" | "Automation"
