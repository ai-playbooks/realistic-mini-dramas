# VideoExpress UI map

Observed live in the signed-in editor at https://app.videoexpress.ai/ on 2026-10-23 and corrected from a live test run on 2026-12-18. Labels are shown **bold**, exactly as they appear. If the UI changes, find the control by its visible text and keep going.

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D-style test, two shots, in 9:16 and 16:9, from character image to saved projects and exports). Not yet verified live with this playbook: a full-length drama, Realistic and Mock Documentary.

## Top bar and the ≡ menu (seen live on 2026-12-18)
- At narrower browser widths the top bar shows only **Save**, the orange **Export Video** button and **My Videos**. Wider windows may show more items.
- **New** and **Open** are in the menu button (**≡**) at the top right. That menu also lists My Videos, My Purchases, Public Gallery, Workflows, Edit profile, Tutorials, Support and Log out. Click only **New** and **Open** there, nothing else.
- When a video finishes, a grey toast "The generation of your AI Video has been successfully completed." with **Show me** appears. It can cover the top of the **≡** menu for about 10 seconds: wait for it to go or close it before clicking **New** or **Open**.
- The arrow next to **Save** (**Save Project As** / **Export Project**) may be hidden at narrow widths. It is not needed: on a new project the first **Save** names it (see Save and export below).

## Right sidebar
**Media Library** · **Create with AI** · Import Media / Text to Speech · Text Animations · Filters · Fast Cut · Automatic Captions · Audio Cutter.

## Create with AI → Create Video From Prompt (the generation dialog)
Menu entries include: **Create Video From Prompt** (Image to Video · Lipsync HD · Narrate · Consistent Character, "3.5" badge), Text To Video, First Frame Last Frame, Smart Edit, Stylize Character, Image To Video (Old Algorithm), Lipsync Video (Old Algorithm), Outpainting, Change Aspect Ratio, AI Sound Maker. **Always use Create Video From Prompt.** The "3.5" badge is a version label. It is not a model name you need to check.

