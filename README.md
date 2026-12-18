# Promise Keeper

Turns a messy meeting transcript and the message thread that follows it into a list of what people actually promised, each with an owner and a date, and drafts the chase message for the ones that go quiet.

Open `index.html` in a browser. That is the whole install: one self-contained file, no build step, no server, no dependencies, no network calls.

Live copy, if you just want to click it: https://tanushreegargwork-cpu.github.io/promise-keeper/

## What it does

- Paste a meeting transcript on the left and the chat thread that followed on the right, or use the built-in sample.
- It lists every commitment as a card: what was promised, who owns it, and the day it is due.
- A promise only counts when a named person commits in their own words ("I'll", "I'm going to"). Requests ("can you send..."), maybes ("I'll try") and lines with no name on them ("someone should...") go to a "Left out" list with the reason, so nothing disappears quietly.
- A promise only gets a date when someone named one day ("by Thursday", "on the 18th", "end of day Friday"). A window ("next week"), a feeling ("soon", "ASAP") or a condition ("once it's closed") is not a date: the card is flagged as needing a date, with a note on what is missing.
- Every card opens to show how it was read: the signal that made it a promise, exactly what was promised, the date check, and the verdict. The reasoning is on the screen, not hidden behind a score.
- The chase draft quotes the promise back word for word, then makes one ask: give me the day, or is it still on. Gentle and Direct change the tone only, never the facts.
- Approve and send is the only action on the page. It stamps the card with the date, moves it to Chased and writes a log line. In this demo the stamp is the whole effect: nothing leaves the page.

## Sample data

Everything in the demo is invented: a made-up coffee company, five made-up people, six promises and a few lines left out on purpose. The page says so in its header. No real client, company or person appears anywhere in it. Dates are worked out from the day you open the file, so the sample does not go stale.

## What it does not do

- It does not guess a date that was never said.
- It does not invent an owner for "someone".
- It does not chase anything it cannot quote back.
- It does not decide whether a promise is important. That is your call.

## Files

- `index.html`: the whole tool.

## Credit

Designed and built by Tanushree Garg, with AI assistants working at her direction.
