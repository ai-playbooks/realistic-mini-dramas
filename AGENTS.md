# AGENTS.md

This repository is a **prompt package**. It contains no software.

For Mock Documentary, mockumentary, Eschaton-style or the Eschaton reference link, apply the format rules in PLAYBOOK Section 2 even if intake was skipped. Use [the directing guide](skills/realistic-mini-dramas/references/mock-documentary.md) and [worked example](examples/mock-documentary-the-sound-archive.md) for performance and continuity. Review each take before generating the next and preserve meaningful listening pauses.

## What to do
1. Read `PLAYBOOK.md` (the full instructions) and follow it exactly, starting at **Section 1 (Intake)**. Its last line is the END OF PLAYBOOK marker; if you can't see it, read the four part files listed at the top of `PLAYBOOK.md` instead.
2. Do all production work in the VideoExpress web app (https://app.videoexpress.ai/) with your **browser tool**.
3. You may read the Markdown instructions, examples and production checkpoints in this repository or supplied by the user in the chat. Useful: `examples/` (finished storyboards to imitate) and `skills/realistic-mini-dramas/references/` (UI click map, pacing and trim guide).
4. Post a checkpoint in the chat at least every five shots and after the last shot (PLAYBOOK Section 2d).

## What NOT to do
- Do not run any commands, scripts, tests, installs, linters, Python, Node or shell.
- Do not build, validate, scan or package anything. There is no CLI anymore. Do not read unrelated personal files.
- Do not run a capability audit, readiness check or model verification, and do not add approval rounds: the user's request covers every routine creative and production step with their existing credits.
- Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, then resume from your checkpoint. For sign-in, verification or the Terms screen, ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat.
- Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user.
- Otherwise ask the user only for the Section 1 intake.

## Why
Versions 0.x shipped a Python CLI, unit tests and an audit-first flow. Sandboxed agents such as Codex tried to launch those as local processes. The sandbox refused them with a "process security error", which also took down the browser runtime, and the job stopped before any video was made. Version 1.0 removed all of that. The only tool you need is the browser.
