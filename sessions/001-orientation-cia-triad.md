# Session 1: Orientation, the CIA Triad, and Security Controls

| | |
| --- | --- |
| Date | 2026-11-27 |
| Domain | 1. General Security Concepts |
| Status | Lesson 1.1 assessed; lesson 1.2 check questions issued, answers pending |
| Notes | [notes/01-general-security-concepts.md](../notes/01-general-security-concepts.md) |

## Summary

The repository and tracking documents were established, the target exam was
confirmed as SY0-801, and two concepts were taught: the CIA triad and the
classification of security controls. On the CIA triad, three of four check
questions were answered correctly and one was assessed as partial.

## Record of Events

1. Confirmed the current exam version. CompTIA lists SY0-801 (V8) with a
   tentative launch date of 2026-11-17.
2. A five-question baseline assessment, one question per domain, was issued
   together with three background questions.
3. Before answering, the learner asked to begin on the assumption of no prior
   Security+ knowledge. The baseline assessment was withdrawn. No baseline
   answers were given, so no starting level was measured.
4. Lesson 1.1, the CIA triad, was delivered and four check questions were
   issued.
5. The four check questions were answered and assessed.
6. Lesson 1.2, security control categories and types, was delivered and five
   check questions were issued.
7. Before answering the lesson 1.2 questions, the learner returned to lesson
   1.1 question 4 and gave a fuller answer.

## Withdrawn Baseline Questions

Kept for the record. These will be reused later as review questions once the
relevant domains have been covered.

| # | Domain | Question |
| --- | --- | --- |
| 1 | 1 | Name the three parts of the CIA triad and give one control that protects each. |
| 2 | 2 | An accounts payable clerk receives an email that appears to come from the CFO, asking for an urgent wire transfer to a new vendor. Name the attack as specifically as possible. |
| 3 | 3 | A company runs a public web server and an internal database. Where on the network does each belong, and why? |
| 4 | 4 | What is the difference between a vulnerability scan and a penetration test? |
| 5 | 5 | What do RTO and RPO measure, and how do they differ? |

## Lesson 1.1: The CIA Triad

Answers are recorded as given.

| # | Question | Answer given | Expected | Result |
| --- | --- | --- | --- | --- |
| 1 | Ransomware encrypts a hospital's patient records and staff cannot open them. Which part of the CIA triad is most affected? | Availability | Availability | Correct |
| 2 | An employee forwards a customer list to a personal email account. Which part is affected? | Confidentiality | Confidentiality | Correct |
| 3 | An attacker changes the amount on a pending bank transfer from 100 to 10,000. Which part is affected? | Integrity | Integrity | Correct |
| 4 | In your own words: why is a backup an availability control and not a confidentiality control? | "I would imagine the backup data is subject to the same level of control as the production data, access to backup data can be just as damaging or more so." | A backup exists so that data can be restored and used again after loss or damage, which is availability. It does nothing to restrict who can see the data, and it adds a further copy that must itself be protected. | Partial |

### Assessment

Score: 3 correct, 1 partial, of 4.

Questions 1 to 3 were answered correctly and without hesitation. The
classification method is in place.

Question 4 was assessed as partial. The answer makes a correct and useful
point: a backup holds the same data as production and needs the same
confidentiality protection. It does not state what the question asked for,
which is why a backup counts as an availability control, namely that its
purpose is restoring access to data after loss. The answer addressed the
second half of the question and not the first. Logged as entry 1 in the
[error log](../ERROR_LOG.md).

### Follow-up on Question 4

After the assessment and the correction, the learner expanded on the answer:

> "because it mitigates the risk of data being unavailable. a backup policy /
> process describes the remediation plan in case data becomes suddenly
> unavailable, but does not necessarily govern how the data is secured, which
> is a separate but adjacent lens to view info security through"

This is correct and complete. It states the purpose of a backup
(availability), states what a backup does not do (govern how the data is
secured), and separates the two concerns. It was given after the correct
answer had been shown, so the original result stands as partial and the
error log entry stays open until the concept is answered unaided in a later
session. The follow-up is recorded on the entry.

The answer also distinguishes the backup policy from the backup itself, which
maps onto lesson 1.2: the policy is a managerial control, and restoring from
the backup is a corrective one.

## Lesson 1.2: Security Control Categories and Types

Answered from memory, without reference to the notes. Each answer should give
the category and the type where both are asked for.

| # | Question |
| --- | --- |
| 1 | A fence around a data centre. Category and type? |
| 2 | An analyst reviews last week's logs and finds evidence of an intruder. What type of control is the log review? |
| 3 | A server runs software that can no longer be patched. The company moves it to an isolated network segment. What type of control is the isolation? |
| 4 | An acceptable use policy that every employee must sign. Category and type? |
| 5 | A security guard at the front desk. Give the category, name at least two types the guard provides, and explain each in a sentence. |

### Answers

Pending.

### Assessment

Pending.
