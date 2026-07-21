# Activating the WhatsApp Bot

The receiptsai WhatsApp bot lets drivers forward receipt photos via WhatsApp and have them automatically parsed, categorized, and stored. To activate it, you need a **Twilio** account with WhatsApp Business API access and three environment variables.

---

## Prerequisites

- A Twilio account ([sign up free](https://www.twilio.com/try-twilio))
- A Twilio phone number **enabled for WhatsApp** (Twilio provides a free sandbox or you can purchase a dedicated number)
- The receiptsai backend deployed or running locally

---

## Step 1 — Get your Twilio credentials

1. Log in to the [Twilio Console](https://console.twilio.com).
2. Copy your **Account SID** from the dashboard (starts with `AC`).
3. Click **"Create API Key"** (or view existing keys under **Account → API Keys & Tokens**). Copy the **Auth Token** — it's shown only once.
4. Navigate to **Messaging → Try it out → Send a WhatsApp Message** to find your WhatsApp-enabled number (e.g. `whatsapp:+14155238886` for the sandbox).

---

## Step 2 — Set the three environment variables

Add the following three variables to your `.env` file (copy from `backend/.env.example` if starting fresh):

```dotenv
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_twilio_auth_token_here
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886
```

> **Important:** For the Twilio sandbox, the WhatsApp number is always `whatsapp:+14155238886`. If you've purchased a dedicated number, use that instead.

---

## Step 3 — Configure the Twilio webhook

1. In the Twilio Console, go to **Messaging → Try it out → Send a WhatsApp Message** (for the sandbox) or **Phone Numbers → Manage → your WhatsApp number** (for a dedicated number).
2. Under **When a message comes in**, set the webhook URL to:

   ```
   https://your-domain.com/webhooks/whatsapp
   ```

   (Replace `your-domain.com` with your actual backend URL, or `http://localhost:8000/webhooks/whatsapp` for local testing.)

3. Set the method to **HTTP POST**.
4. Click **Save**.

---

## Step 4 — Verify it's working

1. Start the receiptsai backend:

   ```bash
   cd backend
   python -m uvicorn app.main:app --reload
   ```

2. From your phone, send a photo of a receipt via WhatsApp to your Twilio WhatsApp number.
3. The bot should reply with a confirmation and the parsed receipt data.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No reply from the bot | Webhook URL is wrong or not reachable. Check that your backend is publicly accessible (use [ngrok](https://ngrok.com) during development). |
| `Twilio API errors` in logs | `TWILIO_ACCOUNT_SID` or `TWILIO_AUTH_TOKEN` is missing or incorrect. Copy them fresh from the Twilio Console. |
| `Invalid 'From' number` | Your Twilio number must be in `whatsapp:+<country><number>` format. Confirm it matches the one in your Twilio Console. |
| No response after sending a photo | The OpenAI API key (`OPENAI_API_KEY`) is also required for receipt parsing. Set it in `.env` if you haven't already. |

---

## Reference

| Variable | Where to find it |
|---|---|
| `TWILIO_ACCOUNT_SID` | Twilio Console dashboard — starts with `AC` |
| `TWILIO_AUTH_TOKEN` | Twilio Console → Account → API Keys & Tokens |
| `TWILIO_WHATSAPP_NUMBER` | Twilio Console → Messaging → WhatsApp sender — format `whatsapp:+<number>` |
