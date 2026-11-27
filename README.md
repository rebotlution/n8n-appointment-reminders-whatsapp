# n8n appointment reminders over WhatsApp

An n8n workflow that sends a WhatsApp reminder the day before each appointment in a Google Calendar. No LLM involved.

Every day at a set hour it reads tomorrow's events, finds the client's phone number in the event, sends an approved WhatsApp template message, and logs the result in Google Sheets. Events without a usable phone number are collected into one summary email to your team.

## Flow

```
Daily Trigger
  -> Workflow Config
  -> Get Tomorrow Events (Google Calendar)
  -> Extract Phone
  -> Normalize Phone
  -> Has Valid Phone?
       yes -> Send WhatsApp Reminder -> Log Reminder (Google Sheets)
       no  -> Collect Events Without Phone -> Send Summary Email
```

## Requirements

- n8n (self-hosted or cloud).
- A Meta app with WhatsApp Business Cloud API access, a phone number ID and an access token.
- An approved WhatsApp message template with a body of three variables, in this order: name, date, time. Example body: `Hi {{1}}, this is a reminder of your appointment on {{2}} at {{3}}.`
- Google credentials in n8n (OAuth2) for Calendar and Sheets.
- SMTP credentials for the summary email. You can replace that node with Slack or any other notification node.

## Setup

1. Import `workflow.json` in n8n (Workflows, Import from file).
2. Create the credentials and assign them to the Google Calendar, WhatsApp Business Cloud, Google Sheets and Send Email nodes.
3. In **Daily Trigger**, set the hour you want the reminders to go out. The default is 09:00.
4. In **Workflow Config**, set:
   - `defaultCountryCode`: digits only, no `+` (for example `34` for Spain). Applied to numbers written without a prefix.
   - `templateName` and `templateLanguage`: the name and language code of your approved template.
   - `summaryFromEmail` and `summaryToEmail`: sender and recipient of the summary email.
5. In **Get Tomorrow Events**, replace `YOUR_CALENDAR_ID` with the calendar to read.
6. In **Send WhatsApp Reminder**, replace `YOUR_PHONE_NUMBER_ID` with your WhatsApp sender phone number ID.
7. In **Log Reminder**, replace `YOUR_SPREADSHEET_ID` and pick the sheet. The workflow expects a tab named `Reminders`.
8. Run the workflow manually once with a test event before activating it.

## Phone number in the event

Add a line to the event description in this form:

```
Phone: +34 600 000 000
```

`Tel:` and `WhatsApp:` also work. Spaces, dots, dashes and parentheses are removed.

- `+34 600 000 000` and `0034 600 000 000` become `+34600000000`.
- `600 000 000` gets the default country code: `+34600000000`.
- A number is valid if the result is `+` followed by 8 to 15 digits.

The client name sent in the template is the event title, so use the client name as the title. To change that, edit the `clientName` field in **Extract Phone**.

## Time zone

The workflow time zone is set to `Europe/Madrid` in the workflow settings. Change it to yours. "Tomorrow" and the formatted date and time (`dd/MM/yyyy` and `HH:mm`) are computed in that zone.

## Google Sheet columns

Create a tab named `Reminders` with this header row:

| Date | Event | Phone | Status |
|------|-------|-------|--------|

- `Date`: date of the appointment.
- `Event`: event title.
- `Phone`: normalized number.
- `Status`: `sent` or `failed`. The WhatsApp node continues on error so failures are logged too.

## Known limitations

- WhatsApp only allows business-initiated messages outside a 24-hour window with an approved template. The template must exist and be approved before the workflow can send anything.
- The client must have opted in to receive WhatsApp messages from your business. Collecting that consent is up to you.
- One reminder per event. There is no second reminder and no check for earlier sends, so running the workflow twice on the same day sends twice.
- All-day events are processed too, and the time shows as 00:00.
- Only the first phone number found in the description is used.
- A `failed` status means the API call returned an error. Delivery status is not tracked.

## Node versions

Built against the node versions listed below.

| Node | Type | typeVersion |
|------|------|-------------|
| Daily Trigger | Schedule Trigger | 1.4 |
| Workflow Config | Edit Fields (Set) | 3.5 |
| Get Tomorrow Events | Google Calendar | 1.3 |
| Extract Phone | Edit Fields (Set) | 3.5 |
| Normalize Phone | Edit Fields (Set) | 3.5 |
| Has Valid Phone | If | 2.4 |
| Send WhatsApp Reminder | WhatsApp Business Cloud | 1.1 |
| Log Reminder | Google Sheets | 4.7 |
| Collect Events Without Phone | Aggregate | 1 |
| Send Summary Email | Send Email | 2.1 |

## License

MIT. See `LICENSE`.

## About

Built and maintained by [Rebotlution](https://rebotlution.com), an AI agency in Barcelona that builds custom AI agents and process automation.

Contact: info@rebotlution.com
