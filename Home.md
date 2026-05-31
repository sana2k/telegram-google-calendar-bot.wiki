# Telegram Google Calendar Bot — Wiki

A self-hosted Telegram bot that turns a **voice note or text message** into a Google Calendar event, and lets you update, reschedule, and delete events the same way.

> Send *"Meeting with the design team on Monday at 10am at Dubai Mall"* — by voice or text — and it lands on your calendar, parsed and confirmed.

This wiki is the full manual. If you just want to run it, start with **[[Getting Started](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Getting-Started)](Getting-Started)** then **[[Installation](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation)](Installation)**.

## Contents

- **[[Getting Started](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Getting-Started)](Getting-Started)** — the four credentials you need (Telegram token, chat ID, OpenAI key, Google client) and how to obtain each.
- **[[Installation](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation)](Installation)** — clone, install, place secrets, authorize, and go live.
- **[[Configuration](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Configuration)](Configuration)** — every config constant explained, plus changing the timezone.
- **[[Usage](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Usage)](Usage)** — commands, guided flows, and the phrasing that gets the best results.
- **[[Architecture](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Architecture)](Architecture)** — how the pipeline works, what each file does, and the key design decisions.
- **[[Security & Privacy](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy)](Security-and-Privacy)** — how secrets are handled and what to never commit.
- **[[Troubleshooting](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Troubleshooting)](Troubleshooting)** — fixes for the common failures.
- **[[FAQ](https://github.com/sana2k/telegram-google-calendar-bot/wiki/FAQ)](FAQ)** — why Telegram, costs, multi-user, timezones, and more.

## What it can do

- **Create / update / delete** events in plain language, by voice or text.
- **Smart matching** — refers to events by day/time, not exact titles.
- **Guided flows** — `/create`, `/update`, `/delete` with inline buttons.
- **Recurring events**, **all-day events**, **conflict warnings**.
- **Agendas** — `/today` and `/week`.

## Tech at a glance

Plain **PHP** (no framework) · **OpenAI Whisper** (transcription) · **GPT-4o-mini** (understanding) · **Google Calendar API** · **Telegram Bot API**.

See **[[Architecture](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Architecture)](Architecture)** for the full picture.