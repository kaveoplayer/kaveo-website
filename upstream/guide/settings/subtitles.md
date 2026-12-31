---
title: Subtitles
description: Whether subtitles are drawn, how they look, and who translates or finds them.
order: 60
---

## What it is for

**Settings › Subtitles** decides whether subtitles are drawn and how they look, and holds the
credentials that translate or fetch them. Its three sub-pages — **Appearance**, **Translation** and
**Online search** — appear in the rail and as tabs.

![Settings with Subtitles chosen in the rail and its three sub-pages listed under it, repeated as tabs above the Appearance page and its one-line description: Render subtitles on, Preferred languages with Add language and none chosen yet, Show subtitles on Always, Style override on Off (keep the script's typeset), and Position on As the file says](../images/settings/subtitles.webp)

## How to use it

1. **Appearance** holds **Render subtitles**, which switches the rest of the tab on and off;
   **Preferred languages**, which choose a track until you pick one yourself (drag to reorder);
   **Show subtitles**; **Style override**; and **Position** —
   see [Position and style](../subtitles/position-and-style.md).
2. **Translation** holds **Provider**, **Endpoint**, the **API key** with **Test**, **Model**,
   **Translate into** and how the translation is read and checked — see
   [Translating subtitles](../subtitles/translate.md) and
   [Translating on your own computer](../subtitles/local-models.md). Names and speakers are set on
   the subtitle — see [Better translations](../subtitles/translation-quality.md).
3. **Online search** holds OpenSubtitles' **API key**, **Languages**, **Account**, **Password** and
   **Test account** — see [Finding subtitles online](../subtitles/online-search.md).

## Good to know

- **Style override** on **Off (keep the script's typeset)** draws no styling rows; **Size only**
  adds **Text size**; **Font, colour, outline and shadow** also adds **Font family**,
  **Text colour**, **Outline width** and **Shadow depth**.
- **Show subtitles** applies when nothing was chosen: **Always**,
  **When the audio is in another language** (else only the forced track), or **Forced captions only**.
- Change **Position** during a film and Kaveo briefly reloads it where you were to show the
  new subtitle position. Click **Save** to keep your changes, including any API keys.
  See [Saving changes](saving.md).
