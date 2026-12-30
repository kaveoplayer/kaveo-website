---
title: Choosing a translation model
description: How good each kind of model is, what it costs, and how long it takes.
order: 65
---

## What it is for

Compare translation quality, cost and speed.

## How to use it

1. In **Settings › Subtitles › Translation**, choose **OpenRouter** as **Provider** and paste its
   **API key**.
2. In **Model**, type part of the name and pick a model.
3. Turn on **Re-read the translation** only with Claude Sonnet 5.5, then press **Save**.

## Which model

- Claude Sonnet 5.5 with **Re-read the translation**: the fewest mistakes on the hard lines, such as
  who is a man or a woman. About 5–10 lines to correct an episode; 0.88 $ an episode, 11 $ for 13
  episodes, 23 $ for 26.
- DeepSeek V4.1 Flash: about 5–10 lines; two minutes and 0.03 $ an episode, under 1 $ for 26.
  The best value.
- Kimi K3: about 10 lines; 0.34 $ an episode, 9 $ for 26.
- Gemini 2.5 Flash: about 20 lines; under two minutes an episode, 0.05 $.
- A local model in Ollama: about 35 lines; free, and nothing leaves your computer.

## Good to know

- Enter the final **Endpoint** directly. Kaveo refuses redirects. If requests pause,
  choose **Use key here** only for a trusted address, enter a new key or choose
  **Forget key**. Press **Save**.
- Measured in October 2026 on one 45-minute anime episode, English into Italian, against a
  translation corrected by hand. Prices and models change.
- Grok took over half an hour. DeepSeek V4 Pro and V4 Flash made more mistakes than V4.1 Flash.
