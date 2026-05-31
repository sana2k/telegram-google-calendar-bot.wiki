<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Usage</h1>
<p>Send a <strong>voice note</strong> or <strong>text</strong>, or use a guided command. Both voice and text run the exact same pipeline.</p>
<h2>Natural language (one-shot)</h2>
<p>Just say or type what you want:</p>
<pre><code>Create a meeting with the design team on Monday at 10am at Dubai Mall
Schedule standup every weekday at 9am
Team sync every Monday in June from 10am to 12pm
Friends wedding on June 2
Dentist appointment Thursday at 9am
Move the Monday meeting to Wednesday
Reschedule Tuesday's 3pm to 5pm
Rename the Monday 10am meeting to Design Review
Cancel the Tuesday 3pm
</code></pre>
<p>You don't need a verb — <em>"Dentist Thursday 9am"</em> is understood as a create.</p>
<h2>Guided commands</h2>

Command | What it does
-- | --
/create | Step-by-step: What → When → Where → Confirm
/update | Pick an event from a button list → choose a field → type the new value
/delete | Pick an event from a button list → confirm
/today | Today's agenda
/week | Next 7 days, grouped by day
/cancel | Abort the current guided flow
/help | Show usage


<h2>Conflict warnings</h2>
<p>If a new event overlaps an existing <strong>timed</strong> event on the same day, the bot warns you and offers <strong>Create anyway / Cancel</strong>. All-day events are not conflict-checked.</p>
<h2>Voice notes</h2>
<p>Voice notes are transcribed by Whisper, so they handle accents and natural phrasing well. Every voice reply echoes back <strong>📝 Heard: "…"</strong> so you can catch a mis-transcription before it matters. If a word is misheard, just send the command again or correct it.</p></body></html><!--EndFragment-->
</body>
</html>