| Control | Default | Set it to |
|---|---|---|
| **Landscape 16:9** / **Vertical 9:16** | Vertical | **Vertical 9:16** by default, **Landscape 16:9** for a requested wide Mock Documentary |
| **Image Prompt** (textarea) | keeps last value | select all, delete, type the new prompt |
| **Video and Audio Prompt** (textarea) | keeps last value | select all, delete, type a new prompt starting with `S## —` |
| **Multi-Shot** toggle (next to Video and Audio Prompt) | off | leave it alone (off) |
| **Image Type** (select) | Human | Realistic and Mock Documentary → **Photorealistic (Cinematic)**; 3D → **3D**; 2D → **2D**; other → **Other**. Set it before Creative mode |
| **Use Creative mode** | off | Realistic and Mock Documentary **OFF**; every other style **ON**. Ticking it greys out **Image Type** |
| **Automatically enhance my image prompt** | **on** | **OFF** (it rewrites your character text) |
| **Use Consistent Character** + **Reference Photo** / **Reference Photo 2** | may already be ticked; slots can keep the previous shot's images | ON if a saved character is in this shot, else OFF. **Reference Photo** = the main character, **Reference Photo 2** = a second one, else empty: **Select Image** → single-click **My AI Images** → the portrait → **Choose** (the route used in the live test). Leave **Use from Library** and **Multi-Shot** alone |
| **Lipsync HD Video** / **Narration Video (Choose my Audio)** | off | OFF |
| **Share this in the public gallery** | **ON** | **uncheck** it. It stayed unticked between shots while the dialog stayed open, but turns back on when the dialog reopens: check it every shot |
| **Advanced Mode** | off | **ON** |
| → **Automatically enhance my video prompt** | showed unticked once Advanced Mode was on | check it is unticked |
| → **Video Only (No Sound)** | off | OFF |
| → **Manual Video Length, sec** (slider 3–10, step 1) | **5** when first ticked; then keeps its value between shots while the dialog stays open | ON, then set the slider to the planned raw length for Mock Documentary, otherwise **4** (no dialogue) or **5** (dialogue) and read it back before **Create Video** |
| Buttons | | **Enhance Prompt** (don't use) · **Create Image** · **+ Consistent Character** (fallback save only) · **Create Video** |

### Character reference images (seen live on 2026-12-18)
- The tooltip on Use Consistent Character says: "For best results, please only use close up shots." Make each reference image chest-up: use the character's upper-body Bible line (hair, face, top, accessories only) and add "framed from mid-chest up, legs and feet out of frame". In the live test a prompt that named trousers and boots gave a full-body reference, and every close-up made from it came out full-body too. If the chosen image is not chest-up, regenerate once.
- Save the chosen image with **Save Image** (floppy icon on hover); it lands in **Media Library → My Media → My AI Images**. **+ Consistent Character** is the fallback if Save Image is missing; it also saves to My AI Images. Note in the ledger which tile is which character.
- **Reference Photo** opens **Select Image**. The first click may only scroll it into view: if the picker did not open, click it again. A trash icon at the top right of a thumbnail empties the slot.
- The first time, VideoExpress may show a one-time **Disclaimer** with only an **I Agree** button. The user clicks it, not you: ask them to take over the browser, click it and hand control back.

### Select Image picker (seen live on 2026-12-18)
- **Single-click** a folder to open it. A double-click closed the whole picker without choosing.
- If the picker opens inside a folder that shows "Empty.", click **Back**, then open the folder you need.
- Images sort **Newest** first. A saved image's tile is captioned with the first words of its prompt, not a name you choose. Tiles are square crops, so check framing in the dialog, not in the picker.
- **Choose** does nothing until a tile is visibly selected (it shows a check).
- A banner says your project's files are hosted for up to 50 days.

### Dialog quirks
- The dialog **remembers every field and image** between opens, and may reset some fields to their defaults. Overwrite both prompts and re-set every checkbox on every shot.
- After ticking **Manual Video Length**, set the slider and read it back every shot. Click the handle and use Arrow Left/Right if dragging misses.
- **Create Image** takes about 30 to 55 s and returns **two images** in a carousel at the TOP of the dialog (scroll up to see them; older results sit to the left, with arrows). Click one to select it: a check mark shows on its top-right. Make sure the new one is selected before you click **Create Video**.
- Hover the selected image for three icons: zoom, **Save Image** (the floppy icon) and delete. The first toast may show an empty category name (`""`); the image is in **My AI Images**.
- The Image Prompt is not shortened after **Create Image** in this build (seen live). Still check the prompt box before the next shot.
- **Create Video** is often below the fold. Scroll inside the dialog with the mouse wheel. All controls grey out for a few seconds after the click.
- The **Close** button is unreliable. Use the top-right **X**.
- Element references go stale after every change. Re-read the page before each click so you don't toggle the wrong checkbox.
- Generated images are 1088×1920 (vertical).
- If **Landscape 16:9** gets clicked by mistake while a vertical image is selected, a **Warning** appears ("Your video will be created in the original aspect ratio of your image..."). Click **Close**, click **Vertical 9:16** again, and check that the selected start image is tall; if it is not, **Create Image** again.
- Creative mode can rewrite the Image Prompt text in the box. That's expected with Creative mode ON.

### Submission results (seen live on 2026-12-18)
- Success: *"Your video will appear in your Media Library under the My Media tab when it's ready."* plus *"Video: <id>"*, and a toast *"Your video will appear in the Media Library here under My AI Videos once completed. Show me"*. Record the id in the ledger.
- Timing seen: four 4 to 5 s videos rendered in parallel in about 8 to 9 minutes.
- *"You can generate up to 5 AI videos in parallel…"*: nothing was created. Wait for an existing job to finish (60 s, then longer each time) and click **Create Video** once more. Stop after four tries without progress.
- No toast, a timeout or an unclear result: check **My AI Videos** (and the generation ID in the ledger) before resubmitting. Never repeat a submission only because the toast disappeared.
- Login / verification / Terms: ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat. Upgrade / payment screen: never click it (PLAYBOOK Section 9). Then continue from the checkpoint.

## Media Library
**Media Library** → **My Media** tab → open the **My AI Videos** folder (sort **Newest**, the default). Each card is titled with the start of its Video and Audio Prompt, so the shot tag is the title (seen live). That is why every prompt starts with `S## —`. The same tags recur in every production on the account, so match each card by shot tag, the generation ID noted in the ledger and this production's creation time; never pick a clip only because it is the newest with that tag. Rendering clips show a **% ring**. Leave and re-enter the folder to refresh. Thumbnails can look cropped, so trust the title.

**Caption check before assembly.** Play or scrub every spoken clip. In the live test one spoken clip had a garbled subtitle drawn into the picture by the video model, although its prompt ended with "No music. No subtitles. No on-screen text." If any letters or a caption appear, regenerate that clip once with the dialogue kept and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`

## Timeline editor (seen live on 2026-12-18)
- **Preview** top-left, with the canvas buttons **Landscape 16:9** / **Vertical 9:16** above it. Player buttons: **Step backward**, **Play**, **Step forward**. The time readout shows whole seconds only.
- **Canvas after New:** it keeps no fixed default (in the live test it was Landscape once and Vertical once, carried over from the previous project). Always click the planned canvas (**Vertical 9:16** by default) BEFORE dragging any clip in, even if it already looks selected. Re-read which one is selected before export.
- **Timeline toolbar:** Undo · Redo | **Zoom out** · **Zoom in** | Add track below · Add track at top | Copy · Paste · **Cut** (scissors, which splits the clip under the playhead; no selection needed) | Save current frame.
- **Track row, left side:** **Auto Align Clips** (`+|+`, packs clips together and closes gaps) · Fast Cut Toggle · Mute · Disable video · trash. ⚠️ The trash icon deletes the whole TRACK. Never use it for a clip.
- **Adding clips:** drag a thumbnail from My AI Videos onto track 1. The first clip dropped on an empty track snaps to 00:00; later clips land where they are dropped and can leave gaps, so always click **Auto Align Clips** afterwards.
- **Selecting:** left-click a clip. There's no properties panel and there are no numeric start/end/duration fields.
- **Right-click a clip:** Properties (volume only), Resize and move, Voice Changer, Save Audio, Separate Audio and Video, Transition In/Out/Between, Add voiceover, **Delete**.
- **Deleting a clip piece:** right-click → **Delete**. The keyboard Delete/Backspace keys do nothing. Deleting leaves a gap (no ripple), so click **Auto Align Clips**.
- **Trimming by edge:** both clip edges are drag handles (about 8 px wide, full clip height). Dragging the right edge leftward trims the clip's tail (seen live; the trim carried into the export). Left edge rightward trims the start but shifts the clip and leaves a gap. Click **Auto Align Clips** again after every trim. Minimum clip width is 10 px.
- **Playhead:** click the ruler strip above the tracks, or use Step forward/backward, or focus the playhead handle and press Arrow Left/Right (1 px per press). There's no timecode input.
- **Scale:** each **Zoom in** doubles the scale: about 20 px per second at the default zoom, about 40 px/s after one zoom-in, about 80 px/s after two and about 160 px/s after three (seen live: a 5 s clip measured 807 px after three). Do not rely on a fixed figure: measure pixels per second as the width in pixels of a clip of known length (4 s or 5 s, from its generation setting) divided by that length, then convert every trim (seconds × px/s). Re-measure after any zoom change.
- **No audio waveform** on the timeline. Judge cut points from the preview frame and by playing the audio.
- **Fast Cut** adds transitions only. Don't use it for dead-air removal.

## Save and export (seen live on 2026-12-18)
1. **New** (**≡** menu) starts a clean project with two empty tracks. Click **Save**: on a new project it opens a **Save project** dialog with a **Project name:** field, so the first **Save** names it. Type `[Title] – Mini Drama` (en dashes are accepted). Toast: "Project is successfully saved." Use **Save Project As** (arrow next to **Save**) only if that arrow is visible and the name must change. **Open** (**≡** menu) shows the **Open Project** list, where you can check the project is saved under its name.
2. Click **Export Video**. The dialog has **File name** (prefilled with the project name), **Quality**, **Resolution** and **Format**. Check they read **High** / **FullHD** / **mp4** (they were already the defaults in the live test) and click **Create** (the button is not called "Export"). Toast: "Your movie creation is currently number N in the queue." FullHD is 1080×1920 for 9:16. For a wide documentary check for 1920×1080. Exports took about 2 to 3 minutes.
3. **Export Video while another export runs:** clicking **Export Video** may open a **Progress 1/1** box for an earlier export, with **Stop** and **Close**. Click **Close**, never **Stop** (Stop kills that export), wait about 30 seconds, then click **Export Video** again.
4. **My Videos** (top bar) opens as a dialog inside the editor, with **Play**, **Download** and **Delete** icons on each row; never click **Delete**. The finished file has a download link. Files are hosted for up to 50 days. An export still queued when the session must end is reported as queued, with the project name and resume steps; re-export only after it has clearly failed.
