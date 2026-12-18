<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 3 of 4 (Sections 5–6): Realistic Mini Dramas

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 5. GENERATE EVERY SHOT (S01 → S[N], in order)

**Ledger:** update the progress ledger (Section 2d) after each accepted generation (`S07 → generation ID, submitted`), and post a checkpoint in chat at least every five shots and after the last shot.

The dialog **remembers the previous shot's values and can reset checkboxes**, so set every field every time. Leave **Use from Library** and the **Multi-Shot** toggle alone.

For each shot:

1. If the dialog is closed: **Create with AI** → **Create Video From Prompt**.
2. Click **Vertical 9:16** and re-read that it is selected. If a **Warning** box appears ("Your video will be created in the original aspect ratio of your image..."), a wide image is still selected: click **Close**, then make new images with **Create Image**; never reuse a wide start image.
3. **Image Type** → per Section 3.
4. **Use Creative mode** → ON or OFF per Section 3.
5. **Automatically enhance my image prompt** → **OFF**, so your character text isn't rewritten.
6. **Use Consistent Character** → ON if you made character images in Section 4 and one of those characters is in this shot; otherwise OFF. Set the slots for this shot (they can keep the previous shot's images, so empty or swap them with the trash icon on a thumbnail): **Reference Photo** = the main character in the shot, **Reference Photo 2** = a second character, or empty. Fill a slot with **Reference Photo** → **Select Image** → **My AI Images** → the character image → **Choose**. Picker facts: single-click a folder to open it (a double-click can close the picker); the first click on **Reference Photo** may only scroll it into view, so click again; if the picker shows "Empty." click **Back**; images sort Newest first and are captioned with the first words of their prompt, not a name you chose. One reference per character in the shot; a third character is held by their Character Bible line only. **Use from Library** is not for characters.
7. **Lipsync HD Video** → OFF. **Narration Video** → OFF. The video prompt creates the dialogue and sound natively.
8. **Image Prompt** → select all, delete, then type the shot's image prompt (template in Section 6). Before every new Create Image, re-read the Image Prompt box and check it holds this shot's full prompt (beginning and ending).
9. **Video and Audio Prompt** → select all, delete, then type the shot's video prompt (template in Section 6). It must begin with the shot tag, e.g. `S07 —`. The Media Library titles each clip by this text, and that's how you find clips later. The same tags recur in every drama the user makes, so later you match clips by shot number, the generation ID in the ledger and this production's creation time (Section 7a), never by tag alone.
10. **Advanced Mode** → ON. Then:
    - **Automatically enhance my video prompt** → check it is unticked (it usually shows unticked once Advanced Mode is on; click it only if it is ticked)
    - **Video Only (No Sound)** → OFF
    - **Manual Video Length, sec** → ON, then set the slider to **4** (no dialogue) or **5** (dialogue). The slider runs 3 to 10 in steps of 1 and shows **5** when the box is first ticked; it keeps its last value between shots while the dialog stays open, so a silent shot after a dialogue shot still reads 5. Set it and re-read the value before every **Create Video**. To set it: click the slider, then press Arrow Left/Right until it reads 4 or 5, or drag it.
11. **Share this in the public gallery** → **uncheck it**. It is ON by default and turns back on when the dialog reopens.
12. Click **Create Image**. It takes about 30 to 55 s. Two images come back in a carousel at the TOP of the dialog (scroll the dialog up to see them). Click the better one so it shows the ✓ and is the selected image. Never click **Create Video** before one of this shot's new images shows the ✓.
13. Glance at it for 2 seconds. Regenerate it ONCE only if it's clearly broken: wide instead of tall, a close-up that came out full-body (check the prompt used the upper-body character line and the mid-chest framing sentence from Section 6 first), wrong number of people, wrong style, mangled face or hands, wrong character. Otherwise keep it.
14. Scroll the dialog down if needed and click **Create Video** ONCE.
15. Read the result:
    - Toast *"Your video will appear in your Media Library…"* and/or *"Video: <id>"* → success. Write `S## → id, submitted` into the ledger now.
    - *"You can generate up to 5 AI videos in parallel…"* → nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min), then click **Create Video** once more. After four tries with no progress, mark the shot `blocked` in the ledger and follow Section 9.
    - No toast, a timeout, or you are not sure the click registered → do NOT click again yet. Open **My AI Videos** (Media Library), look for a new card with this shot number created just now, and check the ledger. Resubmit only if nothing was created.
    - Login, verification, Terms, payment or upgrade screen → see Section 9.
