# Changelog

## 1.3.0 (2026-12-20) — Mock Documentary

- Added an opt-in interview format based on a study of [Victor Banya’s Eschaton](https://postfolio.so/victorbanya/work/eschaton-mock-documentary). Standard fast dramas retain their existing timing.
- Added a [directing guide](skills/realistic-mini-dramas/references/mock-documentary.md) and [The Sound Archive](examples/mock-documentary-the-sound-archive.md), an original 45-second production with two portraits, seven prompt pairs and an edit plan.
- Added serial review, last usable frame continuity, meaningful reaction holds and optional landscape framing. Updated the agent instructions, both prompts, split playbook, setup, community copy and reference material.
- No new live VideoExpress run. The earlier two-shot 3D check applies only to the workflow described in 1.2.0.

## 1.2.0 (2026-12-18): live-test corrections and today's ChatGPT

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D-style test, two shots, in 9:16 and 16:9, from character image to saved projects and exports). Not yet verified live with this playbook: a full-length drama and the Realistic style.

### Corrected from the live test
- **Top bar and ≡ menu:** at narrower widths the top bar shows only Save, Export Video and My Videos; **New** and **Open** are in the ≡ menu at the top right. The agent clicks only New and Open there.
- **Saving:** after **New**, the first **Save** opens a **Save project** dialog with a **Project name:** field, so it names the project (`[Title] – Mini Drama`). **Save Project As** is used only if its arrow is visible and a name must change.
- **Canvas:** it has no fixed default after New, so the agent always clicks **Vertical 9:16** before dragging clips.
- **Export dialog:** File name (prefilled), Quality, Resolution, Format; defaults were already High / FullHD / mp4 (still checked). The button is **Create**, not "Export". Toast: "number N in the queue".
- **Progress 1/1 box:** Export Video can open it for an earlier export. Click **Close**, never **Stop**, wait about 30 s, click Export Video again.
- **My Videos** opens as a dialog with Play, Download and Delete per row; never Delete.
- **Hosting:** VideoExpress hosts files for up to **50 days** (was "40 days").
- **Length slider:** runs 3 to 10 and starts at **5** (not 10) when first ticked; it keeps its value between shots, so it is set and read back every time.
- **Advanced Mode:** "Automatically enhance my video prompt" usually shows unticked: the step is "check it is unticked".
- **Image Prompt** is not shortened by the app after Create Image; the claim is removed. The agent still checks the box holds the shot's prompt.
- **Picker:** single-click a folder (a double-click closed it); the first click on Reference Photo may only scroll it into view; "Empty." → Back; images sort Newest and are captioned by their prompt's first words. Use from Library and Multi-Shot are left alone.
- **Create Image returns two images** at the top of the dialog; the agent clicks one (check mark) before Create Video. Save Image is the floppy icon on hover; the first toast may show an empty category.
- **Timings:** start images 30–55 s; four videos rendered in about 8–9 min; exports 2–3 min. Clips in My AI Videos are titled by their shot tag.
- **Timeline:** the first clip snaps to 00:00, later clips land where dropped, so **Auto Align Clips** always runs. Each Zoom in doubles the scale (about 20 px/s default, 160 px/s after three), so the old fixed "40 px/s" is gone: measure pixels per second as a clip's width ÷ its known length.
- **Blind trim arithmetic:** dialogue clips lose 0.3 s and 1.0 s (leaving 3.7 s), silent clips 0.5 s and 1.0 s (2.5 s); a 45 s drama lands near 50 s, accepted so no word is cut. Trims are reported as approximate.
- **Close-ups came out full-body** when the character line named trousers and boots. Character portraits and every close shot now use an upper-body line plus "framed from mid-chest up, legs and feet out of frame"; the full line only in medium and wide shots. A portrait that is not chest-up is regenerated once.
- **Burned-in captions:** a spoken clip came back with a garbled subtitle drawn in. A caption check now scrubs every spoken clip before assembly and regenerates an affected shot once, adding "The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame."
- **Completion toast** can cover the ≡ menu for about 10 s; the agent waits or closes it.

### ChatGPT compatibility
- Today's ChatGPT routes: the desktop app's built-in browser (recommended, **Work** where Chat and Work are separate), the cloud browser on the web, a Project with `PLAYBOOK.md` as a source, and Codex with browser control. Agent mode, Atlas and custom GPT routes are removed. Neither prompt goes in Custom Instructions.
- `PLAYBOOK.md` ends with an END OF PLAYBOOK marker; if it is cut off, the agent loads four part files (`playbook/part-1` to `part-4`).
- The agent may read supplied copies of the playbook, examples and checkpoints (chat, Project or repository); still no shell commands, scripts or installs.
- New PLAYBOOK subsection **2d**: production record, short progress ledger, checkpoints at least every five shots, clip matching by shot number, generation ID and creation time, and a resume block.
- Confirmations: routine creative and production steps need no approval; platform or VideoExpress confirmation and takeover requests are respected. Sign-in, verification and Terms are done by the user taking over the browser. Never passwords or codes in chat; never terms, credits, upgrades, billing or public sharing for the user.
- Retry caps (stop after four tries without progress; check My AI Videos before resubmitting), statuses (submission-complete, edit-ready, delivered) and a delivery message with the real status.
- Prompt sizes: `SYSTEM_PROMPT.md` below the line is about 5,900 characters; `PROMPT_COMPACT.md` is about 11,900. The Full access NOTE is unchanged.

