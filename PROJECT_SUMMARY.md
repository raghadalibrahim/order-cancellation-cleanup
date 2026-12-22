# Project summary

A cancelled order can leave a calendar appointment, a separate reminder and a Trello task in circulation. This workflow gives the operator a single review step for those three resources.

## Decision flow

- Read columns A through I and require a unique order, a confirmed cancellation status and an approval reference.
- Validate the resource IDs and check each description for an exact order marker. Check the Trello board and Calendar organizer as well.
- Preview by default. In live mode, use the event version for conditional deletion and archive the card by setting closed to true.
- Combine the three action results into one report with the order ID, approval reference, target IDs and messages.

## Scope

The workflow does not issue refunds, update the source sheet or send customer notifications. The operator handles exceptions and any required communication.
