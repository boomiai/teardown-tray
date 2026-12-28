[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

# Teardown Tray

**Live demo:** https://boomiai.github.io/teardown-tray/

Take an everyday thing apart, piece by piece, on a mechanic's workbench. Choose a **stapler**, a **vacuum flask** or a **bicycle pump**, shown as an exploded view on a blueprint mat. Remove parts in teardown order; each one moves to the parts tray, and its bench notes explain what it is for, what it is made of, and what fails without it. You can put parts back or reassemble everything at any time.

## Keeping it true

All part facts are written by hand and stored in `app.js`. The Pollinations model never invents parts: the guide is told to answer **only** from the fact sheet of the current object, and to say honestly when the sheet does not cover a question. The rebuild challenge is generated from the same fact sheet.

## What you can do

- **Teardown:** click the part with the orange tag (or use the Remove button). Clicking a part that cannot come off yet tells you which part goes first.
- **Bench notes:** read each removed part's job and "what fails" note; click any part in the tray to read it again.
- **Ask the guide:** ask your own question, or use the "Simpler words", "If it broke?" and "How it connects" shortcuts. Earlier answers stay in a log.
- **Rebuild challenge:** once every part is on the tray, the guide writes a 4-question multiple-choice challenge and scores it.

Progress for each object is saved only in this browser.

## Pollinations

- **Sign-in:** the official [`<polli-connect>`](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md) widget (`budget="1" expiry="1" models="text" permissions="usage"`). If the widget script cannot load, a "Connect with Pollinations" link uses the authorize redirect instead. There is no API-key paste field.
- **Requests:** `POST https://gen.pollinations.ai/v1/chat/completions` with `Authorization: Bearer <key>`. Guide answers are plain text; the challenge uses `response_format: { "type": "json_object" }`. Taking things apart and reading the notes needs no requests at all.
- **Models:** the default is **`openai/gpt-5.4-nano`** (`paid_only: false`, works with quest credit). The picker also offers `openai/gpt-6-luna`, `deepseek/deepseek-v4.1-flash-1017`, `z-ai/glm-5.3-flash` and `tencent/hy4-flash`, all checked as `paid_only: false` on 2026-12-29.
- **Errors:** if a request fails, a banner explains why (not connected, 401, 402 balance or budget used up, 403, 429, server error, timeout, unreadable reply) and offers **Retry**.

Built for Pollinations quest [#24040 — Take it apart](https://github.com/pollinations/pollinations/issues/24040).

## Run locally

No build step. Serve the folder over HTTP (the Pollinations sign-in redirect needs http/https, not `file://`):

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Files

- `index.html`: page structure, `<polli-connect>`, footer badge
- `styles.css`: workbench styling with blueprint mat and parts tray, responsive layout
- `app.js`: teardown flow, hand-written part facts, exploded-view drawings, guide and challenge calls, local save
- `screenshot.png`: screenshot of the app
- `LICENSE`: MIT
