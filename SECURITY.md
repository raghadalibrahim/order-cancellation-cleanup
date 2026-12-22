# Security and recovery

- Store credentials in n8n. Restrict access to the cancellation log and workflow editor. The approval reference is checked for presence only.
- Start with disposable resources. The live flag stays enabled until reset. Calendar deletions request no attendee updates, so arrange any required communication separately.
- Calendar uses If-Match. If the event changes, preview again. Trello has no equivalent version check here. Avoid concurrent card edits.
- Inspect each provider after timeouts or partial completion. Never retry solely because an event is missing.
- Restrict execution history and remove real IDs, pinned data, account details and approval references from public exports and screenshots.
