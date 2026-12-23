[Jaafar Suliman](https://github.com/LinuxSentra) / IT operations

# Service acceptance guide

When a service changes hands, the incoming engineer needs to know what a working service looks like, how to spot a failure and who can restore it. Use this guide with the [handover checklist](./templates/service-handover.md).

## Define the test

Choose a task a user performs regularly. Write down the expected result before you run it. Use a designated test account with ordinary permissions and synthetic data.

| Service | Test | Evidence to retain internally |
| --- | --- | --- |
| Printing | Send a single test page to the intended printer. | Correct printer, one legible copy, completed queue entry |
| Application access | Sign in with the test account and open an assigned workspace. | Expected role and workspace, timestamp, any error reference |
| Backup and recovery | Restore a non-sensitive sample into a separate test folder. | Recovery point, elapsed time, file contents verified |
| Monitoring | Trigger an approved test notification through the monitoring tool. | Arrival time, receiving team, acknowledgement |

## Record a decision

- **Accepted** — The incoming engineer repeated the test, confirmed access to the runbook and knows who owns recovery.
- **Accepted with follow-up** — The core task works. Each outstanding item has a named owner, due date and an agreed impact.
- **Pending** — A required task failed, recovery could not be demonstrated or responsibility remains unclear. Document the blocker and arrange a retest.

## Example handover note

> The test job left the print queue, but no page arrived at the expected printer. Handover remains pending. The support team will check the queue assignment and repeat the test with the incoming engineer.

Keep real incident details, contact information and operational records in your internal ticketing system.
