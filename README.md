# WhatsApp Business Webhook — Professional V1

A minimal production-ready Flask webhook for WhatsApp Business/Meta webhooks.

## Belmo configuration

Create the service as **API**.

- Repository root: leave empty
- Build Command: `pip install -r requirements.txt`
- Start Command: leave empty if Belmo auto-detects Flask
- Health Check Path: `/health`

Belmo can detect Flask from `requirements.txt` and the `app` object in `app.py`.

## Environment variables

Set these in Belmo → Environment:

- `VERIFY_TOKEN` — the webhook verification token you choose in Meta
- `WHATSAPP_TOKEN` — your Meta/WhatsApp access token
- `PHONE_NUMBER_ID` — your WhatsApp Business phone number ID

Do not place real tokens in GitHub.

## Endpoints

- `GET /` — service status
- `GET /health` — health check
- `GET /webhook` — Meta verification
- `POST /webhook` — WhatsApp event receiver

## Important

This V1 receives and acknowledges webhook events. Sending WhatsApp messages is intentionally not enabled until the Meta credentials are configured.
