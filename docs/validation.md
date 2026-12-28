# Validation and evidence limits

The tables summarize operator-reported console results. Server labels are synthetic. No production output or certificate identifiers are reproduced.

## Before installation

| Observation | Decision |
|---|---|
| Request, key and certificate consistency checks passed | Proceed with the prepared certificate |
| One target timed out during prechecks | Hold the rollout |
| HTTPS answered on the service address while loopback timed out | Recheck the target path before deployment |

## Completed run

| Target | Backup and install | nginx -t | Graceful reload | Live fingerprint |
|---|---|---|---|---|
| NGINX A | Completed | Passed | Completed | Matched expected |
| NGINX B | Completed | Passed | Completed | Matched expected |
| NGINX C | Completed | Passed | Completed | Matched expected |

The three matches establish which certificate each tested endpoint presented at verification time. The worker returned to idle. Two notification retries were queued, so final message delivery remains unconfirmed.

## Limits of the evidence

- **Scheduling.** One operator-triggered deployment succeeded. Confirming recurrence would require a later scheduler-triggered run covering reissue, validation, installation and live checks on all three servers.
- **Recovery.** Backups completed. Rollback was never exercised during this run.
- **Availability.** Graceful reloads completed. No continuous traffic measurements establish uninterrupted service.
- **Diagnosis.** The two probe paths behaved differently. The underlying reason for the timeout remains open.

[Back to README](../README.md)
