# Story Clock 1.2

## Install

For a local SillyTavern server, extract the story-clock folder into public/scripts/extensions/third-party/ under your SillyTavern installation. Check that story-clock/manifest.json sits directly inside that folder. Restart the server and refresh your browser. This manual installation is visible to all users on that server. A hosted service requires access to its extension folders.

## First scene

1. Open a character chat and expand Story Clock in Extensions. Set the fictional date and time, then click Start timeline. Settings and entries save with that chat.
2. Try January 8, 2017 at 23:30. Open Batch entry and paste these lines.

       2017-01-09 00:30 A reporter calls Tony asking for comment on a leaked cover.
       2017-01-09 08:00 Vanity Fair publishes Kyra's cover. The public learns about her powers.

3. Check Preview model instructions. Both plans should be hidden. Press +1h. Only the phone call should appear. Generate a reply normally. Next plan jumps to the nearest strictly future plan even if an earlier one is unresolved.
4. When the call plays out, edit the entry to record the actual outcome and time, then select Happened. Mark happened keeps the scheduled time and wording. Delete or reschedule abandoned plans. Use Happened for existing backstory too.
5. Try Scan now after a meaningful exchange. It always produces suggestions for review. Accept, edit or delete them. Suggest after my message does this automatically. Auto-add after my message records new events immediately. Manually mark existing plans happened.

## Limits

The clock moves only when you change it. It uses fictional wall time without daylight saving adjustments. Rewinding filters entries without undoing chat messages. Swiping, editing or deleting messages does not remove captured memories. Review them if you change continuity.

The prompt includes the last 20 happened entries and first five due plans. Other prompts, chat history and model behavior can affect results. Disabling guidance leaves capture settings unchanged.

Each scan sends up to two recent non-system messages (last 6,000 characters each) and up to 40 timeline entries at or before the clock time to your configured generation provider. Normal costs and context limits apply. Automatic scans may skip rapidly overlapping replies. Exact normalized duplicates are filtered globally. Paraphrases depend on model judgment. The model may miss an event or infer one incorrectly. No separate API key is needed.

## Reviewing suggestions

Check individual suggestions or select all, then choose Approve selected to mark them Happened immediately, or choose Delete selected and confirm. Planned and happened entries are excluded. Selection resets on chat changes.

Automatic capture runs when you send a user message. It reads that message and the previous visible non-system message, using the active swipe. Generating or regenerating a reply alone does not trigger capture. The scan can delay the next reply. Scan now still reads the latest exchange immediately. Existing entries from older versions are retained, including any from discarded replies. Changing a swipe after sending does not undo a scan.
