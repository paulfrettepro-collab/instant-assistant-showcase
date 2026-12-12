# Instant Assistant

**I wanted to check a sentence without losing my place in the document.** I built a floating Swift panel for macOS. I can ask a question by voice or text, watch the answer appear and close the panel to resume writing.

## What I measured

For a writing assistant, the first useful word matters more to me than the time the last paragraph takes to finish. I measured both in December 2026 on my Mac, with the assistant already open.

| Test | Result |
| --- | --- |
| 12 short questions, default model | Median of 0.93 seconds to the first word and 1.47 seconds to the complete answer |
| 10 French spelling and grammar questions | The default model made no errors on this set. A faster alternative made four. |

I kept the more accurate model. The alternative saved just 0.05 seconds to the first word. These are small tests on my setup. Web searches can take several seconds longer.

## What runs on the Mac

The panel handles keyboard input, local speech transcription and the choice of model. It displays the answer in step with the screen refresh so that incoming chunks read smoothly. I can select a local model. When I use a hosted model, the provider receives the prompt and any submitted attachments.

For voice input directly into another app, I use [Local-First Dictation](https://github.com/paulfrettepro-collab/local-first-dictation-showcase).

[Personal AI System](https://github.com/paulfrettepro-collab/personal-ai-system-showcase) · [Request a demo](https://www.linkedin.com/in/paul-frette-20a74b110/)

© 2026 Paul Fretté. All rights reserved. This repository is a descriptive showcase. No license is granted for reuse of its content. The implementation is private.
