# Troubleshooting

Common failures and their fixes. If `DEBUG_LOG` is `true`, the raw Telegram update is written to `SECRETS_DIR/last_update.json`, which helps when diagnosing.

## The bot doesn't respond at all

- **Check the webhook is attached:**
  ```bash
  curl "https://api.telegram.org/bot<TOKEN>/getWebhookInfo"
  ```
  `url` should be set and `last_error_message` empty. A TLS or `404` error here means the URL is wrong or your certificate is invalid.
- **Are you the owner?** Only `OWNER_CHAT_ID` is allowed. Anyone else gets "Unauthorized user." Confirm the ID matches yours.
- **Server reachable over HTTPS?** Telegram requires a valid certificate.

## "Please tap a button above…" but nothing is clickable

A guided flow got stuck waiting for a button. **Type** `/cancel` (don't say it as a voice note — it must match exactly) to clear the state, then carry on. State also auto-expires after 10 minutes.

## "❌ Couldn't understand that"

The parser couldn't extract an action. Usually a vague or badly transcribed message. Rephrase with a clear day and (for new events) a time. For voice, check the **📝 Heard:** echo — if a word was misheard, repeat it.

## "🤔 I couldn't match that to an event"

For update/delete, the bot couldn't find the event you meant. Anchor to the **day** it's on; if two events share a day, add the **time** ("the Tuesday 3pm meeting"). The reply names any event it did find on that day to help you correct.

## "❌ Couldn't create it" / Google 400

Almost always a malformed date/time. The parser validates before calling Google, so this is rare now — if it happens, the message includes Google's error. Re-send with an explicit date and time.

## "Google token expired. Please reconnect."

The stored token couldn't be refreshed. Re-authorize:

1. Delete the old token: `sudo rm /var/www/secrets/calendar-bot/token.json`
2. Visit `https://yourdomain.com/path/to/google_oauth.php` again and grant access.

If it recurs, the refresh token may be missing — make sure the consent screen lists you as a Test user and that `google_oauth.php` requests offline access (it does by default).

## Google authorization fails with `access_denied`

Your consent screen is in **Testing** mode and your account isn't a Test user. Add your Google account under **OAuth consent screen → Test users**, or publish the app.

## Google rejects the redirect

`redirect_uri_mismatch` means `GOOGLE_REDIRECT_URI` doesn't match what's registered in Google Cloud. They must be identical — scheme, domain, path, and trailing slash.

## Permission errors reading credentials/token

The web user can't read the secrets. Re-apply ownership and permissions:

```bash
sudo chown -R www-data:www-data /var/www/secrets/calendar-bot
sudo chmod 700 /var/www/secrets/calendar-bot
sudo chmod 600 /var/www/secrets/calendar-bot/*.json
```

(Note: globbing `*.json` with `sudo` can fail if your login user can't read the `700` directory — run it via `sudo sh -c '...'` or name the files explicitly.)

## Duplicate events from one message

Telegram retried a slow webhook. The bot acknowledges instantly with `fastcgi_finish_request()` to prevent this — but that only works under **PHP-FPM**. Check:

```bash
php -i | grep -i fpm
```

If you're on mod_php, either switch to PHP-FPM or accept that very slow requests may occasionally double up.

## Audio files piling up in `SECRETS_DIR/audio`

They should auto-delete after transcription. If they accumulate, transcription is likely erroring before the cleanup line — check that `OPENAI_API_KEY` is valid and has credit.

## Recurring event didn't repeat / landed wrong

Recurring events need a concrete first-occurrence date plus a valid RRULE. Phrase it clearly ("every Monday in June from 10am to 12pm"). Conflict detection only checks the **first** occurrence of a series.