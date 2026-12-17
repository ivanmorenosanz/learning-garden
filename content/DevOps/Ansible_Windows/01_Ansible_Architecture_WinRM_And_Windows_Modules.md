---
tags: [devops, ansible, windows, winrm, yaml, golden-image, learning]
created: 2026-12-10
updated: 2026-12-17
source:
  - https://docs.ansible.com/ansible/latest/os_guide/windows_winrm.html
  - https://docs.ansible.com/ansible/latest/collections/ansible/windows/index.html
---

# 01 — Ansible Architecture, WinRM & Windows Modules

> Up: [[Ansible_Windows|Ansible for Windows index]] · Related: [[DevOps/Packer_Image_Factory/01_Golden_Images_Packer_And_Azure_Compute_Gallery|Packer Image Factory]]

In [[DevOps/Packer_Image_Factory/01_Golden_Images_Packer_And_Azure_Compute_Gallery|Packer Image Factory]], Packer stood up a temporary Windows 11 VM cleanly — **but left it unconfigured**. Rather than maintaining a fragile 800-line imperative PowerShell script that crashes half-way if a directory already exists, modern image factories delegate OS customization to **Ansible for Windows**.

![[DevOps/Packer_Image_Factory/images/packer-ansible-compute-gallery-pipeline.jpg]]

---

## 1.1 Agentless Control Node vs. Managed Windows Host

Why engineers choose Ansible for Packer builds and Windows golden images:

1. **Zero target agent to strip before Sysprep:** Unlike SCCM or Puppet agents (which must be uninstalled cleanly before capturing a golden image!), Ansible installs **nothing** permanently on the Windows VM. The Linux CI/CD runner (`control node` — often installed cleanly via `pipx` + `pywinrm`) connects over the network, pushes tiny temporary PowerShell modules over WinRM, runs them, and deletes them.
2. **Declarative & Idempotent (`ok` vs `changed`):** Running an Ansible playbook twice yields zero errors and reports `changed=0` on the second run — every module checks current state (`Get` -> compare -> `Set` only if drifted) before changing registry keys or services.
3. **Structured YAML Hierarchy:**
   - **Inventory (`hosts.ini` / Packer generated):** Which target hosts/IPs to configure and connection settings (`ansible_connection: winrm`).
   - **Variables (`group_vars/`, `defaults/main.yml`):** Feature flags, app package URLs, registry maps — letting one shared playbook adapt across *Shared* vs *Personal* images cleanly!
   - **Playbooks & Roles:** A playbook (`playbook-windows-sh-default.yml`) sequences reusable **roles** (e.g., `role-fslogix`, `role-teams-vdi`, `role-os-hardening`), each composed of ordered **tasks** and conditional **handlers** (`Reboot if updates installed`).

---

## 1.2 Connecting Over WinRM (`5985` / `5986`): Transport & Auth

While Linux targets talk SSH (`22`), Ansible connects to Windows primarily over **Windows Remote Management (WinRM)** (`WSMan` over HTTP/HTTPS):

| Setting | Best Practice in Packer / Private VNet | Why / Security Note |
|---|---|---|
| **Port & TLS** | **`5986` HTTPS** (`ansible_winrm_scheme: https`) | Plain HTTP **`5985`** sends payloads with weaker transport guarantees; Packer generates a temporary self-signed TLS cert on the build VM automatically for `5986`! |
| **Cert Validation** | `ansible_winrm_server_cert_validation: ignore` *(ONLY for ephemeral private build VMs)* | Self-signed temporary certificates on ephemeral Packer build VMs aren't signed by an enterprise CA; keep `validate` for permanent domain servers with CA certs |
| **Auth Protocol** | **NTLM / Negotiate** (local workgroup build VM) or **Kerberos** (AD domain-joined hosts) | Workgroup Packer build VMs are not domain-joined yet, so local admin auth over `5986` HTTPS uses **`ntlm`** (always pair NTLM with `5986` SSL!) |
| **Packer Proxy Rule** | Packer opens a local proxy/tunnel (`packer` ansible provisioner) | Remember to pass `ansible_user` and let Packer supply the temporary private IP + WinRM credentials cleanly without hardcoding passwords |

---

## 1.3 Essential `ansible.windows` & `chocolatey` / Software Patterns

Inside Windows playbooks, you almost exclusively rely on the **`ansible.windows`** (and **`community.windows`**) collections instead of shelling out blindly:

