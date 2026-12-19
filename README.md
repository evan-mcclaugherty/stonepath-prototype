# Stonepath: a coaching-session prototype

**[Open the live walkthrough](https://evan-mcclaugherty.github.io/stonepath-prototype/)**. It takes about two minutes and points to what to click next.

Stonepath is a tablet app concept for a coaching practice. Clients check in before and after each session, record what came up, and watch their progress take shape as a blueprint. The guide gets a private view of every session side by side.

The client is a real small business. "Stonepath" is a made-up name, the tagline is changed, and every person and number shown is sample data.

## How it was built

1. **Requirements call.** A recorded conversation with the client about what they needed.
2. **Transcript to requirements.** I worked through the transcript with Claude to pull out the requirements and the open questions.
3. **Interactive mockups.** Six tablet screens, built with Claude as working mockups rather than static pictures: the scales, symbol tiles, drawing pad and options all respond.
4. **Walkthrough.** The mockups were turned into this single page with a guided tour, so anyone can click through it without installing anything.

## The six screens

| Screen | What it does |
| --- | --- |
| The blueprint | Draws a client's sessions as a path from where they began toward their intention, with the latest change and recurring symbols beside it |
| Check-in | Three questions on a 0 to 10 scale, answered before and after a session, plus symbol tiles to pick from |
| Session capture | A drawing pad, a free-text message, quick tags, and one question about whether the intention still fits |
| Client recap | The headline change, the trend across sessions, what the client brought back, and a question to sit with |
| Guide's view | Every session side by side, patterns across them, private notes, and a flag for a therapist referral |
| Make it yours | The client names their blueprint and picks the table, paper and stones |

## Design decisions

- **Taps over typing.** Every check-in answer is one tap. The symbol tiles ask for no words at all.
- **Before and after on the same scale.** After a session, a dashed ring marks where the client walked in, so the change is visible while they answer.
- **Two audiences, two views.** The client sees an encouraging picture of their progress. The guide sees the raw pattern, keeps private notes, and can flag a client for a referral when something is beyond coaching.
- **A physical metaphor.** The blueprint is drawn as a sheet of paper held down by four stones on a table, and clients can make that table their own.
- **Sample data is labeled.** The screens that show a client's history carry a sample-data label.

## One problem and how it was solved

The mockups were made in a design canvas. Each screen is a template with placeholders and a small logic class, which only runs inside that canvas. It could not be hosted as a plain web page.

Rewriting six screens by hand would have risked drifting from the original designs. Instead, `index.html` includes a small renderer, about 120 lines, that reads the original templates directly. It understands `{{ value }}` placeholders, repeat and conditional blocks, and click handlers. When a screen's state changes it updates only the values that changed, so typing in a field or drawing on the pad is never interrupted by a redraw.

The tour is a separate layer on top. Each step names a screen and the element to spotlight, and three steps wait for a real tap before moving on.

## How it is put together

- `index.html` is the whole project: one file, no build step, no dependencies beyond web fonts.
- Each screen is a `<template>` block. Its behavior lives in the `LOGIC` section.
- `mountScreen` is the renderer. `STEPS` and `Tour` are the walkthrough.

To run it locally, open `index.html` in a browser.

## What is not built

- Nothing is saved. There is no backend, sign-in or client record, so a reload resets everything.
- The "Print for my tube" button is not wired up.
- On a phone you get the tablet layout scrolled sideways. It is designed for a tablet or larger.

Built by Evan McClaugherty with Claude.
