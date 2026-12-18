# Realistic Mini Dramas: VideoExpress Workflow v1.2.0

Paste one prompt, name a topic and pick a style. Your AI agent then builds a **fast-paced 9:16 mini drama** for TikTok, Reels and Shorts inside [VideoExpress](https://app.videoexpress.ai/). It writes the script and storyboard, creates consistent characters, generates every shot, **cuts the dead air** on the timeline and exports a 1080×1920 MP4.

![Realistic Mini Dramas](assets/thumbnail/thumbnail-1200x630.png)

**Community page:** [Realistic Mini Dramas Workflow](https://community.dualup.com/@videoexpress/workflows/realistic-mini-dramas-workflow)

## Quick start (2 minutes)

1. **Sign in** to https://app.videoexpress.ai/ (or sign in when the agent asks).
2. Open a **new chat that can operate a browser**:
   - **ChatGPT desktop app (Mac/Windows, recommended):** first set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu. Without it the browser automation can't start. The prompt's first message walks you through this. Pick **Work** where Chat and Work are separate tabs; ChatGPT uses its **built-in browser**. There is no separate "Agent mode" any more. See [CHATGPT_SETUP.md](CHATGPT_SETUP.md).
   - **ChatGPT on the web:** it uses its **cloud browser**, which has its own session, so you may need to sign in to VideoExpress inside it.
   - **Codex with browser control:** open this repo and ask it to follow `PLAYBOOK.md`.
   - **Claude:** Claude in Chrome, or the Claude desktop app's built-in browser
3. **Paste the short prompt** from [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) (everything below the line, about 5,900 characters). It tells the AI to open the full [PLAYBOOK.md](PLAYBOOK.md) from this public repo in its browser. No GitHub login is needed. The playbook's last line is an END OF PLAYBOOK marker; if the page comes back cut off, the AI loads the same text as four part files (listed at the top of `PLAYBOOK.md`). Don't put either prompt in ChatGPT's Custom Instructions (too long).
4. Answer the one question (or fill in the Topic/Style lines at the end of the prompt):
   - **Topic:** e.g. "A bride finds out her groom is her sister's ex"
   - **Style:** **Realistic**, **3D**, **2D**, or anything else (anime, claymation…)
   - *(optional)* a reference video link, and a length (default 45 s)
5. Wait. The agent produces, trims, saves and exports, posting a short checkpoint at least every five shots, then reports the video's real status (delivered with the download link, export queued, or not finished and why).

There's no audit, no preflight and no approval step for routine work. The agent asks you to take over the browser only for a sign-in, a verification or VideoExpress's one-time Terms screen, and tells you if credits run out. It never asks for passwords or codes in chat, and never accepts terms or buys anything for you. If a session stops, paste its last checkpoint into a new chat and it resumes.

## How it works

| Stage | What the agent does in VideoExpress |
|---|---|
| Script and storyboard | Hook-first story, about 3 s per shot (45 s ≈ 15 shots), 8-word lines max, twist at ~70% |
| Characters | Character Bible plus a saved chest-up portrait per character, used as the **Reference Photo** (close shots use an upper-body character line so they don't come out full-body) |
| Style routing | **Realistic** → *Create Video From Prompt*, Image Type **Photorealistic (Cinematic)**, Creative mode **off**. **3D / 2D / other** → Image Type 3D / 2D / Other with **Use Creative mode on** |
| Shots | Image first, then video. 4 s clips (5 s with dialogue), motion from frame 1, no music, public gallery off |
| Caption check | Every spoken clip scrubbed for burned-in letters; an affected shot is regenerated once |
| Edit | **New** (≡ menu), canvas **Vertical 9:16**, clips placed in order on track 1 with **Auto Align Clips** |
| **Dead-air trim** | Every frozen or silent head and tail cut out (Cut + Delete, or edge drag at a measured pixels-per-second scale), gaps closed |
| Export | First **Save** names the project; **Export Video** → High / FullHD 1080×1920 / MP4 → **Create**, with the link from **My Videos** |

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D-style test, two shots, in 9:16 and 16:9, from character image to saved projects and exports). Not yet verified live with this playbook: a full-length drama and the Realistic style.

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste.** Short, and loads PLAYBOOK.md from GitHub. Also what goes on the community page |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub. Edit this to update every user at once. Also published as four part files under `playbook/` for chats that cut long pages off |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | **ChatGPT:** the Full access setting it needs, the routes (desktop app, cloud browser, Project, Codex) and where each prompt goes |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | A shortened playbook (about 11,900 characters) to paste or keep as a Project file, as a backup when GitHub is unreachable |
| [examples/](examples/) | Complete storyboards (Realistic, 3D, 2D) with every prompt written out |
| [skills/realistic-mini-dramas/](skills/realistic-mini-dramas/) | Agent Skill version with the VideoExpress UI map and pacing/trim guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: "run nothing, use the browser" |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Why v0.3 failed in ChatGPT/Codex, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How to put this version on GitHub |

## Make a ChatGPT or Claude Project (optional)
Create a Project, add [PLAYBOOK.md](PLAYBOOK.md) as a Project file, and put a short loader in its instructions (the text is in [CHATGPT_SETUP.md](CHATGPT_SETUP.md)). Then each new chat in it only needs `Topic: … Style: …`. Custom GPTs are being retired, so don't build one for this workflow.

## Good to know
- Each image and video generation uses your VideoExpress credits. A 45 s drama is about 15 images plus 15 videos, plus a few retries.
- VideoExpress renders up to 5 videos in parallel. The agent waits and retries automatically when the cap is hit.
- AI video can still drift (a face changes, an extra word gets spoken). The Character Bible plus Consistent Character keep that to a minimum.
- VideoExpress hosts exports in **My Videos** for up to 50 days.

See [CHANGELOG.md](CHANGELOG.md) for what changed.
