# FAQ

## Why Telegram and not WhatsApp?

Practical reasons:

- **The Bot API is free and instant.** Create a bot with @BotFather in 30 seconds and point a webhook at your server. WhatsApp's Business API needs a Meta Business account, a registered number, template approvals, and usually a paid provider like Twilio.
- **Voice notes arrive ready to use** via the API — that's the whole input mechanism here.
- **Native inline buttons and editable messages** power the confirm/cancel flows and tap-to-pick lists, for free.
- **No per-message cost or 24-hour messaging window** like WhatsApp imposes.

The same architecture *could* target WhatsApp's Cloud API — you'd swap the Telegram layer and lose the easy buttons.

## How much does it cost to run?

- **Server:** whatever your PHP host costs (it's tiny — runs fine on a small VPS).
- **OpenAI:** transcription + parsing is a fraction of a cent per command. Casual personal use is typically a few cents a month.
- **Google Calendar API & Telegram Bot API:** free.

## Can more than one person use it?

Not by design. It's locked to a single `OWNER_CHAT_ID` for security and simplicity. Supporting multiple users would mean per-user token storage and is out of scope for a personal tool.

## What timezone does it use?

`Asia/Dubai`, hardcoded. To change it, replace every `'Asia/Dubai'` in `google_calendar.php`, `openai.php`, and `telegram_webhook.php` with your [[PHP timezone](https://www.php.net/manual/en/timezones.php)](https://www.php.net/manual/en/timezones.php). See [[Configuration](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Configuration)](Configuration).

## Does it work with Outlook / Microsoft calendars?

Not yet — Google Calendar only. Outlook mirroring (via Microsoft Graph) is on the roadmap.

## What languages can I speak to it in?

Whisper is multilingual, so transcription handles many languages. The parser prompt is written in English but the model generally copes with mixed input. Best results come from clear day + time phrasing.

## Can I use a calendar other than my primary one?

Yes — set `GOOGLE_CALENDAR_ID` to that calendar's address. The authorized account needs write access. See [[Configuration](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Configuration)](Configuration).

## Is my data private?

Voice audio and your event text are sent to OpenAI to transcribe and parse; audio is deleted from the server right after. Events live in your Google Calendar. The bot stores nothing long-term beyond short-lived flow state. See [[Security & Privacy](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy)](Security-and-Privacy).

## Why plain PHP and no framework?

It's a few stateless endpoints and some API calls. A framework would add weight without much benefit. Plain PHP is easy to read, deploy anywhere, and audit. See [[Architecture](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Architecture)](Architecture).

## Why did an event get created as "Untitled"?

You didn't give it a name — e.g. "a meeting on Monday 10am" has no title, so it defaults to *Untitled*. Include a name: "Design review on Monday 10am".

## Can it set reminders / notify me?

Not currently. A daily morning-agenda push (via cron) is on the roadmap. For now, Google Calendar's own notifications apply to events the bot creates.

## What's on the roadmap?

- Mirror events to **Microsoft Outlook**.
- **Reminders** / daily morning-agenda push.
- **Attendee invites** via a name→email lookup.
- Multiple / selectable calendars.
- Full recurring-series conflict checking.