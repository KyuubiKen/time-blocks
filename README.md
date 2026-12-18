# Time Blocks

A dark, cinematic work-block timer for iPhone. It counts down 15, 30, 60 or custom-minute blocks back to back, chimes and flashes at the end of each, and asks what you worked on so you can dictate a note with the keyboard mic. Each day's blocks show as a log, with missed blocks marked.

Single file: `index.html`. No build step, no dependencies.

## Use it on iPhone

1. Open the Pages link for this repo in Safari.
2. Tap Share, then Add to Home Screen.

## Hold to talk

In the note sheet, hold the red button, speak, and let go. The words land in the note box. iOS blocks the speech API for apps added to the Home Screen (WebKit bug 225298), so there the button falls back to focusing the note box for the keyboard mic. In a Safari tab it should give live text.

## Notes

- Blocks and notes are saved in the phone's local storage. Cross-device sync only works inside Claude, where the artifact runtime provides it. Elsewhere the status dot reads "Not signed in" and the app keeps working locally.
- Turn on "Keep screen on" while you work so the chime and flash reach you.
