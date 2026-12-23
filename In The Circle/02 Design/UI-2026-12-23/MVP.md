---
tags: [in-the-circle, ui-ux, mvp]
updated: 2026-12-23
---
# In The Circle · MVP walkthrough

[Design index](README.md) · [Visual system](Design-system.md)

## Editing in Figma

Open In The Circle in YeMinNaing’s team. The design has eight rows of six static 390 × 844 frames. Each alternate state represents a moment in a flow. These are not 48 navigation destinations.

1. Start with **My Day • Connected** in row 3. Duplicate a frame before trying a new layout.
2. Select a text layer to edit wording. Override the label in a button instance for a change on one screen. Edit its main component for a change across all instances.
3. Use the shared color and text styles for consistent changes. Compare new versions with the original references below. The native vector characters simplify the original illustrations.

| Row | Review from left to right |
|---|---|
| 01 | Welcome, registration, sign-in, verification, profile setup, reset |
| 02 | Invite, pending, accept or decline, connected, solo goals, expired |
| 03 | Solo day, connected day, partner, offline, loading, inline task |
| 04 | Settings, partner profile, emotion picker, custom face, encouragement, archives |
| 05 | Active goals, two creation modes, two tracking modes, confirmation |
| 06 | Alarms, editor, partner alarm, record, preview, ringing |
| 07 | Playback, memories, celebration, two empty alarm states, failed upload |
| 08 | Delete task, discard edits, disconnect, delete account, empty goals, empty memories |

## First visit

![Minimal welcome](assets/welcome.png)
![Account access](assets/auth.png)
![Verification and profile setup](assets/profile.png)

Start with the circle mark and two dots. Keep the welcome actions clear. Use email or Google. For email registration verify by link, allow resend or email correction, then prefill the display name. Skip verification for Google. Enter [Solo Mode](Daily.md) unless an invitation awaits review.

## Invitation

![Partner invitation with the circle mark](assets/invite.png)

Preserve the invite through account access, verification and profile setup. Opening the link alone never pairs accounts. Explain that both partners will see all tasks, progress, selected status and alarm times. Each can change the other’s next alarm sound only. Accept connects the pair. Decline keeps Solo Mode available. The sender can share again or cancel a pending invite.

## Offline and recovery

| Situation | What the person sees or can do |
|---|---|
| Personal tasks offline | Keep editing locally. Indicate that changes are on this device. Upload pending changes when online again. |
| Partner and shared goals offline | Hide shared content, including cached information. Show why it is unavailable. |
| Alarms offline | Keep local alarms working with downloaded audio or the default sound. |
| Invite expired | Request a fresh link and allow a return to My Day. |
| Voice upload failed | Retain the recording for retry. Require a connection to send or invite. |

![Expired invite and failed voice upload](assets/errors.png)

## Disconnect and confirmations

Either person can disconnect. Both return to Solo Mode and lose access to each other’s live tasks. Stop anniversary reminders and cancel pending surprises. Each person keeps a private read-only record of shared goals, contributions and anniversary information in Settings → Archived Circles. Future partners cannot see those records. [Saved recordings](Alarms.md) remain with their recipient.

> Use the updated Figma wording for disconnect. The earlier illustration below omits archive access. Account deletion is a separate action with retention details still to review.

![Confirmation layout references](assets/dialogs.png)

## Review before implementation

- [ ] Try the first task in Solo Mode and return through an invite after verification.
- [ ] Test narrow widths, enlarged text, long names, touch targets and contrast.
- [ ] Verify that a connection loss hides partner data and preserves edits for sync.
- [ ] Decide how snooze handles a one-time recording and how to resolve late uploads.
- [ ] Decide who can correct goal contributions and what account deletion removes from archives.