| Task Type | Module Name | Why Better Than Raw PowerShell |
|---|---|---|
| **Registry keys** (FSLogix, Teams `IsWVDEnvironment`, OneDrive) | `ansible.windows.win_regedit` | Automatically creates parent keys, validates `dword`/`string`/`expandstring` types, checks value before writing (`idempotent`) |
| **Check before acting** | `ansible.windows.win_reg_stat` / `ansible.windows.win_stat` | Inspects file/key existence safely (`register: out`) for conditional `when: not out.exists` guards |
| **Files & Unzip** | `ansible.windows.win_copy` · `community.windows.win_unzip` | Stages software bundles (e.g. `Packages.zip` from Storage/Artifact) and extracts cleanly |
| **Windows Services & Features** | `ansible.windows.win_service` · `ansible.windows.win_optional_feature` | Starts/disables services (`WSearch`, `RDAgent`), enables/removes optional Windows features cleanly |
| **Windows Updates** | `ansible.windows.win_updates` | Searches WSUS/Windows Update categories (`SecurityUpdates`, `CriticalUpdates`), automatically handles multi-pass reboots! |
| **Custom PowerShell** | `ansible.windows.win_powershell` | Runs arbitrary PS blocks cleanly *with* `changed_when:` / `$Ansible.Changed` control for custom installers (e.g. `FSLogixAppsSetup.exe /install /quiet /norestart`, `teamsbootstrapper.exe`) |

```yaml
# Example: Idempotent FSLogix + Teams VDI registry configuration
- name: Enable Teams AVD Media Optimization flag
  ansible.windows.win_regedit:
    path: HKLM:\SOFTWARE\Microsoft\Teams
    name: IsWVDEnvironment
    data: 1
    type: dword

- name: Disable AutoAdminLogon before image capture
  ansible.windows.win_regedit:
    path: HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Winlogon
    name: AutoAdminLogon
    data: "0"
    type: string
```

---

## 1.4 Golden-Image Operational Gotchas in Ansible

1. **Cleanup vs. Debugging (`win_auto_logon` / Temp zips):** Engineers often comment out final cleanup tasks or turn on `win_auto_logon` while debugging a failing software install. **Audit rule:** Verify cleanup tasks (`Delete C:\Temp\Packages`, `Disable AutoAdminLogon`) are uncommented before merging to Main!
2. **Idempotent Error Handling (`win_powershell`):** `ansible.windows.win_powershell` defaults to `changed: true` every run unless your PowerShell sets `$Ansible.Changed = $false` or tests `$Ansible.CheckMode`.
3. **Executable Installers vs MSI (`msiexec`):** Bootstrappers such as `FSLogixAppsSetup.exe` are **NOT `.msi` files** — invoking `msiexec /i FSLogixAppsSetup.exe` inside Ansible fails immediately! Use `args: /install /quiet /norestart` (or `win_package` with proper `product_id`).

---

## Key takeaways

- **Ansible** configures Windows hosts **agentlessly** over **WinRM HTTPS (`5986`)**, leaving zero permanent agent behind on golden images.
- Organize configuration via **Playbooks -> Roles -> Tasks -> `group_vars`**, keeping environment-specific package URLs/flags separate from OS task logic.
- Prefer built-in declarative **`ansible.windows.*` modules** (`win_regedit`, `win_updates`, `win_service`, `win_powershell`) for idempotent builds and automatic multi-reboot Windows Update orchestration.

## Test yourself

1. Why is Ansible considered "agentless" on Windows, and why is that a major advantage for AVD golden images? ✅ **Ansible pushes temporary PowerShell modules over WinRM (`5986`) from the CI runner and deletes them after execution — so there is no management agent installed in the VM that must be uninstalled or sanitized before Sysprep.**
2. Why does a Packer temporary build VM normally use WinRM `5986` + NTLM + `server_cert_validation: ignore`, whereas permanent domain servers use Kerberos + trusted certs? ✅ **A fresh Packer Marketplace build VM is workgroup-only (not AD-joined yet, so Kerberos isn't available) and uses a self-signed ephemeral SSL cert generated by Packer.**
3. Why does running `msiexec /i FSLogixAppsSetup.exe /quiet` inside an Ansible task fail? ✅ **Because `FSLogixAppsSetup.exe` is an `.exe` setup bootstrapper, not an `.msi` Windows Installer database; it must be invoked directly with `/install /quiet /norestart`.**

That completes the **Ansible for Windows** track. Continue exploring the other DevOps tracks in the [[DevOps/DevOps|DevOps Hub]] — for example the Packer Image Factory and GitHub Actions tracks.
