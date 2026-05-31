<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1>
<p>All settings live in <code>config.php</code>. Start from <code>config.example.php</code> and fill in your values. <strong>Never commit <code>config.php</code></strong> — see <a href="https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy">Security &amp; Privacy</a>.</p>
<pre><code class="language-php">&lt;?php
// Telegram
define('TELEGRAM_BOT_TOKEN', 'YOUR_BOT_TOKEN');
define('OWNER_CHAT_ID', 0);                 // your numeric Telegram chat ID

// OpenAI
define('OPENAI_API_KEY', 'YOUR_OPENAI_KEY');

// Google
define('GOOGLE_REDIRECT_URI', 'https://yourdomain.com/path/to/google_oauth.php');
define('GOOGLE_CALENDAR_ID', 'primary');    // or a specific calendar address

// Secrets + temp storage — OUTSIDE the web root
define('SECRETS_DIR', '/var/www/secrets/calendar-bot');
define('AUDIO_DIR',   SECRETS_DIR . '/audio');
define('DEBUG_LOG',   false);               // true to log raw updates while developing

define('GOOGLE_CREDENTIALS_FILE', SECRETS_DIR . '/credentials.json');
define('GOOGLE_TOKEN_FILE',       SECRETS_DIR . '/token.json');
</code></pre>
<h2>Reference</h2>

Constant | Description
-- | --
TELEGRAM_BOT_TOKEN | Bot token from BotFather.
OWNER_CHAT_ID | The only Telegram user allowed to use the bot. Everyone else gets "Unauthorized."
OPENAI_API_KEY | Used for both transcription (Whisper) and parsing (GPT-4o-mini).
GOOGLE_REDIRECT_URI | Must match the URI registered in Google Cloud exactly.
GOOGLE_CALENDAR_ID | primary for your main calendar, or a specific calendar's address. The same calendar is used for reading, conflict checks, and writing.
SECRETS_DIR | Non-public directory holding credentials.json, token.json, audio temp files, and flow state.
AUDIO_DIR | Where voice notes download to (auto-deleted after transcription). Defaults under SECRETS_DIR.
DEBUG_LOG | When true, writes each raw Telegram update to SECRETS_DIR/last_update.json for debugging. Keep false in normal use.
GOOGLE_CREDENTIALS_FILE | Path to your Google OAuth client JSON.
GOOGLE_TOKEN_FILE | Path where the access/refresh token is stored (auto-created on first authorization).


<h2>Changing the timezone</h2>
<p>The bot is hardcoded to <strong><code>Asia/Dubai</code></strong>. To use a different zone, replace every <code>'Asia/Dubai'</code> occurrence in:</p>
<ul>
<li><code>google_calendar.php</code></li>
<li><code>openai.php</code> (the parser prompt references it so relative dates resolve correctly)</li>
<li><code>telegram_webhook.php</code></li>
</ul>
<p>Use a valid <a href="https://www.php.net/manual/en/timezones.php">PHP timezone identifier</a>, e.g. <code>Europe/London</code>, <code>America/New_York</code>.</p>
<h2>Using a non-primary calendar</h2>
<p>Set <code>GOOGLE_CALENDAR_ID</code> to the calendar's address (find it in Google Calendar → calendar settings → <em>Integrate calendar</em> → Calendar ID). The authorized account must have write access to it.</p></body></html><!--EndFragment-->
</body>
</html># Configuration

All settings live in `config.php`. Start from `config.example.php` and fill in your values. **Never commit `config.php`** — see [[Security & Privacy](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy)](Security-and-Privacy).

```php
<?php
// Telegram
define('TELEGRAM_BOT_TOKEN', 'YOUR_BOT_TOKEN');
define('OWNER_CHAT_ID', 0);                 // your numeric Telegram chat ID

// OpenAI
define('OPENAI_API_KEY', 'YOUR_OPENAI_KEY');

// Google
define('GOOGLE_REDIRECT_URI', 'https://yourdomain.com/path/to/google_oauth.php');
define('GOOGLE_CALENDAR_ID', 'primary');    // or a specific calendar address

// Secrets + temp storage — OUTSIDE the web root
define('SECRETS_DIR', '/var/www/secrets/calendar-bot');
define('AUDIO_DIR',   SECRETS_DIR . '/audio');
define('DEBUG_LOG',   false);               // true to log raw updates while developing

define('GOOGLE_CREDENTIALS_FILE', SECRETS_DIR . '/credentials.json');
define('GOOGLE_TOKEN_FILE',       SECRETS_DIR . '/token.json');
```

## Reference

| Constant | Description |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Bot token from BotFather. |
| `OWNER_CHAT_ID` | The only Telegram user allowed to use the bot. Everyone else gets "Unauthorized." |
| `OPENAI_API_KEY` | Used for both transcription (Whisper) and parsing (GPT-4o-mini). |
| `GOOGLE_REDIRECT_URI` | Must match the URI registered in Google Cloud **exactly**. |
| `GOOGLE_CALENDAR_ID` | `primary` for your main calendar, or a specific calendar's address. The same calendar is used for reading, conflict checks, and writing. |
| `SECRETS_DIR` | Non-public directory holding `credentials.json`, `token.json`, audio temp files, and flow state. |
| `AUDIO_DIR` | Where voice notes download to (auto-deleted after transcription). Defaults under `SECRETS_DIR`. |
| `DEBUG_LOG` | When `true`, writes each raw Telegram update to `SECRETS_DIR/last_update.json` for debugging. Keep `false` in normal use. |
| `GOOGLE_CREDENTIALS_FILE` | Path to your Google OAuth client JSON. |
| `GOOGLE_TOKEN_FILE` | Path where the access/refresh token is stored (auto-created on first authorization). |

## Changing the timezone

The bot is hardcoded to **`Asia/Dubai`**. To use a different zone, replace every `'Asia/Dubai'` occurrence in:

- `google_calendar.php`
- `openai.php` (the parser prompt references it so relative dates resolve correctly)
- `telegram_webhook.php`

Use a valid [[PHP timezone identifier](https://www.php.net/manual/en/timezones.php)](https://www.php.net/manual/en/timezones.php), e.g. `Europe/London`, `America/New_York`.

## Using a non-primary calendar

Set `GOOGLE_CALENDAR_ID` to the calendar's address (find it in Google Calendar → calendar settings → *Integrate calendar* → Calendar ID). The authorized account must have write access to it.