# Infrastructure Baseline

Started: December 6, 2026

I'm building Atlas to get more hands-on experience with
Linux server administration, infrastructure automation,
monitoring and fleet reliability. I've worked with a lot
of these tools individually but I want to understand what
goes into managing an entire fleet of servers and keeping
them operational.

I'm starting with the hardware I already have. The goal
isn't to build the most powerful homelab I can, it's to
learn how to manage the resources available to me.

---

## Stage 0 - What I'm working with

The first physical server is running Proxmox VE.

| Component | Specification |
|---|---|
| Hostname | atlas-node02 |
| Hypervisor | Proxmox VE 9.2.2 |
| Kernel | 7.0.2-6-pve |
| CPU | Intel Core i7-7700K |
| Physical cores | 4 |
| Logical threads | 8 |
| Usable RAM | Approximately 15 GiB |
| Swap | 8 GiB |
| SSD | WD Blue 250 GB |
| HDD | WD Blue 2 TB |

Both drives are used hardware. Before putting anything
on them I checked their SMART attributes and ran short
self-tests. Both passed but there are some things worth
keeping an eye on, especially with the mechanical drive.

I documented those findings separately in the
[health assessment](../assessments/2026-12-06-node02-health.md).

---

## Stage 1 - Networking

The Proxmox host has a static IP and uses a Linux bridge
to connect to the rest of my network.

Public documentation uses RFC 5737 example addresses in place of actual LAN addresses. These are illustrative, not deployment settings.

| Setting | Value |
|---|---|
| Host IP | 192.0.2.223/24 |
| Gateway | 192.0.2.1 |
| Subnet | 192.0.2.0/24 |
| Bridge | vmbr0 |
| Physical interface | nic1 |
| STP | Disabled |
| Forwarding delay | 0 |

Checked the configuration with:

```bash
ip route
ip -br addr
cat /etc/network/interfaces
```

The bridge is basically a virtual switch. Instead of
giving every VM its own physical network interface,
Proxmox connects their virtual interfaces to vmbr0,
which is connected to nic1.

I'm going to use DHCP for the VMs initially. I'll get
into permanent IP assignments and network segmentation
once I have a working fleet.

---

## Stage 2 - Storage

There are three storage pools configured in Proxmox.

| Storage | Backend | Purpose |
|---|---|---|
| local | SSD directory | Proxmox system storage |
| local-lvm | SSD LVM thin pool | Running VMs |
| atlas-bulk | HDD ext4 filesystem | Templates, ISOs, backups |

Initially I was going to keep the templates on the SSD
along with the VMs, but there's no real reason to have
things taking up space on the SSD if they aren't being
used to run anything.

The templates, installation images, backups and Cloud-init
snippets will live on atlas-bulk. The actual VMs will
run from local-lvm.

The trade-off is that cloning a VM from the HDD will
take longer, but once it's cloned to the SSD its disk
performance won't depend on the mechanical drive.

Checked the storage configuration with:

```bash
cat /etc/pve/storage.cfg
pvesm status
findmnt /mnt/pve/atlas-bulk
```

One thing worth noting is the `is_mountpoint 1` setting
on atlas-bulk. If the HDD doesn't mount, Proxmox should
treat that storage as unavailable instead of writing
to the directory underneath the mount point.

Without that safeguard I could end up filling the
system drive without realizing it.

---

## Stage 3 - Planning the Linux fleet

I'm starting with three VMs, two running Ubuntu Server
and one running Fedora Server.

I want to get comfortable managing different Linux
distributions in the same environment instead of
assuming everything I'm responsible for will be running
the same OS.

Ubuntu 24.04 LTS gives me a stable baseline and Fedora
gives me experience with newer Linux packages and a
different package management ecosystem.

| VMID | Hostname | OS |
|---|---|---|
| 100 | atlas-vm01 | Ubuntu Server 24.04 LTS |
| 101 | atlas-vm02 | Ubuntu Server 24.04 LTS |
| 102 | atlas-vm03 | Fedora Server |

The exact Fedora release still needs to be verified.

These are planned VMs, none of them have been created yet.

### Resource allocation

Each VM will initially have:

- 1 CPU socket with 2 cores
- 2048 MiB RAM
- 30 GiB disk
- VirtIO SCSI Single disk controller
- One VirtIO network interface
- QEMU Guest Agent installed and enabled
- Memory ballooning disabled initially

I don't know what every server will eventually be doing
yet so I don't see a reason to give them more resources
than they need right now.

With all three running I'll have allocated 6 vCPUs,
6 GiB of RAM and 90 GiB of virtual disk capacity.

The host has about 15 GiB of usable RAM. Reserving
roughly 2 GiB for Proxmox leaves about 7 GiB of nominal
headroom before additional virtualization overhead.

The SSD thin pool has about 137.1 GiB available, leaving
47.1 GiB of nominal capacity after allocating the
three VM disks.

Since this is thin-provisioned storage, allocating a
30 GiB disk doesn't mean it immediately consumes 30 GiB
of physical storage. I'll need to monitor actual usage
and thin-pool metadata as things grow.

---

## Stage 4 - Planning the templates

Rather than installing Linux from scratch every time
I need a new server, I'm going to build two templates.

| VMID | Template |
|---|---|
| 9000 | tpl-ubuntu-24.04 |
| 9001 | tpl-fedora-VERSION |

I could use prebuilt cloud images and automate a lot
of this from the start, but I want to go through the
manual installation and configuration process first.

The plan is to install each OS, update it, configure
the administrative baseline, install the guest agent,
prepare Cloud-init and convert it into a template.

I'll use full clones for the operational VMs so their
disks don't depend on the original template.

Linked clones are something I want to experiment with
later for temporary environments.

---

## Administrative access

I'll use non-root administrative accounts, sudo and
SSH key authentication across the fleet.

Private keys, passwords and other credentials won't
be committed to GitHub.

---

## Things still to do

- Verify the Fedora release and installation requirements.
- Download and verify both installation ISOs.
- Build the Ubuntu and Fedora templates.
- Verify Cloud-init and unique machine identities.
- Test full cloning from atlas-bulk to local-lvm.
- Verify guest DHCP and SSH connectivity.
- Deploy the initial three VMs.
- Establish a recovery procedure.

Right now the physical infrastructure is verified and
the initial architecture is decided. The fleet itself
hasn't been deployed yet.

The reasoning behind the individual decisions is in
the [decision register](decision-register.md).
