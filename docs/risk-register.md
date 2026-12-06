# Infrastructure Risks

Started: December 6, 2026

I'm keeping track of things that could cause problems
with the infrastructure, what evidence I have and
what I can do about them.

Some of these are limitations of the hardware I'm
working with and others are things I still need to
investigate.

The risk assessments are my initial judgments,
not calculated probabilities of failure.

---

## RISK-001 - Mechanical drive wear

Status: Open
Assessment: Elevated

The 2 TB HDD has over 55000 operating hours and
more than 1.3 million load cycles.

Both its short and previous extended SMART self-tests
passed and there are no reported pending or
reallocated sectors.

I'm going to continue using it for templates,
installation images and backups, but there's a
real possibility of losing those assets if the
drive eventually fails.

What I need to do:

- Monitor its SMART attributes over time.
- Make sure I can recreate the templates.
- Keep independent copies of anything important.

---

## RISK-002 - SSD reliability

Status: Open
Assessment: Moderate

The SSD has recorded 141 unexpected power losses
and its operating-hour counters don't agree.

The short SMART self-test passed and it isn't
reporting grown bad blocks or uncorrectable errors.

Since this drive will be running the hypervisor
and the operational VMs, losing it would be more
disruptive than losing the mechanical drive.

What I need to do:

- Monitor wear and error counters.
- Investigate the inconsistent SMART telemetry.
- Keep recoverable VM configurations.
- Verify power protection and shutdown procedures.

---

## RISK-003 - Everything runs on one physical server

Status: Known architectural limitation

Even though I'll have three separate VMs, they're
all running on the same physical machine.

If atlas-node02 goes down, the entire initial
fleet goes down with it.

Having multiple VMs isn't the same thing as
having multiple physical failure domains.

I'm not building a highly available cluster
right now. What I do want is to be able to
rebuild the environment if something happens.

What I need to do:

- Document how the infrastructure was built.
- Keep configuration artifacts in Git.
- Develop and test recovery procedures.

---

## RISK-004 - Where the backups live

Status: Open

The VMs will run from the SSD and the backups
will be stored on the HDD, but both drives are
inside the same physical server.

That protects against some individual drive
failures but not every kind of host-level failure.

I haven't decided where independent backups
will live yet.

What I need to do:

- Evaluate the storage resources I already have.
- Establish an independent backup destination.
- Eventually test restoring from those backups.

---

## RISK-005 - CPU microcode

Status: Open
Assessment: Not yet determined

Intel microcode is installed and the processor
has a loaded microcode revision.

I haven't verified whether it's the latest
applicable version.

What I need to do:

- Check the available microcode and firmware updates.
- Understand which issues those updates address.
- Verify the results if I apply an update.

---

## RISK-006 - CPU vulnerabilities

Status: Open

The kernel reports Gather Data Sampling as
vulnerable and residual SMT exposure for L1TF,
MDS and MMIO stale data.

This is particularly relevant when running
virtual machines that share physical CPU resources.

I'm only planning to run controlled lab workloads
on this host. I won't be treating it as a
multi-tenant production environment.

What I need to do:

- Investigate the applicable mitigations.
- Understand the security and performance trade-offs
  of disabling SMT.
- Verify firmware and kernel mitigation options.

No changes to CPU mitigation settings have
been approved or implemented.

---

## How I'll use this document

As I introduce more infrastructure I'll update
this register with new findings.

I want to be able to distinguish a risk I've
identified from one I've actually addressed.

If something breaks I'll document the incident,
figure out the root cause and update this
register where appropriate.
