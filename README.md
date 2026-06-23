# AI Email Outreach with Time Zone Logic

An n8n workflow that automates personalized cold outreach to leads from Google Sheets, ensuring emails are only sent during local business hours based on each lead's time zone.

## What it does

- Pulls leads from Google Sheets and filters by status
- Uses OpenAI to infer each lead's time zone from their location
- Checks whether it is currently business hours before sending
- Generates a fully personalized email per lead using GPT-4
- Sends a maximum of 5 emails per run to protect deliverability
- Updates lead status in Google Sheets after each send
- Sends a notification on completion

## How it works

1. Leads are pulled from Google Sheets and filtered by status
2. OpenAI infers the lead's time zone based on their location data
3. A Check Hour node verifies whether it is currently business hours for that lead
4. If outside business hours the workflow waits and retries
5. GPT-4 generates a personalized email using lead industry, pain point, and location
6. Email is sent via Gmail with a maximum of 5 per run
7. Lead status is updated in Google Sheets and a notification is sent

## Stack

- **n8n** -- workflow automation
- **OpenAI GPT-4** -- time zone inference and email personalization
- **Google Sheets** -- lead storage and status tracking
- **Gmail API** -- email delivery

## Usage

Import `email-outreach-workflow.json` into your n8n instance. Configure your OpenAI, Google Sheets, and Gmail credentials before running.

## License

nil

Built by [Ann Chisom Sokwueaku](https://www.linkedin.com/in/ann-chisom-s-172027244)
