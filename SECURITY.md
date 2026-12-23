# Security policy for QueryPilot

## Reporting

Use the repository Security tab to report privately if private vulnerability reporting is enabled. Otherwise request a private contact channel from the maintainer without disclosing details. Do not post sensitive reports in public issues.

Include the affected commit, expected and actual behavior, impact and a minimal synthetic example. Remove secrets and personal information. Revoke exposed credentials immediately.

## Deployment boundaries

Use a disposable sample database. Enforce read-only database access and resource limits before permitting untrusted queries. Keep SQL results, schema details and session identifiers out of reports. Model requests may include database content.

Review changes against the current main branch. No guaranteed response time or maintenance period is offered.
