# Installation

Assumes you've gathered the four credentials in **[[Getting Started](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Getting-Started)](Getting-Started)**.

## Prerequisites

- A server with **PHP 8.x**, the **cURL extension**, and **HTTPS** (Telegram webhooks require a valid TLS certificate).
- **Composer**.
- **PHP-FPM** recommended (lets the bot acknowledge Telegram instantly — see [[Architecture](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Architecture)](Architecture)). It works under mod_php too, just slower.

## 1. Clone & install dependencies

```bash
git clone https://github.com/<you>/<repo>.git calendar-bot
cd calendar-bot
composer install        # reads composer.json + composer.lock, creates vendor/
```

## 2. Create the secrets directory (outside the web root)

```bash
sudo mkdir -p /var/www/secrets/calendar-bot/audio /var/www/secrets/calendar-bot/state
sudo chown -R www-data:www-data /var/www/secrets/calendar-bot
sudo chmod -R 700 /var/www/secrets/calendar-bot
```

> The path must be **beside or above** your document root, never inside it — that's what keeps tokens un-downloadable. See [[Security & Privacy](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy)](Security-and-Privacy).

## 3. Add your Google client & config

```bash
# place the credentials.json you downloaded into the secrets dir:
sudo mv /path/to/downloaded/credentials.json /var/www/secrets/calendar-bot/credentials.json
sudo chown www-data:www-data /var/www/secrets/calendar-bot/credentials.json
sudo chmod 600 /var/www/secrets/calendar-bot/credentials.json

# create your config from the template:
cp config.example.php config.php
```

## 4. Configure

Edit `config.php` with your four credentials and paths. Every constant is explained in **[[Configuration](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Configuration)](Configuration)**.

## 5. Authorize Google (one time)

Open `https://yourdomain.com/path/to/google_oauth.php` in a browser and grant access. A `token.json` is written into the secrets directory automatically. You should see a "Google Calendar connected" message.

## 6. Register the Telegram webhook

```bash
curl "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/setWebhook?url=https://yourdomain.com/path/to/telegram_webhook.php"
```

Verify it attached:

```bash
curl "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/getWebhookInfo"
```

`url` should be set and `last_error_message` empty.

## 7. Register the command menu (optional)

```bash
curl -s "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/setMyCommands" \
  -H "Content-Type: application/json" \
  -d '{"commands":[
        {"command":"create","description":"Create an event step by step"},
        {"command":"update","description":"Change an existing event"},
        {"command":"delete","description":"Delete an event"},
        {"command":"today","description":"Today’s agenda"},
        {"command":"week","description":"Next 7 days"},
        {"command":"cancel","description":"Cancel the current flow"},
        {"command":"help","description":"How to use the bot"}
      ]}'
```

## Verify

Send `/help` to your bot. Then try `Create a test meeting tomorrow at 3pm`. If it creates the event and replies with a link, you're live.

If anything fails, see **[[Troubleshooting](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Troubleshooting)](Troubleshooting)**.