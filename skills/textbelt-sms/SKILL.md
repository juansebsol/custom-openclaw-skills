---
name: textbelt-sms
description: Send SMS via Textbelt (send text, check status, check quota).
metadata: {"openclaw":{"emoji":"📲","homepage":"https://textbelt.com/","requires":{"bins":["curl"],"env":["TEXTBELT_KEY"]},"primaryEnv":"TEXTBELT_KEY"}}
---

# Textbelt SMS (OpenClaw Skill)

Use this skill when the user asks to **send an SMS** (or check delivery/quota) using Textbelt.

## Required env
- `TEXTBELT_KEY` (Textbelt API key). For a one-off free test you can use `textbelt` as the key, but for real use you should set your paid key.
- Optional: `TEXTBELT_DEFAULT_PHONE` (fallback recipient phone in E.164, e.g. +14155552671)

## Safety / guardrails
- NEVER print or echo `TEXTBELT_KEY`.
- Confirm the **destination phone number** and **message** if either is ambiguous.
- Rate limit: do not send faster than ~1 SMS/second. (If multiple messages are requested, send sequentially.) 

## 1) Send an SMS
If the user provides `phone` and `message`, send with:

Tool: `exec`
Command:
curl -sS -X POST "https://textbelt.com/text" \
  --data-urlencode "phone=<PHONE>" \
  --data-urlencode "message=<MESSAGE>" \
  --data-urlencode "key=${TEXTBELT_KEY}"

Interpret response JSON:
- If `success: true`, report success and return `textId` + `quotaRemaining` if present.
- If `success: false`, show the `error` field (if present) and suggest checking key/quota/phone formatting.

If phone is missing, use `${TEXTBELT_DEFAULT_PHONE}` if set; otherwise ask the user for the number.
If message is missing, ask the user for the message.

## 2) Check delivery status (optional)
If the user gives a `textId`, run:

Tool: `exec`
Command:
curl -sS "https://textbelt.com/status/<TEXT_ID>"

Return the `status` field (e.g., DELIVERED / SENT / SENDING / FAILED / UNKNOWN).

## 3) Check quota (optional)
Run:

Tool: `exec`
Command:
curl -sS "https://textbelt.com/quota/${TEXTBELT_KEY}"

Return `quotaRemaining` (and `success`).