## 1.1.1 (2026-10-23): Full access note first

- **Root cause confirmed:** on Mac and Windows, ChatGPT's browser automation can't start unless the chat is in **Full access** mode (Settings → General → Permissions, then selected in the chat). The earlier "process launcher failed" errors were this, not VideoExpress and not the long paste.
- The prompt's **first message now shows a Full access NOTE** with a 3-step guide (plus Mac Screen Recording/Accessibility) before asking for the topic. Claude and other assistants skip the note.
- Browser/process errors during a run now trigger the same note and a "reply done" wait, then a new browser session.
- `CHATGPT_SETUP.md`, README, troubleshooting, PROMPT_COMPACT and the community page updated to match.

## 1.1.0 (2026-10-23): load the playbook from GitHub

- **`SYSTEM_PROMPT.md` is now a short prompt (about 2,500 characters)** that tells the AI to open the full instructions from GitHub in its browser: `https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/PLAYBOOK.md`, falling back to the github.com page. It's public, so no login is needed. Short enough that ChatGPT keeps it as text instead of turning it into a file.
- **New `PLAYBOOK.md`:** the full instruction set, moved here from the old long SYSTEM_PROMPT. Updating it on GitHub updates every user at once.
- The prompt says which browser to use: the connected external browser if there is one, otherwise the built-in browser, both for reading GitHub and for working in VideoExpress.
- Built-in fallback essentials, so the AI can still produce if GitHub won't load.
- README, CHATGPT_SETUP, AGENTS/CLAUDE.md, the skill, the examples and the community page now point to PLAYBOOK.md.

## 1.0.1 (2026-10-23): ChatGPT paste fix

- **CHATGPT_SETUP.md:** ChatGPT turns long pastes into a file and then fails to open it ("file read is failing", "process launcher failed"). The instructions now go in Project or custom GPT Instructions, and you send a short first message.
- Both prompts now forbid opening "pasted text" attachments or starting local processes, and say how to recover when the browser-control session exits.
- README and troubleshooting point ChatGPT users to the new setup.

## 1.0.0 (2026-10-23): zero-preflight browser workflow

A rewrite that makes the workflow run out of the box in ChatGPT and Claude through browser automation alone.

### Removed
- The Python CLI (`mini-drama`, `src/mini_drama/`), unit tests (`tests/`) and JSON schemas (`schemas/`). In sandboxed agents like Codex, running these tripped the "process security error" that also took down the browser runtime.
- The capability audit, model-name verification, readiness report, approval gates (A/B/C/E), state machine and operation-count limits.
- Instructions to read other repo files before starting.
- Old example packs (`returned-key`, `farmer-zombie`, `-v2`, `-v3-3d`) and the observation docs (`browser-regression`, `capabilities`, `evidence-ledger`, `run-report`). They remain in git history.

### Added / changed
- **Self-contained prompt** (`SYSTEM_PROMPT.md`): paste it as text and it carries everything. Browser only: no code, no terminal, no file reading.
- **Compact prompt** (`PROMPT_COMPACT.md`) for platforms with instruction-length limits.
- **One intake question:** topic, style (Realistic / 3D / 2D / other), an optional reference video and an optional length (default 45 s).
- **Style routing:** Realistic → Image Type *Photorealistic (Cinematic)* with Creative mode **off**. 3D / 2D / other → matching Image Type with Creative mode **on**.
- **Consistent characters through VideoExpress** (+ Consistent Character, then Use Consistent Character on each shot), with a verbatim Character Bible as fallback.
- **Fast-paced generation:** clips are generated at 4 s (action) or 5 s (dialogue). Prompts start motion on frame 1 and end on the action. Lines are 8 words or fewer, with one speaker per shot. S01 is the hook.
- **Mandatory dead-air trim pass** in the VideoExpress timeline before export (2.5–3.5 s per clip, no gaps), with a fixed fallback trim when the agent can't play media.
- **9:16 vertical** is the default everywhere, exported at FullHD 1080×1920 mp4.
- **Never-stop error table:** retry another way, switch browser tool, and ask the user only for login, terms or credits.
- `AGENTS.md` (Codex) and `CLAUDE.md` (Claude Code) say run nothing and use the browser.
- New examples, `docs/troubleshooting.md`, an updated `docs/community-entry.md` and `GITHUB_UPLOAD.md`.

## 0.3.0 (2026-10-23)
- Browser-startup recovery branch, and live-default model policy (a hidden model name no longer blocked).
- Still required an audit phase, approval gates and operation limits, and pointed agents at the local CLI.

## 0.2.0 (2026-10-23)
- Live-tested per-shot recipe (three "Hold the Line" pilots), 5-parallel queue cap documented, thumbnail added.

## 0.1.0
- Initial candidate: four-shot dialogue pilot ("The Returned Key"), dry-run CLI only.
