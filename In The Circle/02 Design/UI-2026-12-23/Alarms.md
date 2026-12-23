---
tags: [in-the-circle, ui-ux]
---
# Partner alarms

![Owner and partner views](assets/alarms.png)

My Day opens personal alarms. The owner alone creates, schedules, repeats, disables or deletes an alarm. Their partner may choose a voice recording, built-in sound or funny effect for the next occurrence only. No approval request or advance reveal. The sender may replace or remove the surprise before it rings.

## Editor and voice surprise · 23 December draft

![Alarm editor, recording and playback preview](assets/voice.png)

1. **Owner** — Set time, repeat days, label, default sound and snooze. Reuse this editor for creation without Delete alarm.
2. **Sender** — Check recipient and scheduled time. Record with elapsed time and waveform. Stop manually. No fixed recording duration was chosen.
3. **Preview** — Listen, record again or send. The next scheduled occurrence uses the surprise if available. Otherwise play the local default. Subsequent occurrences use the default unless another surprise arrives.

## Empty and ringing states

![Owner and partner empty states](assets/empty-alarms.png)

The owner can create an alarm. Their partner must wait for a scheduled alarm before choosing a surprise.

![Ringing and paused playback](assets/ring.png)

Stop silences audio immediately. Playback opens paused. Allow resume, replay, seeking, manual save and Done. No reactions. Show Snooze only when enabled. The sound used after snoozing a surprise is still open.

## Saved Memories

![Saved and empty recordings](assets/memories.png)

Explain before sending that the recipient can keep a copy. Save is manual. Settings opens the recipient’s recordings with sender, date, duration, playback and deletion. A saved copy survives disconnect until the recipient deletes it. The sender cannot revoke a saved copy.

Personal alarms work offline. Use a downloaded surprise locally when available. Otherwise use the default. Keep a failed recording available for retry. See [recovery rules](MVP.md).