16. Do NOT wait for the video to render (in the live test, four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes). When a video finishes, a toast "The generation of your AI Video has been successfully completed." with **Show me** appears; it can stay about 10 seconds and cover the top of the editor's ≡ menu, so wait for it to go or close it before clicking menu items. Go straight to the next shot: overwrite the prompts and re-check the settings (steps 2–11). After the last shot, post a checkpoint and go to Section 7. Close the dialog only if you must, using the top-right **X**, because the "Close" button is unreliable.

## 6. PROMPT TEMPLATES (fast-paced by design)

### Image prompt = the first frame of the shot
```
[Style tag] [Framing: extreme close-up / close-up / medium / wide / over-the-shoulder], vertical 9:16 composition. [Character Bible line for each visible character, verbatim: the upper-body line for extreme close-up, close-up and over-the-shoulder; the full line for medium, medium-wide and wide][ Close shots only: Framed from mid-chest up, legs and feet out of frame.], [exact pose at the instant the action begins, already mid-motion], [screen position: left/right/center], [eyeline]. [Location], [time of day], [lighting: direction + color]. [Key props and how many]. Dynamic composition, subject fills the frame.
```
Show the character already in motion or mid-emotion. No neutral standing poses.

**Framing and wardrobe:** in an extreme close-up, close-up or over-the-shoulder shot, use an upper-body version of the Character Bible line (name, age, face, hair, skin, top, accessories and signature detail only; no trousers, skirt, shoes or boots) and add `Framed from mid-chest up, legs and feet out of frame.` right after the character lines. The full line, outfit included, goes only in medium, medium-wide and wide shots. In the live test (2026-12-18) a close-up prompt that named trousers and boots came out full-body.

### Video prompt = what happens in the clip
```
S[##] — [3–6 word shot cue]. [Style tag] Motion starts on the very first frame: no static opening, no slow start, no fade-in. [Camera: fast push-in / handheld follow / whip pan / snap zoom / locked]. [Character name] [one fast, decisive action]. [If dialogue:] Immediately, within the first half-second, [Name] says, [tone, fast]: "[line, max 8 words]". Only [Name] speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: [1–2 punchy sound effects], [ambience]. No music. No subtitles. No on-screen text.
```

### Pacing rules baked into every prompt
- Use present-tense, high-energy verbs: *slams, grabs, whirls, snaps, lunges, freezes, shoves, rips*.
- Never write *slowly, gradually, pauses, lingers, takes a moment, contemplates, a long beat*.
- The line is spoken immediately, never after a pause.
- The clip ends on the action, not after it.
- Write the closing `No music. No subtitles. No on-screen text.` once. The only extra wording allowed is for a clip that came back with burned-in letters (Section 7a QC): its one regeneration adds `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` right after the spoken line.

### Example (3D style, shot 1 of a 45 s drama)
- **Image:** `Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition. MAYA — 28, sharp cheekbones, brown eyes, black shoulder-length bob, warm olive skin, red leather jacket over white tee, silver hoop earrings. Framed from mid-chest up, legs and feet out of frame. Mid-turn toward camera with eyes wide in shock, holding a cracked phone up to the lens, center frame. Neon-lit apartment hallway at night, magenta and cyan light. One phone. Dynamic composition, subject fills the frame.`
- **Video:** `S01 — Maya sees the text. Stylized 3D animated feature-film look, …, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. Maya whips the phone toward camera, screen glowing. Immediately, within the first half-second, Maya says, sharp and fast: "He's not dead. He's downstairs." Only Maya speaks. The action completes by second 3 and the clip ends on it, with no lingering hold. Keep face, hair, outfit and phone identical to the start image. Sound: phone buzz, sharp breath, distant door slam. No music. No subtitles. No on-screen text.`

END OF PART 3 OF 4. Next: https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md
