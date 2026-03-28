---
name: vapi-voice
description: Place outbound phone calls via Vapi.
metadata: {"openclaw":{"emoji":"📞","homepage":"https://vapi.ai/","requires":{"bins":["curl"],"env":["VAPI_TOKEN","VAPI_ASSISTANT_ID","VAPI_FROM_NUMBER_ID"]},"primaryEnv":"VAPI_TOKEN"}}
---

# Vapi Voice Skill

Use this skill to place an outbound call using Vapi.

## Place a call
Tool: exec

curl -sS -X POST "https://api.vapi.ai/call" \
  -H "Authorization: Bearer ${VAPI_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "assistantId": "'"${VAPI_ASSISTANT_ID}"'",
    "phoneNumberId": "'"${VAPI_FROM_NUMBER_ID}"'",
    "customer": { "number": "<TO_E164>" }
  }'
