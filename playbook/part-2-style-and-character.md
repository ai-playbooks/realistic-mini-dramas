<!-- Generated from PLAYBOOK.md by split_playbook. Do not edit by hand. -->
# Playbook part 2 of 4 (Sections 3–4): Realistic Mini Dramas

This is one part of the full playbook. All four parts together equal PLAYBOOK.md. Parts: [1](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-1-rules-intake-script.md) · [2](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-2-style-and-character.md) · [3](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-3-shots-and-prompts.md) · [4](https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md)

## 3. STYLE SETTINGS (pick ONE row and use it for every shot)

| User's style | "Image Type" dropdown | "Use Creative mode" | Style tag (put at the start of every image prompt AND every video prompt) |
|---|---|---|---|
| **Mock Documentary** | Photorealistic (Cinematic) | **OFF** | `Photorealistic observational documentary, available light, natural skin texture, eye-level handheld digital camera, 35 mm perspective, vertical 9:16.` |
| **Realistic** | Photorealistic (Cinematic) | **OFF** | `Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16.` |
| **3D** | 3D | **ON** | `Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16.` |
| **2D** | 2D | **ON** | `2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16.` |
| **Anything else** (anime, claymation, comic, pixel, watercolor…) | Other | **ON** | `[User's style words], consistent [style] look in every frame, vertical 9:16.` (e.g. `Anime cel-shaded TV-series look, crisp line art, dramatic speed lines, vertical 9:16.`) |

Realistic or Mock Documentary uses the realistic Image Type with Creative mode OFF. 3D, 2D and every other style use Creative mode ON, because it gives the stylized looks more control.

For a landscape Mock Documentary replace “vertical 9:16” in the tag with “landscape 16:9” throughout. Use the ratio in the production record for every click.

Set **Image Type** FIRST, then tick **Use Creative mode**: ticking it greys out the dropdown. If Creative mode is already ticked, untick it, set Image Type, then tick it again. Image Type resets to **Human** when the dialog reopens, so read the shown value every time.

## 4. CONSISTENT CHARACTERS (once per character, before the shots)

Do this for each named character, up to 3, using the same style row from Section 3.

1. Open **Create with AI** (right side panel) → click **Create Video From Prompt**.
2. Click **Vertical 9:16** or the planned **Landscape 16:9**.
3. Set **Image Type** and **Use Creative mode** per Section 3 (Image Type first).
4. **Automatically enhance my image prompt** → OFF. **Use Consistent Character** → OFF (the portrait has no reference). **Lipsync HD Video**, **Narration Video** and **Share this in the public gallery** → OFF.
5. **Image Prompt** (select all existing text, delete it, then type): `[Style tag] Character reference portrait of [upper-body line]. Framed from mid-chest up, legs and feet out of frame. Front-facing, chest-up, neutral expression, plain neutral background, even soft lighting, sharp focus on face.` Use the upper-body line (Section 2), never the full Bible line: a portrait whose line names trousers or boots comes out full-body, and a full-body reference pulls every later shot wide. Deleting the prompt text can re-tick **Automatically enhance my image prompt**: check it is still OFF.
6. Click **Create Image**. Two images come back (about 30–55 s) in a carousel at the TOP of the dialog: scroll up to see them (older results sit to the left, with arrows). Click the better one so it shows the ✓.
7. **Framing check:** the chosen image must be chest-up (head and shoulders to mid-chest, no legs or feet). If neither is, check the Image Prompt box still holds the full portrait prompt and click **Create Image** once more; keep the best of the four, preferring a chest-up image. Regenerate for framing only once.
8. Save it: hover the chosen image and click **Save Image** (the floppy-disk icon among zoom, save and delete). The first toast may show an empty category name (""), but the image is in **Media Library → My Media → My AI Images**. If Save Image is missing, click **+ Consistent Character** instead (it saves the selected image to My AI Images too). The first time, VideoExpress may show a one-time Consistent Character **Disclaimer** with only an **I Agree** button: don't click it; ask the user to take over the browser, click it themselves and hand control back (Section 0 rule 4).
9. Do NOT click **Create Video**. Record in the ledger (Section 2d) which My AI Images tile is which character. The picker sorts **Newest** first and captions each image with the first words of its prompt, not a name you choose, so all portraits share a caption: tell them apart by look and write a list such as "My AI Images, Newest: 1 DEV portrait, 2 MAYA portrait".
10. Repeat for the next character.

**Fallback (never block here):** if the image won't save, or saving is unclear after 2 attempts, skip it and leave **Use Consistent Character** OFF for that character. Consistency then comes from pasting the exact Character Bible line into every prompt, which works well. Continue to Section 5.

END OF PART 2 OF 4. Next: https://raw.githubusercontent.com/ai-playbooks/realistic-mini-dramas/main/playbook/part-3-shots-and-prompts.md
