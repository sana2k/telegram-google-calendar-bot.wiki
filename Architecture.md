<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<h2>The pipeline</h2>
<pre><code>Telegram (voice / text)
        │
        ▼
telegram_webhook.php ──► acknowledge 200 immediately (prevents duplicate retries)
        │
        ├─ voice? ─► download .ogg ─► Whisper transcription ─► delete file
        │
        ▼
  GPT-4o-mini  ──►  structured JSON  { intent, date, time, recurrence, target_event_id, ... }
        │              (sees your upcoming events, matches by day/time)
        ▼
 Google Calendar API  ──►  create / update / delete
        │
        ▼
   Reply in Telegram (with quick-action buttons)
</code></pre>
<ol>
<li><strong>Telegram</strong> delivers the message (or voice note) to the webhook.</li>
<li>If it's voice, <strong>Whisper</strong> (<code>gpt-4o-mini-transcribe</code>) turns audio into text; the temp file is deleted right after.</li>
<li><strong>GPT-4o-mini</strong> (JSON mode) converts the text into a structured action — intent, date, time, recurrence, and (for edits) the target event id.</li>
<li>The <strong>Google Calendar API</strong> performs the create / update / delete.</li>
<li>The bot replies, often with inline buttons.</li>
</ol>
<h2>File responsibilities</h2>

File | Responsibility
-- | --
telegram_webhook.php | Entry point. Auth, routing, command handling, guided-flow state machine, callback (button) handling.
telegram.php | Telegram API helpers: send / edit messages, answer callbacks, download files.
openai.php | transcribeAudio() (Whisper), extractEventDetails() (main parser), parseDateTimeChange() (focused reschedule parser).
google_calendar.php | All calendar operations: create, update-by-id, delete-by-id, list, conflict detection, OAuth client + token refresh.
google_oauth.php | One-time browser authorization that mints token.json.
config.php | Secrets and paths (git-ignored).


<p>State for guided flows is stored as small JSON files under <code>SECRETS_DIR/state/</code>, keyed by chat ID, expiring after 10 minutes.</p>
<h2>Key design decisions</h2>
<p>These are the choices that make it reliable rather than just a demo.</p>
<h3>Match events by <em>when</em>, not by title</h3>
<p>The first version searched event titles for words like "Tuesday" and always failed — nobody titles a meeting "Tuesday." Instead, the parser is handed the actual upcoming events and matches by <strong>day and time</strong>, returning the real event <code>id</code>. This mirrors how people refer to events ("the Monday 3pm thing") and dramatically improved accuracy.</p>
<h3>Confirm destructive actions; echo what was heard</h3>
<p>Speech recognition is imperfect (Whisper once heard "Rename" as "Read"). So deletes confirm first, guided creates show a preview, and every voice reply echoes the transcript. Mistakes are visible before they cost anything.</p>
<h3>Don't let the model invent data</h3>
<p>When only a time is being changed, a dedicated parser (<code>parseDateTimeChange</code>) fills <strong>only</strong> the fields the user actually stated — so changing a time can't silently move an event to today.</p>
<h3>Acknowledge Telegram instantly</h3>
<p>Telegram retries webhooks that respond slowly, which was creating duplicate events behind the slow transcription/AI calls. The webhook now returns <code>200</code> immediately via <code>fastcgi_finish_request()</code> and does the work afterward. (Requires PHP-FPM; under mod_php it still works but processes synchronously.)</p>
<h3>Validate before calling Google</h3>
<p>Dates and times are regex-validated before building the API request, eliminating malformed-payload <code>400</code> errors. A date with no time becomes a clean all-day event instead of an error.</p>
<h3>Secrets outside the web root</h3>
<p><code>credentials.json</code>, <code>token.json</code>, audio, and state all live in a non-public directory so they can never be downloaded over HTTP. See <a href="https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy">Security &amp; Privacy</a>.</p>
<h2>Why no framework?</h2>
<p>It's a handful of stateless endpoint files and a few API calls. A framework would add weight without buying much here. Plain PHP keeps it easy to read, deploy on any host, and audit.</p></body></html><!--EndFragment-->
</body>
</html># Architecture

## The pipeline

```
Telegram (voice / text)
        │
        ▼
telegram_webhook.php ──► acknowledge 200 immediately (prevents duplicate retries)
        │
        ├─ voice? ─► download .ogg ─► Whisper transcription ─► delete file
        │
        ▼
  GPT-4o-mini  ──►  structured JSON  { intent, date, time, recurrence, target_event_id, ... }
        │              (sees your upcoming events, matches by day/time)
        ▼
 Google Calendar API  ──►  create / update / delete
        │
        ▼
   Reply in Telegram (with quick-action buttons)
```

1. **Telegram** delivers the message (or voice note) to the webhook.
2. If it's voice, **Whisper** (`gpt-4o-mini-transcribe`) turns audio into text; the temp file is deleted right after.
3. **GPT-4o-mini** (JSON mode) converts the text into a structured action — intent, date, time, recurrence, and (for edits) the target event id.
4. The **Google Calendar API** performs the create / update / delete.
5. The bot replies, often with inline buttons.

## File responsibilities

| File | Responsibility |
|---|---|
| `telegram_webhook.php` | Entry point. Auth, routing, command handling, guided-flow state machine, callback (button) handling. |
| `telegram.php` | Telegram API helpers: send / edit messages, answer callbacks, download files. |
| `openai.php` | `transcribeAudio()` (Whisper), `extractEventDetails()` (main parser), `parseDateTimeChange()` (focused reschedule parser). |
| `google_calendar.php` | All calendar operations: create, update-by-id, delete-by-id, list, conflict detection, OAuth client + token refresh. |
| `google_oauth.php` | One-time browser authorization that mints `token.json`. |
| `config.php` | Secrets and paths (git-ignored). |

State for guided flows is stored as small JSON files under `SECRETS_DIR/state/`, keyed by chat ID, expiring after 10 minutes.

## Key design decisions

These are the choices that make it reliable rather than just a demo.

### Match events by *when*, not by title
The first version searched event titles for words like "Tuesday" and always failed — nobody titles a meeting "Tuesday." Instead, the parser is handed the actual upcoming events and matches by **day and time**, returning the real event `id`. This mirrors how people refer to events ("the Monday 3pm thing") and dramatically improved accuracy.

### Confirm destructive actions; echo what was heard
Speech recognition is imperfect (Whisper once heard "Rename" as "Read"). So deletes confirm first, guided creates show a preview, and every voice reply echoes the transcript. Mistakes are visible before they cost anything.

### Don't let the model invent data
When only a time is being changed, a dedicated parser (`parseDateTimeChange`) fills **only** the fields the user actually stated — so changing a time can't silently move an event to today.

### Acknowledge Telegram instantly
Telegram retries webhooks that respond slowly, which was creating duplicate events behind the slow transcription/AI calls. The webhook now returns `200` immediately via `fastcgi_finish_request()` and does the work afterward. (Requires PHP-FPM; under mod_php it still works but processes synchronously.)

### Validate before calling Google
Dates and times are regex-validated before building the API request, eliminating malformed-payload `400` errors. A date with no time becomes a clean all-day event instead of an error.

### Secrets outside the web root
`credentials.json`, `token.json`, audio, and state all live in a non-public directory so they can never be downloaded over HTTP. See [[Security & Privacy](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Security-and-Privacy)](Security-and-Privacy).

## Why no framework?

It's a handful of stateless endpoint files and a few API calls. A framework would add weight without buying much here. Plain PHP keeps it easy to read, deploy on any host, and audit.