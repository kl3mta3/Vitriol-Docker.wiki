# Notification channel: Generic webhook

The escape hatch for any HTTP endpoint that isn't on the catalog. POSTs an arbitrary JSON or text body to a URL of your choice, with custom headers, custom method, and `{message}` substitution.

Use this for:

- Self-built notification routers
- Internal alerting tools (PagerDuty, Opsgenie, etc.) that aren't first-class kinds yet
- Anything that accepts a webhook but isn't Discord / Slack / ntfy / Gotify

## Add the channel in Vitriol

**Server settings → Notification webhooks → + Add channel → Generic webhook card**.

<!-- SCREENSHOT: The Add Generic webhook dialog showing all the fields: URL, Method, Headers, Body template, Bearer token. -->

Fields:

| Field | Value | Example |
|---|---|---|
| **Channel name** | Memorable label | `PagerDuty integration` |
| **URL** | Full endpoint URL | `https://hooks.example.com/notify` |
| **Method** | `POST` / `PUT` / `PATCH` | `POST` |
| **Headers** | JSON object of extra request headers | `{"X-Source": "vitriol", "X-Severity": "info"}` |
| **Body template** | The request body, with `{message}` substituted by the notification text | `{"text": "{message}", "channel": "#alerts"}` |
| **Bearer token** | (Optional) added as `Authorization: Bearer <token>` automatically | `your-api-token` |

The `Content-Type` header is set automatically:
- `application/json` if the body starts with `{` or `[`
- `text/plain` otherwise

You can override it by setting `Content-Type` explicitly in the **Headers** field.

## Examples

### Slack-compatible endpoint

Some tools accept Slack's webhook format. Configure as:

```
URL:           https://my-tool/notify/slack-compat
Method:        POST
Headers:       {}
Body template: {"text": "{message}"}
```

### A custom internal router

If you have a service that takes a JSON payload with extra metadata:

```
URL:           https://hooks.internal/vitriol
Method:        POST
Headers:       {"X-Source": "vitriol", "X-Severity": "info"}
Body template: {"event": "admin_notification", "summary": "{message}", "timestamp": "auto"}
Bearer token:  <internal API token>
```

The Authorization header is added automatically when you set the Bearer token.

### Apprise gateway

[Apprise](https://github.com/caronc/apprise) routes one notification to dozens of services. Run Apprise as a sidecar, then:

```
URL:           http://apprise:8000/notify/vitriol
Method:        POST
Headers:       {"Content-Type": "application/json"}
Body template: {"body": "{message}", "title": "Vitriol", "tag": "all"}
```

Apprise then fans out to every service tagged `all` in its config.

### Plain-text endpoint

Some endpoints accept just the message as the body, no JSON:

```
URL:           https://my-tool/notify
Method:        POST
Headers:       {}
Body template: {message}
```

Body template `{message}` (literal, no quotes) → Vitriol sends the notification text as the raw POST body. `Content-Type: text/plain` set automatically.

## Testing

Edit → Test. Vitriol fires one POST with the message text "Vitriol — test notification." substituted into `{message}`.

The test fails if:
- HTTP status >= 400 → message shows `(HTTPStatusError): <full response status + body>`
- Network error → message shows `(ConnectError) / (TimeoutError) / etc.`

<!-- SCREENSHOT: A failed test showing the full error message with HTTP status and response body. -->

## Headers JSON validation

The **Headers** field is parsed as JSON on every send. If it's malformed, the send fails with a parse error in the channel's `last_test_error`. Common gotchas:

- Trailing commas: `{"a": "b",}` is invalid JSON. Remove the trailing comma.
- Single quotes: `{'a': 'b'}` is invalid. Use double quotes.
- Missing braces: just `"a": "b"` won't parse. Wrap in `{...}`.

Leave the field blank for no custom headers (the Authorization header from the Bearer token still applies if set).

## Template substitution

Only `{message}` is replaced. Future versions may add `{user}`, `{event}`, etc. — for now, the notification text is monolithic.

If your endpoint needs the message escaped (e.g. inside a JSON string with quotes), Vitriol does NOT auto-escape. Use a Body template like:

```json
{"text": "{message}"}
```

Vitriol's notification text doesn't contain characters that break JSON in practice (no embedded `"` or `\` from current triggers), but if you're worried, sanitize on the receiving side.

## Next

→ **[Script](Notify-Script.md)** — for anything HTTP can't do
