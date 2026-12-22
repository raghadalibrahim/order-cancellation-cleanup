# Order Cancellation Cleanup

When a customer cancels an order, the appointment, reminder and fulfillment card may still be active. This manual n8n workflow checks all three against a Google Sheets cancellation record and reports what can be stopped.

![Order Cancellation Cleanup Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable workflow uses English node names, sheet headers and messages.

## Preview first

The workflow ships inactive with **applyCancellation set to false**. Preview reads the connected services without changing them. In live mode, each eligible target is processed independently. A failed check on one target does not prevent changes to the others.

## Prepare a test order

Create a **Cancelled Orders** tab in Google Sheets. Paste the following tab-separated sample into A1 and replace the example IDs with test resource IDs.

~~~tsv
Order ID	Order Status	Cancellation Approval Reference	Appointment Calendar	Appointment Event ID	Reminder Calendar	Reminder Event ID	Trello Board ID	Trello Card ID
REQ-42	Confirmed Cancelled	APR-42	primary	evt123	primary	evt456	aaaaaaaaaaaaaaaaaaaaaaaa	bbbbbbbbbbbbbbbbbbbbbbbb
~~~

Use exactly one row per order. Enter the status exactly as shown and verify the approval reference independently. Use two distinct, ordinary, non-recurring events organized by the connected account. The reminder must be its own event. Use full 24-character hexadecimal Trello IDs.

Add the following line to both event descriptions and the card description, replacing REQ-42 with the order ID.

~~~text
order-id: REQ-42
~~~

## Connect and run

1. Import workflow.json into n8n. Open **Cancellation Settings** and set orderId and spreadsheetId. Adjust sheetName if needed.
2. Connect Google Sheets OAuth to **Read Cancellation Log**, Google Calendar OAuth to both Calendar requests and Trello credentials to both Trello requests.
3. Run manually with applyCancellation set to false. Inspect all three target IDs and messages in **Cancellation Report**.
4. To test a mismatch, remove the marker from the test card and preview again. Expect target_mismatch and a needs_review report. Restore the marker.
5. Only after verifying approval and every target, set applyCancellation to true and run once. This deletes eligible events with sendUpdates=none and archives the matching card. Save the report and immediately reset the flag to false.

## Interpret the report

| State | Meaning |
| --- | --- |
| preview | Eligible targets were checked without writes. Some may already be stopped. |
| all_stopped | Each target was confirmed stopped or already inactive. |
| needs_review | Inspect each action before retrying. Some changes may already have succeeded. |

A missing event after deletion does not prove which order it belonged to. Compare previous reports with provider records. There is no automatic rollback.
