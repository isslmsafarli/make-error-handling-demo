# Make.com Error Handling Demo

This repo contains a Make.com scenario blueprint for the three failure patterns clients commonly need fixed: webhook reliability, error handling, and duplicate prevention.

## Files

- `blueprint.json` - Importable Make.com scenario blueprint.
- `sample-payload.json` - Sample webhook POST body.
- `PORTFOLIO.md` - Short portfolio write-up.

## Google Sheets Setup

Create one Google Sheet with two tabs:

Main tab name: `Main`

| Email | Name | Plan | Amount | Last Updated | Status |
| --- | --- | --- | --- | --- | --- |

Error log tab name: `Error Log`

| Timestamp | Error Message | Raw Payload |
| --- | --- | --- |

## Import the Blueprint

1. Log in to Make.com.
2. Create a new scenario.
3. Open the three-dot menu in the scenario builder.
4. Choose **Import blueprint**.
5. Select `blueprint.json`.
6. For the Custom Webhook module, create or select a webhook and save the generated URL.
7. For every Google Sheets module, connect your Google account and select the spreadsheet created above.
8. Confirm the sheet tabs:
   - Main sheet modules use `Main`.
   - Error log modules use `Error Log`.
9. Confirm the Main sheet columns map as:
   - A: Email
   - B: Name
   - C: Plan
   - D: Amount
   - E: Last Updated
   - F: Status
10. Confirm the Error Log sheet columns map as:
   - A: Timestamp
   - B: Error Message
   - C: Raw Payload
11. Save and turn on the scenario.

## Run a Test Payload

Replace `YOUR_WEBHOOK_URL` with the webhook URL from Make:

```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  --data @sample-payload.json
```

Expected success response:

```json
{
  "ok": true,
  "message": "Submission processed",
  "action": "created",
  "email": "alex.carter@example.com"
}
```

Run the same payload twice. The second run should update the existing `alex.carter@example.com` row instead of creating a duplicate.

## Error Handling Test

To test the error path, temporarily disconnect the Google Sheets connection or point one module at a missing sheet tab. The scenario should write a row to `Error Log` and return a `500` JSON response instead of failing silently.
