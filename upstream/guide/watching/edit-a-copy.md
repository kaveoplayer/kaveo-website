---
title: Editing a copy of a video
description: Trim, turn or silence a video, and keep the result as a new file.
order: 75
---

## What it is for

Keep part of a video, turn a clip filmed sideways, or remove its sound. The result is a new file,
or replaces the original if you ask. Nothing is re-encoded.

![The editor panel under a paused video: a start and an end marked on the playback bar, Set start and Set end with their times, the line saying where the copy really starts, and Save a copy](../images/watching/edit-a-copy-panel.webp)

## How to use it

1. Right-click the picture and choose **Edit a copy…**, or press **T**. From the library, right-click
   a video and choose **Edit a copy…**.
2. Where the copy should start, click **Set start** or press **I**; the same with **Set end** and
   **O**. You can also type a time, such as 1:15.
3. Turn it or **Remove the sound** if you want.
4. Click **Save a copy**. It is saved beside the original, with *(edited)* in its name.

## Good to know

- A copy starts on the nearest keyframe before your mark, shown in the panel. **Exact start** begins
  on the very frame by re-encoding with your computer's FFmpeg: slower, slightly lossy.
- Turning works for MOV and MP4, and for any file with **Exact start**.
- **Save in…** saves elsewhere, even in a network folder.
- **Replace the original…** puts the edit in its place, after asking; it cannot be undone, and files
  other than MOV and MP4 need free room for a moment.
- A network folder's video is edited here, which needs room, without **Exact start**. Replacing it
  sends it back whole, only if unchanged; the new file belongs to the connection's account. With a
  copy in both places, the playing one is edited and named.
- The panel docks under or beside the picture.
