---
name: contentlatch-video
description: >-
  Produces a ContentLatch product demonstration or tutorial from the local
  WordPress site, including an MP4 when editing tools exist, narration,
  captions, and YouTube metadata. Use only when the user explicitly requests
  the contentlatch-video skill. Does not upload or publish.
disable-model-invocation: true
---

# ContentLatch video

Record the real plugin. Verify the clicks before the recording starts.

Use `/opt/contentlatch-dev/wordpress` at `http://127.0.0.1:8080` when it exists, and the startup log `/tmp/cursor/start-user/start-user.log`. If it does not exist, stop. Do not demonstrate against a mock.

## Limits

Do not modify plugin source, commit, upload to YouTube, publish a page, or buy music, stock footage, or hosting. Do not show passwords, nonces, `wp-config.php`, debug output, customer content, or local account email if it looks private. The development admin email from the startup script stays off screen.

Sample posts and rules use a run id (`clvid` plus 12 hex characters) and realistic titles. Delete only those ids when the recording no longer needs them. Never uninstall the symlinked plugin.

Claims in the narration must match the current readme. Do not show an editor, ACF field, or Pro-only feature that is not installed and working. Preserve the ContentLatch name. Include `https://contentlatch.com` in the description.

## Before recording

1. Walk the path once: the rules screen, the editor behavior being demonstrated, and the audit or export step if the video includes them.
2. Confirm the browser console and new `debug.log` lines are clean enough to be on camera. Hide the debug log and any admin notices that reveal paths or credentials.
3. Set the recording to 1920x1080 when the display and tools support it. Record the actual frame size if they do not.
4. Write the click path down so the take has no searching, backtracking, or long pauses.

## Recording and edit

Record one deliberate take. Start just before the first meaningful click and stop when the result is visible.

If `ffmpeg` is available, trim the lead-in and any dead time and write an MP4. If it is not available, keep the original recording and say it was not edited. Do not claim an edit that did not run.

Watch the finished file. Confirm text is readable, the pointer is purposeful, no credential is visible, and the demonstrated result matches the narration.

## Deliverables

Write these beside the video, outside the repository:

- MP4 path, duration, and frame size
- Narration script with timestamps
- WebVTT captions aligned to that script
- Title, description containing `https://contentlatch.com`, chapters, and suggested tags
- A thumbnail concept: the on-screen moment and the short label, described in text

Do not upload any of them.
