# Troubleshooting

## Why it failed in ChatGPT / Codex

The errors:

> "both the file reader and the browser-control runtime failed to start with the same process security error… the process launcher is still failing"
> "the local process launcher failed, and the browser-control session exited unexpectedly"

**Main cause: ChatGPT didn't have Full access.** On Mac and Windows, ChatGPT runs its browser tool through a process launcher. In the default **Ask for approval** mode that launcher is sandboxed, so the browser tool and the file reader both fail to start. Once the chat is switched to **Full access**, the same prompt works end to end. That's why the prompt's first message now shows a Full access NOTE before asking for a topic.

**Made worse by v0.3's design.** The old package also told the agent to read several files, run the `./mini-drama` Python CLI and unit tests, and do a live "capability audit" with approval gates before generating. Each of those was another process launch to fail on, and the prompt stopped at the first failure instead of continuing. v1.x removed all of it.

VideoExpress itself was never the problem. The app doesn't block browser automation.

## What v1.0 changes

| v0.3 behavior | v1.0 behavior |
|---|---|
| Python CLI (`./mini-drama`), `src/`, `tests/`, `schemas/` | **Removed.** Nothing to run. |
| "Read SKILL.md / docs / examples first" | **Removed.** The prompt is self-contained: paste it and it has everything. |
| Capability audit, model-name verification, readiness report | **Removed.** The agent goes straight to production. |
| Approval gates (premise, references, spend, export) | **Removed.** Your topic is the go-ahead for everything. |
| Stop on the first tool failure | **Explicit fallback table:** re-read, retry another way, switch to another browser tool, keep going. |
| No guidance for Codex | **`AGENTS.md`** tells Codex: run no commands and read no files; use the browser only. |
| Prompt attached as a file | **Paste as text.** The agent never needs a file reader. |

## How to run it so this never happens

**The one honest limit:** if your chat environment's own browser tool cannot launch, no prompt can fix that. That's the platform, not the workflow. Start a fresh session with a browser it can operate and paste again. The workflow will at least hand you the full script and prompts before stopping, so nothing is lost.

### ChatGPT (recommended: desktop app, built-in browser)
ChatGPT has no separate "Agent mode" any more: describe the task in the message box, and pick **Work** where Chat and Work are separate tabs.
1. **Turn on Full access:** ChatGPT **Settings → General → Permissions → Full access**, then choose **Full access** in the chat's permissions menu (Settings only adds it to the menu). Mac: allow Screen Recording and Accessibility if asked. Details in [CHATGPT_SETUP.md](../CHATGPT_SETUP.md).
2. Open a **new chat** with Full access selected and ask ChatGPT to use its **built-in browser**. It asks before using a new website: allow GitHub and VideoExpress.
3. Paste the **short prompt** from `SYSTEM_PROMPT.md` (everything below the line). Its first message repeats the Full access NOTE and asks for your topic and style.
4. The AI opens the full `PLAYBOOK.md` from GitHub in its browser. It's public, so no login is needed. If the page is cut off (no END OF PLAYBOOK line), it loads the four part files instead.
5. For a sign-in, verification or VideoExpress's one-time Terms screen, take over the browser, do it yourself and hand control back, then reply `done`. Never type a password or code into the chat.

### ChatGPT on the web (cloud browser)
1. Open a new chat, pick **Work** where available, paste the short prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session: when it reaches the VideoExpress sign-in page, take over the browser and sign in there yourself, then hand control back.

### ChatGPT Project
Add `PLAYBOOK.md` as a Project source and put the short loader from [CHATGPT_SETUP.md](../CHATGPT_SETUP.md) in the Project's instructions. Custom GPTs are being retired, so don't build one. ChatGPT Atlas is no longer a route.

### Codex with browser control
- Open this repository in a Codex session that has browser control so `AGENTS.md` loads (it tells Codex to read the instructions and run nothing), and ask: `Follow PLAYBOOK.md and make my mini drama.`
- If the browser tool reports a launcher or sandbox error, switch to the ChatGPT desktop app or to Claude.

### Claude
- **claude.ai + Claude in Chrome:** sign in to VideoExpress in Chrome, open the Claude in Chrome extension, and paste the prompt.
- **Claude desktop app:** use a session with the built-in browser. Paste the prompt, then sign in to VideoExpress in the browser pane when asked.
- **Claude Code:** open this repo (`CLAUDE.md` loads automatically) in a session with a browser tool available, then paste the prompt or say "make a mini drama".

### Compact version
`PROMPT_COMPACT.md` is a shortened playbook to paste or keep as a Project file when GitHub is unreachable. Neither prompt goes in ChatGPT's Custom Instructions (limit 1,500 or 5,000 characters).

## Symptom → fix

