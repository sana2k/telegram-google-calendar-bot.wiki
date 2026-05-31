<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<p>Before installing, gather four credentials. This page walks through each. Once you have them, move on to <strong><a href="https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation">Installation</a></strong>.</p>

Credential | Where it goes
-- | --
Telegram bot token | TELEGRAM_BOT_TOKEN
Your Telegram chat ID | OWNER_CHAT_ID
OpenAI API key | OPENAI_API_KEY
Google credentials.json | secrets directory (file)


<hr>
<h2>1. Telegram bot token</h2>
<ol>
<li>Open <a href="https://t.me/BotFather">@BotFather</a> in Telegram and send <code>/newbot</code>.</li>
<li>Give it a display name, then a username that ends in <code>bot</code> (e.g. <code>my_calendar_bot</code>).</li>
<li>BotFather replies with a token like <code>123456789:ABCdef...</code>. That's your <strong><code>TELEGRAM_BOT_TOKEN</code></strong>.</li>
</ol>
<hr>
<h2>2. Your Telegram chat ID</h2>
<p>The bot only answers you, so it needs your numeric ID.</p>
<ol>
<li>Send any message (e.g. "hi") to the bot you just created.</li>
<li>Run, substituting your token:
<pre><code class="language-bash">curl "https://api.telegram.org/bot&lt;TELEGRAM_BOT_TOKEN&gt;/getUpdates"
</code></pre></li>
<li>In the JSON, find <code>message.chat.id</code>. That number is your <strong><code>OWNER_CHAT_ID</code></strong>.</li>
</ol>
<blockquote>
<p>⚠️ Do this <strong>before</strong> setting the webhook — <code>getUpdates</code> and an active webhook are mutually exclusive. If <code>getUpdates</code> returns an empty <code>result</code>, send the bot a message first.</p>
</blockquote>
<hr>
<h2>3. OpenAI API key</h2>
<ol>
<li>Go to <a href="https://platform.openai.com/api-keys">platform.openai.com/api-keys</a> → <strong>Create new secret key</strong>.</li>
<li>Copy it immediately (it's shown only once). That's your <strong><code>OPENAI_API_KEY</code></strong>.</li>
<li>Add billing credit under <strong>Settings → Billing</strong>. Usage is tiny — a fraction of a cent per command (see <a href="https://github.com/sana2k/telegram-google-calendar-bot/wiki/FAQ">FAQ</a>).</li>
</ol>
<hr>
<h2>4. Google <code>credentials.json</code> (and <code>token.json</code>)</h2>
<p><code>credentials.json</code> identifies <em>your app</em> to Google. <code>token.json</code> is <em>your</em> access/refresh token and is generated automatically the first time you authorize (Installation step 5) — you never create it by hand.</p>
<ol>
<li>Open the <a href="https://console.cloud.google.com/">Google Cloud Console</a> and create or select a project.</li>
<li><strong>APIs &amp; Services → Library</strong> → search <strong>Google Calendar API</strong> → <strong>Enable</strong>.</li>
<li><strong>APIs &amp; Services → OAuth consent screen</strong> → <strong>External</strong> → fill in the app name / support email → <strong>Save</strong>. Under <strong>Test users</strong>, <strong>add your own Google account</strong>.</li>
<li><strong>APIs &amp; Services → Credentials → Create credentials → OAuth client ID</strong> → application type <strong>Web application</strong>.</li>
<li>Under <strong>Authorized redirect URIs</strong>, add your redirect URL <strong>exactly</strong> as it will appear in <code>config.php</code>'s <code>GOOGLE_REDIRECT_URI</code> (e.g. <code>https://yourdomain.com/path/to/google_oauth.php</code>).</li>
<li><strong>Download JSON</strong>, rename it to <strong><code>credentials.json</code></strong>, and keep it for Installation step 3.</li>
</ol>
<h3>Google gotchas</h3>
<p>These cause the majority of "it won't connect" problems:</p>
<ul>
<li><strong>Test users</strong> — a consent screen in <em>Testing</em> mode only allows accounts you've listed as Test users. Skip step 3's test-user and authorization fails with <code>access_denied</code>.</li>
<li><strong>Exact redirect URI</strong> — must match <code>GOOGLE_REDIRECT_URI</code> character for character (scheme, domain, path, trailing slash all count).</li>
<li><strong>HTTPS required</strong> — your domain needs a valid TLS certificate for both the Google redirect and the Telegram webhook.</li>
</ul>
<p>➡️ Next: <strong><a href="https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation">Installation</a></strong></p></body></html><!--EndFragment-->
</body>
</html># Getting Started

Before installing, gather four credentials. This page walks through each. Once you have them, move on to **[[Installation](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation)](Installation)**.

| Credential | Where it goes |
|---|---|
| Telegram bot token | `TELEGRAM_BOT_TOKEN` |
| Your Telegram chat ID | `OWNER_CHAT_ID` |
| OpenAI API key | `OPENAI_API_KEY` |
| Google `credentials.json` | secrets directory (file) |

---

## 1. Telegram bot token

1. Open [[@BotFather](https://t.me/BotFather)](https://t.me/BotFather) in Telegram and send `/newbot`.
2. Give it a display name, then a username that ends in `bot` (e.g. `my_calendar_bot`).
3. BotFather replies with a token like `123456789:ABCdef...`. That's your **`TELEGRAM_BOT_TOKEN`**.

---

## 2. Your Telegram chat ID

The bot only answers you, so it needs your numeric ID.

1. Send any message (e.g. "hi") to the bot you just created.
2. Run, substituting your token:
   ```bash
   curl "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/getUpdates"
   ```
3. In the JSON, find `message.chat.id`. That number is your **`OWNER_CHAT_ID`**.

> ⚠️ Do this **before** setting the webhook — `getUpdates` and an active webhook are mutually exclusive. If `getUpdates` returns an empty `result`, send the bot a message first.

---

## 3. OpenAI API key

1. Go to [[platform.openai.com/api-keys](https://platform.openai.com/api-keys)](https://platform.openai.com/api-keys) → **Create new secret key**.
2. Copy it immediately (it's shown only once). That's your **`OPENAI_API_KEY`**.
3. Add billing credit under **Settings → Billing**. Usage is tiny — a fraction of a cent per command (see [[FAQ](https://github.com/sana2k/telegram-google-calendar-bot/wiki/FAQ)](FAQ)).

---

## 4. Google `credentials.json` (and `token.json`)

`credentials.json` identifies *your app* to Google. `token.json` is *your* access/refresh token and is generated automatically the first time you authorize (Installation step 5) — you never create it by hand.

1. Open the [[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/) and create or select a project.
2. **APIs & Services → Library** → search **Google Calendar API** → **Enable**.
3. **APIs & Services → OAuth consent screen** → **External** → fill in the app name / support email → **Save**. Under **Test users**, **add your own Google account**.
4. **APIs & Services → Credentials → Create credentials → OAuth client ID** → application type **Web application**.
5. Under **Authorized redirect URIs**, add your redirect URL **exactly** as it will appear in `config.php`'s `GOOGLE_REDIRECT_URI` (e.g. `https://yourdomain.com/path/to/google_oauth.php`).
6. **Download JSON**, rename it to **`credentials.json`**, and keep it for Installation step 3.

### Google gotchas

These cause the majority of "it won't connect" problems:

- **Test users** — a consent screen in *Testing* mode only allows accounts you've listed as Test users. Skip step 3's test-user and authorization fails with `access_denied`.
- **Exact redirect URI** — must match `GOOGLE_REDIRECT_URI` character for character (scheme, domain, path, trailing slash all count).
- **HTTPS required** — your domain needs a valid TLS certificate for both the Google redirect and the Telegram webhook.

➡️ Next: **[[Installation](https://github.com/sana2k/telegram-google-calendar-bot/wiki/Installation)](Installation)**