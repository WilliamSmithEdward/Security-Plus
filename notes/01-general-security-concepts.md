# Domain 1: General Security Concepts

Lesson notes for exam domain 1 (16% of the exam). Sections are added as they
are taught. Explanations are original; sources are listed in
[RESOURCES.md](../RESOURCES.md).

## 1.1 The CIA Triad

Taught in [session 1](../sessions/001-orientation-cia-triad.md).

Information security has three goals. Nearly every other topic on the exam is
a way of achieving one of them, or a way an attacker defeats one of them.

| Goal | Meaning | What a failure looks like | Typical controls |
| --- | --- | --- | --- |
| Confidentiality | Only authorised people can see the information. | A customer database is stolen; someone reads another person's email. | Encryption, access controls, multifactor authentication |
| Integrity | The information is accurate and has not been changed without authorisation. | A payment amount is altered in transit; a file is silently modified. | Hashing, digital signatures, permissions, change logging |
| Availability | The information and systems can be used when they are needed. | A website is knocked offline; ransomware locks files. | Backups, redundancy, failover, patching |

### Working definitions

- A **control** is any safeguard that reduces risk: a technology, a
  procedure, or a physical measure.
- **Authorised** means permitted by the owner of the information. The triad
  is about who is allowed to do what, so the same action can be acceptable
  for one person and a breach for another.

### How the exam uses it

Questions describe an incident and ask which goal is most affected, or
describe a goal and ask which control supports it. The method is the same
each time:

1. Was something **seen** by someone who should not have seen it?
   Confidentiality.
2. Was something **changed** by someone who should not have changed it?
   Integrity.
3. Was something **unusable** when it was needed? Availability.

One incident can affect more than one goal. When the question asks for the
one most affected, choose the goal the described harm falls on directly.

### Common confusion

Encryption protects confidentiality. Hashing protects integrity. Both involve
mathematics applied to data, and they are frequently mixed up. Encryption
hides the content and can be reversed with a key. Hashing produces a
fingerprint of the content that reveals whether it changed, and cannot be
reversed. Both are covered in detail later in this domain.

A backup supports availability, because its purpose is to restore data that
was lost or damaged. It does nothing for confidentiality. It creates another
copy of the data, and that copy needs its own confidentiality controls, such
as encryption and restricted access.

## 1.2 Security Control Categories and Types

Taught in [session 1](../sessions/001-orientation-cia-triad.md).

Every control is classified on two independent axes. The category describes
how the control is implemented. The type describes what the control does.

### Categories: how it is implemented

| Category | Implemented by | Examples |
| --- | --- | --- |
| Technical | Hardware or software | Firewall, encryption, antivirus, login system |
| Managerial | Management decisions and documents | Security policy, risk assessment, vendor review |
| Operational | People carrying out day-to-day procedures | Security guard, awareness training, log review by staff |
| Physical | Something tangible that restricts physical access | Fence, lock, badge reader, camera |

### Types: what it does

| Type | Purpose | Examples |
| --- | --- | --- |
| Preventive | Stops an incident from happening | Door lock, firewall rule |
| Deterrent | Discourages an attempt without blocking it | Warning sign, visible camera |
| Detective | Identifies an incident during or after the fact | Intrusion detection system, log review, motion sensor |
| Corrective | Repairs the damage after an incident | Restoring from backup, applying a patch after a breach |
| Compensating | Substitutes for a primary control that cannot be used | Isolating a system that cannot be patched |
| Directive | Instructs people how to behave | Policy, "authorised personnel only" sign |

### Applying both axes

A control has one category and may have more than one type. A door lock is
physical and preventive. A visible camera is physical, and is both a
deterrent (people see it) and detective (it records what happened).

The distinction between preventive and deterrent is tested often. A
preventive control makes the action impossible or much harder. A deterrent
leaves the action possible and changes the person's willingness to try.

Restoring from a backup is a corrective control, which connects this lesson
to the previous one: corrective controls are how availability is recovered
after it has been lost.
