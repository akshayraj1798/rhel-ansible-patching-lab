# RHEL Ansible Patching & Hardening Lab

Production-style Ansible automation for Red Hat Enterprise Linux (RHEL 8/9) fleets. Designed around real-world patching safety: every patch run validates disk space, repository health, and active services before applying updates, then verifies critical daemons and reboot state afterward.

## Workflow Architecture

```mermaid
flowchart LR
    A["Inventory & Group Vars"] --> B["Pre-Patch Checks (Disk, Repos, Services)"]
    B --> C["DNF Security / Full Patching"]
    C --> D{"Reboot Required?"}
    D -->|Yes| E["Controlled Reboot & Wait"]
    D -->|No| F["Post-Patch Sanity Verification"]
    E --> F
    F --> G["Compliance Report & Hardening Baseline"]
```

## Repository Structure

```text
.
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── patch_and_verify.yml
│   └── harden_baseline.yml
├── roles/
│   ├── rhel_patching/
│   │   ├── defaults/main.yml
│   │   └── tasks/
│   │       ├── main.yml
│   │       ├── pre_checks.yml
│   │       ├── apply_patches.yml
│   │       └── post_checks.yml
│   └── rhel_hardening/
│       ├── defaults/main.yml
│       └── tasks/main.yml
└── .github/workflows/lint.yml
```

## Quick Start

1. Update `inventory/hosts.ini` with your target RHEL hosts.
2. Run a dry run first:
   ```bash
   ansible-playbook playbooks/patch_and_verify.yml --check --diff
   ```
3. Apply security patches with automated pre- and post-checks:
   ```bash
   ansible-playbook playbooks/patch_and_verify.yml -e "patch_security_only=true"
   ```
4. Apply the SSH, SELinux, and `firewalld` hardening baseline:
   ```bash
   ansible-playbook playbooks/harden_baseline.yml
   ```

## Safety Guardrails
- Aborts patching if `/var` or `/boot` falls below configurable free-space thresholds.
- Verifies `needs-restarting -r` before triggering a controlled reboot.
- Confirms critical services (`sshd`, `chronyd`, `firewalld`) are active post-patch.
- Validated on every push using `ansible-lint` and `yamllint` via GitHub Actions.
