[← Jaafar Suliman](https://github.com/Jaafar0941499966)

# Service handover checklist

A Markdown template for the person taking over a service. Copy it into your team's work tracker and fill in the blanks before the handover. Keep operational details in your organization's approved internal systems.

## 1. Service overview

| Field | Record |
| --- | --- |
| Service | Name and business purpose |
| Users | Teams affected and business hours |
| Ownership | Primary team, backup team and escalation channel |
| Dependencies | Required systems and who maintains each one |
| Maintenance | Approved window and change record |
| Recovery targets | Agreed maximum downtime and acceptable data loss |

## 2. Show that the service works

- [ ] Demonstrate one everyday user task from start to finish.
- [ ] Record the expected result, where to see it and when it was last verified.
- [ ] Identify which alerts require action, where they arrive and who responds.
- [ ] Check that the incoming operator can access the approved runbook and support tools using their own account.

**Example acceptance test** · For a print service, submit a one-page test from a standard user account. Confirm that the job leaves the queue, the correct printer produces one copy and the output is legible. Record the result with the time of the check.

## 3. Review recovery and outstanding work

- [ ] Locate the latest backup report and the most recent successful restore test.
- [ ] Confirm who can authorize a rollback and where the recovery procedure is maintained.
- [ ] Review open incidents, scheduled changes and renewal dates.
- [ ] Assign an owner and due date to every unresolved issue.

| Open item | Impact | Next action | Owner | Due date |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 4. Confirm ownership

The incoming operator should be able to repeat the acceptance test independently and explain when to escalate a failure.

- Outgoing owner and date
- Incoming owner and date
- Decision (accepted, accepted with open items, or pending)
- Link to evidence and next review date
