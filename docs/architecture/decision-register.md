# Architecture Decisions

December 6, 2026

I'm keeping track of the decisions I make throughout
this project so I can look back at why I did something,
especially when I eventually change it.

Everything below has been decided for the initial
deployment. That doesn't mean it's been implemented yet.

---

## ADR-001 - Why three VMs

I'm starting with two Ubuntu servers and one Fedora
server. Three gives me enough machines to start learning
fleet management without using up all the resources
on the physical host.

I can always add more once there's a reason to.

Status: Approved

## ADR-002 - Why Ubuntu and Fedora

Ubuntu Server 24.04 LTS gives me a stable environment
to work with. Fedora Server gives me experience with
newer packages, DNF and the RPM ecosystem.

I don't want all my Linux experience to be limited
to one distribution.

I'll verify the latest supported stable Fedora release
before downloading the ISO.

Status: Approved

## ADR-003 - Naming things

- Physical servers: atlas-nodeXX
- Virtual machines: atlas-vmXX
- Templates: tpl-DISTRIBUTION-VERSION

I want to be able to tell what kind of machine I'm
connected to just by looking at its hostname.

This should also make things easier once I start
building inventories and automating server management.

Status: Approved

## ADR-004 - VM IDs

Operational VMs will start at 100 and templates
will start at 9000.

Keeping the IDs separate makes it easier to distinguish
running infrastructure from the images used to create it.

Status: Approved

## ADR-005 - How much hardware to give each VM

Settled on 2 vCPU, 2 GiB RAM and a 30 GiB disk.

I'm leaving memory ballooning disabled initially so
I have a consistent baseline when looking at memory
usage and troubleshooting performance.

The VMs will use VirtIO networking, VirtIO SCSI Single
for storage and the QEMU Guest Agent.

I want to get into the habit of allocating resources
based on what a workload actually needs instead of
giving everything as much CPU and RAM as possible.

Status: Approved

## ADR-006 - SSD vs HDD storage

Originally considered keeping the templates on the
SSD along with the running VMs.

Decided against it. Templates aren't doing any work
once they've been created and the same goes for ISOs
and backups when they aren't being accessed.

Running VMs will use local-lvm on the SSD.
Everything that doesn't need to be operational will
use atlas-bulk on the HDD.

This gives me more room to work with on the SSD.

Status: Approved

## ADR-007 - Building templates manually

I could start with cloud images and skip most of the
installation process, but part of the reason I'm doing
this project is to understand what I'm automating.

I'll install both distributions manually, configure
them, prepare Cloud-init and turn them into templates.

Later I can compare this process with automated
provisioning.

Status: Approved

## ADR-008 - Initial networking

I'll connect the VMs to the existing vmbr0 bridge
and use DHCP initially.

There are a lot of things I want to do with networking
but I don't need to implement all of them just to
get three Linux servers running.

Permanent addressing and segmentation can come later.

Status: Approved

## ADR-009 - Full clones vs linked clones

A linked clone depends on the original template disk
and stores its own changes separately.

A full clone gets its own independent copy of the disk.

Since the templates will be on the mechanical drive,
I don't want the operational VMs depending on that
drive every time they need to read something.

Full clones will be the standard for persistent VMs.

I'll experiment with linked clones later for temporary
test environments, assuming the storage supports them.

Status: Approved

## ADR-010 - Administrative access

I'll use non-root administrative accounts, sudo
and SSH key-based authentication.

I want the same basic administrative approach across
the fleet regardless of which Linux distribution
a server is running.

Status: Approved

## ADR-011 - What each server will do

I'm not assigning permanent roles to the VMs yet.

Once I start introducing monitoring, automation and
other workloads I'll have a better idea of what each
server needs to do and what resources it needs.

For now they're general-purpose Linux servers.

Status: Approved
