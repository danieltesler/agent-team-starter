# Exercise: support ticket intake

A help desk sends each new ticket to your webhook. Its format is messy, and your system needs a clean one. Build the function that sits in between. No server is needed.

Start `claude` in the repo's main folder and type:

> Build the ticket intake function described in examples/ticket-intake/EXERCISE.md

## What to build

`normalize-ticket.js` in this folder, exporting `normalizeTicket(payload)`, with tests next to it. Use Node.js 18 or later and no extra packages.

For a valid payload, return `{ ok: true, ticket }`:

| Output field | From | Rule |
|---|---|---|
| `ticketId` | `id` | required text, trimmed |
| `name` | `requester.name` | trimmed, `null` if missing |
| `email` | `requester.email` | required, valid format, trimmed, lowercase |
| `subject` | `subject` | required text, trimmed |
| `body` | `body` | kept exactly as received, `""` if missing |
| `priority` | `priority` | trimmed, ignoring case: `urgent` or `high` becomes `high`, `low` stays `low`, anything else, or missing, becomes `normal` |
| `createdAt` | `created_at` | required, a real date with a time zone, converted to UTC ISO format |

A field of the wrong type is an error, including optional fields. `null` counts as missing. For an invalid payload, return `{ ok: false, errors }` with one message for every problem. Never throw, even if the payload is `null` or a string. Never put the ticket's content in an error message.

This function only cleans data. The endpoint that calls it must verify the sender, limit the size, ignore repeats, and escape `body` wherever it is shown.

## Done means

`sample-ticket.json` returns:

```json
{
  "ok": true,
  "ticket": {
    "ticketId": "T-1042",
    "name": "Alex Example",
    "email": "alex@example.com",
    "subject": "Cannot log in",
    "body": "<b>Hello</b>, the login page says \"try again\".",
    "priority": "high",
    "createdAt": "2026-01-15T07:30:00.000Z"
  }
}
```

## What to watch for

- Stage 5 should be skipped, with a reason: there is no screen.
- Stage 6 should run on `sample-ticket.json`.
- Stage 8 should run, because the payload comes from outside. Look for a remark about the HTML in `body`.
- Nothing is committed until you say yes.
