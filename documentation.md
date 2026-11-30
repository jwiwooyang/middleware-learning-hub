# Documentation

## Overview

The Middleware Learning Hub is a single-page website for our System Integration Architecture report on **Middleware and Message-Based Integration**. It collects the materials we used in one place:

| Section | What it holds |
| --- | --- |
| Lessons (LMS) | Five lessons with quizzes and saved progress |
| Slides | Link to the Canva presentation |
| Activities | Links to the Google Form and Google Sheet |
| Report | Link to the Google Doc |

Live site: https://jwiwooyang.github.io/middleware-learning-hub/
Repository: https://github.com/jwiwooyang/middleware-learning-hub

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts |
| `design.md` | Colours, type, layout and accessibility notes |
| `documentation.md` | This file |
| `README.md` | Short project summary |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

There is no build step and no dependencies. The only external request is the Inter font from Google Fonts.

## Run locally

Open `index.html` in a browser. Or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Lessons

| # | Lesson | Main ideas |
| --- | --- | --- |
| 1 | What is middleware? | Purpose, benefits, types (MOM, RPC, database, application server, ESB) |
| 2 | Integration styles | File transfer, shared database, RPC, messaging; synchronous and asynchronous |
| 3 | Message-based integration | Message anatomy, queues and topics, delivery guarantees, dead letter queues |
| 4 | Brokers and technologies | RabbitMQ, Kafka, ActiveMQ, AWS SQS/SNS, Azure Service Bus, MQTT |
| 5 | Patterns and trade-offs | Router, translator, aggregator, idempotent receiver, benefits and challenges |

Each lesson ends with two multiple-choice questions. Choosing an answer locks the question, marks the right answer and shows a short explanation.

### Progress

Completed lessons are stored in the browser's `localStorage` under `mw-done`. The theme choice is stored under `mw-theme`. Nothing is sent to a server. Progress is per browser and per device, and "Reset progress" clears it.

## Editing content

### Lessons and quizzes

Lessons live in the `MODS` array in the script at the bottom of `index.html`. Each entry has:

```js
{
  t: "Lesson title",
  html: `<p>Lesson body as HTML</p>`,
  qs: [
    { q: "Question text", o: ["Option A", "Option B", "Option C", "Option D"], a: 1, w: "Explanation shown after answering" }
  ]
}
```

`a` is the index of the correct option, starting at 0. Add or remove entries to change the number of lessons; the list, progress bar and counts update on their own. The stat cards in the hero ("5 lessons", "10 questions") are plain text and need editing by hand.

### Links

Search `index.html` for these and replace the URLs:

| Resource | Address |
| --- | --- |
| Slides (Canva) | `https://canva.link/gyuo04zjmwz34q6` |
| Activity form | `https://forms.gle/nDKTHRd5d6tEcfvu6` |
| Activity sheet | `https://docs.google.com/spreadsheets/d/1mEWTRSK7HFnzGr3VrwH_AC_vNK3HHKld-MtMTkTpAMs/edit?usp=sharing` |
| Report document | `https://docs.google.com/document/d/1NXvl1VcJyNEfU0NkH64s0UPINRORkwKX1_DDBewD168/edit?usp=sharing` |

The links open in a new tab. Visitors need access to each Google or Canva file, so keep their sharing set to "Anyone with the link".

### Colours and fonts

Change the CSS variables at the top of the `<style>` block. See `design.md` for the full token list.

## Deployment

The site is served by GitHub Pages from the `main` branch, root folder.

To publish a change:

```bash
git add -A
git commit -m "Describe the change"
git push
```

Pages rebuilds in about a minute.

To deploy elsewhere, upload `index.html` to any static host. No configuration is needed.

## Browser support

Current versions of Chrome, Edge, Firefox and Safari. The page uses CSS `color-mix()` and `backdrop-filter`.

## Known limits

- The lesson text was written from general knowledge of the topic and may not match the wording of the Google Doc report. Edit `MODS` to align them.
- Quiz scores are not recorded. Only completion is saved.
- The site cannot check whether a visitor submitted the Google Form.
