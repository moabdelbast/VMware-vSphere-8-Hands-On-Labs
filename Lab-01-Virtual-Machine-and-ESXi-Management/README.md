# Lab 01 — Virtual Machine Creation & ESXi Management

## Overview

This lab documents two activities captured in the original lab notes:

1. Creating and booting a virtual machine named `web_server01` with VMware Photon OS 5.0 through the vSphere Client.
2. Exploring the VMware ESXi 8.0.0 installer startup screens and configuring ESXi management-network settings through the Direct Console User Interface (DCUI).

The second activity is documented only through the installer startup and DCUI network-configuration stages. The supplied evidence does **not** show the complete ESXi installation workflow or a final post-installation validation, so this lab does not claim that a fresh ESXi installation was completed.

## Objectives

- Navigate the vSphere Client virtual-machine creation wizard.
- Select a compute resource and datastore.
- Configure guest OS compatibility and virtual hardware.
- Attach an installation ISO from a Content Library.
- Boot and install Photon OS 5.0.
- Identify the ESXi DCUI and configure management IPv4 and DNS details.

## Lab environment

| Component | Value captured in the lab |
|---|---|
| vCenter Server | `vcsa-01a.vcf.sddc.lab` |
| Datacenter / Cluster | `RegionA01 / RegionA01-COMP01` |
| Target ESXi host | `esx-02a.vcf.sddc.lab` — VMware ESXi 8.0.3 |
| Datastore | `ds-iscsi01` — VMFS |
| Virtual machine | `web_server01` |
| Content Library | `HOL-Library` |
| Guest OS ISO | Photon OS 5.0 minimal, x86_64 |

> **Privacy reminder:** These are the values shown in the training screenshots. Before making the repository public, confirm that the hostnames, domain names, IP addresses, and screenshots are permitted to be shared. Replace or redact environment-specific values where necessary.

## Part A — Create the Photon OS virtual machine

### Virtual machine configuration

| Setting | Configured value |
|---|---|
| Name | `web_server01` |
| Guest OS family | Linux |
| Guest OS version | VMware Photon OS (64-bit) |
| vCPU | 1 |
| Memory | 2 GB |
| Virtual disk | 16 GB |
| Disk provisioning | Thin Provision |
| Network adapter | VMXNET 3 |
| Network | VM Network |
| SCSI controller | VMware Paravirtual |
| ISO source | `HOL-Library` Content Library |

### Implementation steps

1. Open vSphere Client and start the **New Virtual Machine** wizard.
2. Select **Create a new virtual machine**.
3. Choose the target compute resource (`esx-02a.vcf.sddc.lab`).
4. Select the `ds-iscsi01` datastore.
5. Set the guest OS family to **Linux** and version to **VMware Photon OS (64-bit)**.
6. Configure the virtual hardware using the values in the table above.
7. Review the configuration and finish creating the VM.
8. Open **Edit Settings** and select **CD/DVD drive 1**.
9. Mount the Photon OS ISO from the `HOL-Library` Content Library.
10. Power on the VM and open its Web Console.
11. In Photon OS network configuration, select **Configure network automatically** to request network settings through DHCP.
12. Complete the Photon OS installation and reboot.
13. Confirm that the Photon OS login prompt appears.

### Screenshots

| Step | Evidence |
|---|---|
| 1 | ![New virtual machine](./Screenshots/01-new-virtual-machine.jpeg) |
| 2 | ![Compute resource](./Screenshots/02-select-compute-resource.jpeg) |
| 3 | ![Datastore](./Screenshots/03-select-datastore.png) |
| 4–5 | ![Guest OS and hardware](./Screenshots/04-select-guest-os.png) ![Hardware configuration](./Screenshots/05-customize-hardware.png) |
| 6–7 | ![Review settings](./Screenshots/06-review-virtual-machine-settings.png) ![VM created](./Screenshots/07-verify-virtual-machine-created.png) |
| 8–9 | ![Edit settings](./Screenshots/08-edit-vm-settings.png) ![Mount ISO](./Screenshots/09-mount-photon-iso.png) |
| 10–11 | ![Photon boot](./Screenshots/10-photon-os-installer-boot.png) ![Photon network setup](./Screenshots/11-photon-network-configuration.png) |
| 12–13 | ![Installation complete](./Screenshots/12-photon-installation-complete.png) ![First login](./Screenshots/13-photon-first-login.png) |

## Part B — ESXi installer startup and DCUI network configuration

The source notes show the ESXi 8.0.0 installer starting, the keyboard layout selection, the DCUI screen with a DHCP-provided management address, and manual IPv4/DNS/hostname configuration.

### Values captured in the screenshots

| Setting | Value shown |
|---|---|
| ESXi build | VMware ESXi 8.0.0, Build 20513097 |
| Initial management addressing | DHCP |
| Static IPv4 address | `192.168.110.51` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `192.168.110.1` |
| Primary DNS server | `192.168.110.10` |
| Hostname | `esx-01a.corp.vmbeans.com` |

### Implementation steps captured

1. Observe the ESXi installer startup screen.
2. Select the **US Default** keyboard layout.
3. Review the DCUI screen and the temporary DHCP management address.
4. Open **Configure Management Network → IPv4 Configuration**.
5. Select manual IPv4 configuration and enter the static address, subnet mask, and default gateway shown above.
6. Open **DNS Configuration** and choose **Use the following DNS server addresses and hostname**.
7. Enter the primary DNS server and hostname shown above.

### Screenshots

![ESXi installer startup](./Screenshots/14-esxi-installer-startup.png)

![Keyboard layout](./Screenshots/15-esxi-keyboard-layout.png)

![DCUI management address](./Screenshots/16-esxi-dcui-management-address.png)

![Static IPv4 configuration](./Screenshots/17-esxi-static-ipv4-configuration.png)

![DNS configuration](./Screenshots/18-esxi-dns-configuration.png)

![DNS and hostname](./Screenshots/19-esxi-dns-and-hostname.png)

## Key takeaways

- The vSphere Client wizard guides VM creation by separating compute, storage, guest OS compatibility, and virtual hardware configuration.
- Thin Provisioning allocates virtual-disk storage on demand rather than reserving the full configured capacity immediately.
- A Content Library can provide an ISO image for a VM's virtual CD/DVD drive.
- Photon OS can obtain network configuration automatically through DHCP when that option is selected.
- ESXi management networking can be configured from the DCUI, including static IPv4 settings, DNS server details, and hostname.

## Original documentation

The original Arabic, 12-page lab document is included at [`Documentation/Lab-01-Original-Documentation-AR.pdf`](./Documentation/Lab-01-Original-Documentation-AR.pdf).

## Evidence and scope

This README is based on the supplied 12-page PDF and its screenshots. Where the source shows only a configuration screen, this write-up describes the captured configuration and does not infer additional successful tests or outcomes.
