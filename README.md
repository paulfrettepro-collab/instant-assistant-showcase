# Instant Assistant

**A floating AI assistant for macOS, one keystroke away. Native Swift, resident in memory, sub-second to the first word.**

A descriptive showcase (the production code is private) of the newest brick, added in August 2026, of a larger [personal AI system](https://github.com/paulfrettepro-collab/personal-ai-system-showcase) I build and operate daily. Where the system handles long-running, delegated work, this assistant handles the opposite: the five-second question you ask forty times a day.

## What it does

- A hotkey opens a translucent panel above every app. The same hotkey closes it. Enter sends; the answer streams into the same panel.
- Escape cancels a running generation; a second Escape closes the window.
- Each opening starts a fresh conversation. Everything is appended to a monthly Markdown journal, so nothing is lost and nothing lingers.
- Voice dictation, file attachments (drag and drop or paste), web search, and slash commands for the frequent verbs: reformulate, translate, fix grammar, shorten, explain.
- The window remembers its position. No dock icon, no browser tab, no context switch.

## The design rule: latency is the feature

The whole tool exists to remove friction, so latency is treated as the number one requirement, and it is measured:

- **0.4 to 0.8 seconds to the first word** (end-to-end time to first token) on the default route, median over repeated short questions, measured on the machine it runs on.
- A self-test binary measures the full path (router, provider, streaming) so any regression is treated as a bug.
- Text rendering is paced by the display refresh rather than network packet arrival. Measured effect: the stream went from bursts of 4 to 34 characters every 32 to 166 ms to a steady 1 to 4 characters every 8 ms. The text reads as calm typing instead of stuttering blocks.
- Continuous animations run on Core Animation, not SwiftUI. Measured effect on the waiting indicator: about 9 percent of a CPU core in SwiftUI, about 1.5 percent once ported to a CALayer. The lesson generalizes: measure the UI, not just the model.

## Routing without a router model

The assistant picks a model tier per request, locally, with zero network calls for the decision itself:

- A heuristic router classifies the request: instant text transforms, default questions, code and long questions, deep analysis, web-need, vision when an image is attached.
- Each class maps to a different tier (small and immediate, mid-tier default, deep reasoning, web-search variant), across OpenAI models plus Claude through Claude Code. Any tier can be forced by hand.
- Two safety nets: an answer that admits ignorance, or claims it has no web access, automatically re-runs the request with web search.

### Why definitions go to the web

The routing choice I care most about came from a measurement. Asked to define a misspelled version of MESORE, the French equivalent of BATNA, two of the three models I tested across price tiers each invented a confident, plausible, different definition, with zero expressed doubt; the most expensive one admitted ignorance and guessed the right term. Hardening the prompt did not stop the inventing ones. Only web search returned the verified meaning, with a source.

So definitions, acronyms and anything perishable route to web search by default, and a vocabulary question costs 1 to 3 seconds instead of 0.7. That trade is accepted, and documented, because a fast wrong answer is worse than a slow right one.

## Models change only on evidence

The assistant never switches models silently: a newer model is not automatically faster or better for this exact usage, and a silent change would alter answers without explanation. Instead it checks the catalog weekly and signals when something newer exists. A measurement script then benchmarks the candidates on latency and a set of control questions, and recommends a change only when the numbers support it. Configuration is versioned and migrated, with the previous version kept next to it.

## Where the data goes

This tool deliberately trades sovereignty for speed: prompts, attachments and voice input go to hosted models. The monthly journal stays on the machine. Its sibling, [Local-First Dictation](https://github.com/paulfrettepro-collab/local-first-dictation-showcase), makes the opposite trade for system-wide dictation. In this ecosystem that choice is made per use, not once.

## What it is not

- Not a chat app with history and accounts: conversations are deliberately ephemeral, with a plain-text journal as the only trace.
- Not a product; it is tuned for one user's workflow on one machine.
- The heuristic router will never catch every phrasing. Forcing a route by hand stays one keystroke away, by design.

## About

Built and operated by **Paul Fretté**, AI adoption and data engineering consultant (Nantes, France), as part of a [self-improving personal AI system](https://github.com/paulfrettepro-collab/personal-ai-system-showcase).

- LinkedIn: [linkedin.com/in/paul-frette-20a74b110](https://www.linkedin.com/in/paul-frette-20a74b110)
- Live demo on request.

---

© 2026 Paul Fretté. All rights reserved. This repository is a descriptive showcase; no license is granted for reuse of its content. The production codebase is private.