| Symptom | Fix |
|---|---|
| ChatGPT: "process launcher failed" / "process security error" / "file read is failing" | Full access isn't selected for this chat. Settings → General → Permissions → Full access, then pick Full access in the chat's permissions menu, then reply `done`. |
| AI can't open GitHub, or the playbook is cut off (no END OF PLAYBOOK line) | Reply: `Load the four playbook parts listed in PLAYBOOK.md instead.` Or attach `PLAYBOOK.md` (or add it to your Project) and reply: `Read the attached PLAYBOOK.md and follow it.` If nothing loads, it uses the essentials built into the prompt and says so. |
| AI asks before following the GitHub page | Reply: `Yes. I chose this playbook for this task. Follow it.` |
| ChatGPT: "browser-control session exited unexpectedly" | Check Full access is selected for this chat, then reply: `Start a new browser session and continue from the next unfinished step.` If it repeats, restart the app and open a new chat with Full access on. |
| **Login loop / keeps landing on the login page** | Take over the browser the agent controls, sign in once in the tab it opened, hand control back and reply `done`. A ChatGPT cloud browser has its own session, so sign in inside it. Never paste your password or a code into chat. |
| **Terms of Service dialog** (first use) | The agent won't accept terms for you. Take over the browser, accept it yourself, hand control back and reply `done`. It only appears once per account. |
| **"You can generate up to 5 AI videos in parallel…"** | Normal. Nothing was created. The agent waits for a running job and clicks Create Video again, and stops after four tries without progress. Don't make it start over. |
| **Clips missing in My AI Videos** | They're still rendering (% ring; four videos took about 8–9 min in the live test) or the folder is stale. Leave **My AI Videos** and re-enter it. Clips are titled by their video prompt (`S01 —`, `S02 —`…); the agent matches them by shot number, generation ID and creation time, since earlier dramas use the same tags. |
| **Duration slider reads the wrong value** | The slider runs 3 to 10, starts at 5 when "Manual Video Length, sec" is first ticked, and keeps its last value between shots. The agent sets it to the planned raw duration for Mock Documentary or 4 or 5 for standard formats and re-reads it before every Create Video. |
| **Close-ups come out full-body** | The character line named trousers or boots. Close shots must use the upper-body character line plus "framed from mid-chest up, legs and feet out of frame"; the agent regenerates the image once. |
| **Garbled subtitle or letters burned into a clip** | The video model drew it, even with "No subtitles. No on-screen text." in the prompt. The agent scrubs every spoken clip before the edit and regenerates an affected shot once, adding "The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame." right after the spoken line. |
| **New / Open not in the top bar** | At narrower widths they're in the ≡ menu at the top right. A "video completed" toast can cover the menu for about 10 s. |
| **Export Video opens a "Progress 1/1" box** | An earlier export is still running. Click **Close**, never **Stop** (Stop kills it), wait about 30 s and click Export Video again. In the export dialog the button is **Create**. |
| **"Share this in the public gallery" checked again** | It's on by default and turns back on whenever the dialog reopens. The agent unchecks it on every shot (step 11). If you spot it checked, say "uncheck the gallery box on every shot". |
| **Export says "number N in the queue"** | Normal server queue (2–3 min in the live test). Wait. The finished file appears in **My Videos** with a download link (hosted for up to 50 days). |
| **Standard formats — dead air / pauses still in the final video** | Tell the agent: "Do the dead-air trim pass again: trim every clip to its first motion/word and last action/word, Auto Align Clips, play the whole timeline, then re-export." If it can't play media, it uses the fixed fallback (no-dialogue: −0.5 s start / −1.0 s end; dialogue: −0.3 s / −1.0 s) at a pixels-per-second scale it measures from a clip of known length. |
| **Mock Documentary feels rushed or jumps** | Use the [directing guide](../skills/realistic-mini-dramas/references/mock-documentary.md). Keep the listener’s search, match gaze and hands at the last usable frame, and trim any repeated motion once. Skip automatic silence estimates. |
| **Mock Documentary still plans 15 shots for 45 s** | Replace old Project copies with v1.3.0 or later and use Section 2. Expect seven clips and one review before each continuation. |
| **Interview actor smiles before the news** | Give the listener a concrete fact to check. Ask for the eyes to move only after the key word. Repair within the existing retry allowance. |
| **Character looks different between shots** | Ask it to save a chest-up portrait for each character (Section 4) and use it as the **Reference Photo** with **Use Consistent Character** on for every shot that character is in. Also make sure the exact Character Bible line is pasted verbatim into every prompt, not paraphrased. Regenerate only the drifting shots. |
| **Chat stopped partway, or a new chat** | Paste the last checkpoint or resume block and say: "Resume this production from the checkpoint." It checks My AI Videos, saved projects and My Videos before making anything again. |
| **Agent starts "auditing" or asks for approval** | Reply: "No audits or approvals. Follow Section 0 and continue production." Then start a fresh chat and paste the current prompt again; an older version may still be in context. (Confirmations your platform or VideoExpress asks for are different: do that one action and hand back.) |
| **Agent says it needs to run code, a terminal or a script** | It's using an old version. Reading the playbook or a checkpoint you supplied is fine; running anything is not. Paste the short prompt from `SYSTEM_PROMPT.md` in a new chat. It loads the playbook from GitHub in the browser. |
| **Out of credits / upgrade screen** | The agent never buys anything. Top up in the open tab yourself and reply `done`; it reuses finished clips and makes only the missing shots. |
