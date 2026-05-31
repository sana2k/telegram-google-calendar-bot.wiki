# Security & Privacy

This bot handles OAuth tokens and API keys. Treat them like passwords.

## Never commit these

`config.php`, `credentials.json`, and `token.json` must never reach the repo. The `.gitignore` covers them:

```gitignore
config.php
credentials.json
token.json
*.log
last_update.json
/vendor/
```

Verify nothing sensitive is tracked:

```bash
git ls-files | grep -Ei 'config\.php|credentials|token|\.log$'
```

That should print **nothing**. If `config.php` shows up:

```bash
git rm --cached config.php
git commit -m "Stop tracking config.php"
```

If you ever pushed real keys, **rotate them immediately** — OpenAI key, Telegram token, and Google client secret — because a leaked key stays leaked even after you remove the file.

## Secrets live outside the web root

`credentials.json`, `token.json`, audio, and state are stored in `SECRETS_DIR` (e.g. `/var/www/secrets/calendar-bot`), which sits **beside or above** your document root — not inside it. That makes them unreachable over HTTP.

Verify a secret can't be downloaded:

```bash
curl -I https://yourdomain.com/path/to/credentials.json   # expect 404
```

Permissions: the directory is `700` and files `600`, owned by the web user (`www-data`), so only the web server and root can read them.

## Single-user lock

Every request is checked against `OWNER_CHAT_ID`. Anyone else who finds the bot just gets "Unauthorized user." There is no multi-user mode by design.

## HTTPS only

Telegram requires a valid TLS certificate to attach a webhook, and HTTPS protects message content in transit. Plain HTTP won't work.

## What data is processed

- **Audio** voice notes are sent to OpenAI for transcription, then **deleted** from the server immediately.
- **Transcribed text** and your upcoming event summaries are sent to [OpenAI](https://openai.com/policies) to parse intent.
- **Events** are read from and written to your Google Calendar.

Review the [OpenAI](https://openai.com/policies) and [[Google API](https://developers.google.com/terms)](https://developers.google.com/terms) terms for how those providers handle data. Nothing is stored long-term by the bot beyond your calendar itself and short-lived flow state.

## Optional hardening

Set a Telegram webhook `secret_token` and verify the `X-Telegram-Bot-Api-Secret-Token` header at the top of `telegram_webhook.php` to reject forged requests:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=<URL>&secret_token=<RANDOM_STRING>"
```

```php
if (($_SERVER['HTTP_X_TELEGRAM_BOT_API_SECRET_TOKEN'] ?? '') !== 'RANDOM_STRING') {
    http_response_code(403); exit;
}
```