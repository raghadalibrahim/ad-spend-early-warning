# Security and recovery

- Use read-only credentials for advertising and CRM data. Restrict webhook access to the intended team.
- Store credentials in n8n. Remove private URLs, client identifiers and pinned records before sharing exports.
- Limit access to execution history and audit rows containing lead IDs and campaign metrics.
- Use the alert key for destination-side deduplication. Concurrent runs and retries can otherwise send duplicates.
- Inspect the destination before retrying an uncertain delivery. A logged key can suppress additional notifications that day.
