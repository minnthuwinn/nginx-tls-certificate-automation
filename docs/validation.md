# Validation and evidence limits

| Scope | Evidence |
|---|---|
| Namecheap and ZeroSSL API testing and production use | Confirmed by the engineer operating the system |
| Namecheap DNS validation, reissue and one operator-triggered rollout | Recorded console results |
| Three live certificate fingerprint matches | Recorded for the Namecheap rollout only |

The tables below summarize the Namecheap run. Server labels are synthetic. No production output or certificate identifiers are reproduced.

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

- **Execution.** The record covers one operator-triggered run. It does not establish recurring unattended execution.
- **Recovery.** Backups completed. Rollback was never exercised during this run.
- **Availability.** Graceful reloads completed. No continuous traffic measurements establish uninterrupted service.
- **Diagnosis.** The two probe paths behaved differently. The underlying reason for the timeout remains open.

[Back to README](../README.md)
