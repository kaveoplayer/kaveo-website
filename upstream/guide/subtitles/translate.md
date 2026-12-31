---
title: Translating subtitles
description: Translate a subtitle with an AI model.
order: 60
---

## What it is for

Translate a subtitle with an AI model, online or on your own computer. Each line keeps its timing.

![Settings › Subtitles › Translation set up for Ollama (local): Provider, Endpoint, Model with translategemma:12b and 3 models found, Translate into on Italiano, Read the original audio, Re-read the translation, Already translated set to Ask, and an empty API key that this server does not need, numbered 1 to 4](../images/subtitles/translate-settings.webp)

1. **Provider**.
2. **API key**.
3. **Model**.
4. **Translate into**.

## How to use it

### Set up a provider

1. In **Settings › Subtitles › Translation**, choose a **Provider**, or **Other…** and type its
   **Endpoint**.
2. Paste the **API key** if it needs one, and pick or type a **Model**.
3. Choose a language in **Translate into**, such as Italian, and press **Save**. If your computer has
   no password store, a line under the key says it is kept only until you restart.

### Translate

![Translation into Italian in progress, with 24 of 60 lines translated, a partially filled bar, Cancel and the wait for a reply in Block 2 of 3](../images/subtitles/translate-progress.webp)

1. With a subtitle file on screen, right-click the picture and open **Subtitles** › **Tools**.
2. Choose **Translate to Italian…**, named after your **Translate into** language, or
   **Translate while I watch** to start where the film is.

## Good to know

- A track inside the video has to be extracted first — see [Loading subtitles](load.md). Which model
  to pick: [Choosing a translation model](choosing-a-model.md).
- Watch progress or **Cancel** above the picture. Find results under **Beside the video**.
- The closing message counts translated lines, reused lines, failures and lost formatting.
  Failed lines stay in the original language. Review unchanged lines and conflicting gender
  cues in **All lines…**.
- While the [translation queue](translation-queue.md) works, the player offers to pause it.
- **Re-read the translation** runs a second pass. Large models can correct mistakes. Small models
  may introduce new ones.
