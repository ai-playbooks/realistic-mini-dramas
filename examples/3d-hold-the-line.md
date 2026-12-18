# Hold the Line — 3D, 30 s (fast re-cut)

> A farmer, his wife and their adult daughter get through one night of an outbreak: the warning, the breach, the dead engine, the escape, the dawn.

## Settings

| Field | Value |
|---|---|
| Style | **3D** |
| Image Type | **3D** |
| Use Creative mode | **ON** |
| Automatically enhance my image prompt | **OFF** |
| Aspect ratio | **Vertical 9:16** |
| Target length | **30 s** → 30 ÷ 3 = **10 shots** |
| Sum of trim targets | **≈ 29.6 s** |
| Lipsync HD / Narration | OFF (dialogue comes from the video prompt) |
| Share this in the public gallery | OFF (uncheck every shot) |

**Style tag (start of every prompt):**

```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16.
```

## Character Bible

Each character has two lines: the full line (first) and the upper-body line (second: hair, face, top and accessories only, nothing below the chest). The upper-body line goes into the character reference prompt and every close-up, extreme close-up and medium close-up Image Prompt, and close-ups and medium close-ups add "framed from mid-chest up, legs and feet out of frame"; the full line goes into medium, wide and over-the-shoulder Image Prompts. In the live test (2026-12-18) a close-up made from a full line naming trousers and boots, with a full-body reference, came out full-body. Paste the visual part verbatim; the voice goes into the dialogue tone.

- `DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt; voice: gruff, low, commanding`
  - upper-body: `DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt` (same words: nothing in the full line sits below the chest)
- `JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse; voice: calm, flat, steely`
  - upper-body: `JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse` (same words: nothing in the full line sits below the chest)
- `ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie; voice: bright, scared, fast`
  - upper-body: `ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie` (same words: nothing in the full line sits below the chest)

## Character reference images (Section 4, once per character)

Create Image with each prompt below (it returns two images: click the chest-up one to select it; if neither is chest-up, regenerate once), then hover it and click **Save Image** (the floppy icon; it lands in **Media Library → My Media → My AI Images**; if Save Image is missing, use **+ Consistent Character**). Note which My AI Images tile is which character. In each shot below, the named characters go into **Reference Photo** (and **Reference Photo 2** for a second one) via **Select Image → My AI Images → Choose**.

**DALE**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**JUNE**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**ROSA**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```

## Shot list

| Shot | Role | Framing | Dialogue | Manual Video Length | Trim target |
|---|---|---|---|---|---|
| S01 | HOOK | medium close-up | JUNE: "They're coming up the road." | 5 s | keep ~3.8 s |
| S02 | Escalation | medium | none | 4 s | keep ~2.6 s |
| S03 | Escalation | close-up | ROSA: "Dad!" | 5 s | keep ~2.8 s |
| S04 | Escalation | medium | none | 4 s | keep ~2.6 s |
| S05 | Escalation | medium | JUNE: "Truck. Go!" | 5 s | keep ~2.8 s |
| S06 | Escalation | wide | none | 4 s | keep ~2.6 s |
| S07 | TWIST | close-up | DALE: "Come on. Come on!" | 5 s | keep ~3.0 s |
| S08 | Escalation | wide | none | 4 s | keep ~2.8 s |
| S09 | PAYOFF | medium close-up | JUNE: "Dale. The barn!" | 5 s | keep ~2.8 s |
| S10 | PAYOFF | wide | JUNE: "We held." | 5 s | keep ~3.8 s |

### S01 · HOOK · medium close-up

- **Dialogue:** JUNE: "They're coming up the road."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.8 s (cut the head before she moves)
- **Use Consistent Character:** JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, at a tall farmhouse window, gripping a small battery radio, face hardening as she stares out through the glass, screen right, eyeline out the window. Farmhouse window at dusk; beyond the glass a dirt road with shambling shadowy cartoon figures with glowing pale eyes walking toward the house; cool blue dusk outside, warm lantern light on her face. One small battery radio. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S01 — June spots them. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in to her face. June snaps the radio down from her ear and whips around toward the room. Immediately, within the first half-second, June says, flat, fast, steely: "They're coming up the road." Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: radio static cutting out, a wind gust, low distant moaning. No music. No subtitles. No on-screen text.
```

### S02 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.6 s (cut out on the grab)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, mid-swing, claw hammer raised high in his right hand, left hand bracing a wooden plank across the farmhouse front door, center frame. Farmhouse front door at night, warm lantern light, two more planks leaning against the wall. One claw hammer, three wooden planks. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S02 — Dale boards the door. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium with a snap zoom on each strike. Dale drives the nails home with three fast, hard hammer strikes and snatches the next plank. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: three loud hammer strikes, wood creak, a heavy thump from outside the door. No music. No subtitles. No on-screen text.
```

### S03 · Escalation · close-up

- **Dialogue:** ROSA: "Dad!"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~2.8 s (cut in on the shatter)
- **Use Consistent Character:** ROSA

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, clutching a lit kerosene lantern at chest height, eyes going wide, flinching, center frame, a tall dark window directly behind her. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows. One kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S03 — Window bursts behind Rosa. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld close-up that jolts with the impact. The window explodes inward behind Rosa in a spray of glass shards; she ducks low, the lantern swinging wildly. Immediately, within the first half-second, Rosa says, bright, terrified scream: "Dad!" Only Rosa speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: glass shattering, loud moaning through the gap, lantern clank. No music. No subtitles. No on-screen text.
```

### S04 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.6 s (cut out after the second thud)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, swinging the butt of an old double-barrel shotgun at a broken window, screen left, eyeline to the window. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows, shambling shadowy cartoon figures with glowing pale eyes reaching in through a broken window at screen right. One double-barrel shotgun. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S04 — Dale drives them back. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld whip pan with the swing. Dale slams the shotgun butt into the window frame twice, knocking the reaching arms back out into the dark. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: two heavy wooden thuds, moaning, wind. No music. No subtitles. No on-screen text.
```

### S05 · Escalation · medium

- **Dialogue:** JUNE: "Truck. Go!"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~2.8 s (cut out on the door bang)
- **Use Consistent Character:** JUNE, ROSA

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, hauling Rosa toward the back door by the wrist, mid-stride, screen right, eyeline to the door; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, stumbling after her with the lantern, screen left. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows. One kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S05 — June hauls Rosa out. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast handheld follow. June yanks Rosa across the kitchen and kicks the back door open. Immediately, within the first half-second, June says, steely, barking: "Truck. Go!" Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: boots pounding floorboards, door bang, wind rushing in. No music. No subtitles. No on-screen text.
```

### S06 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.6 s (cut out on the last door slam)
- **Use Consistent Character:** DALE, ROSA, JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, sprinting in front at screen left; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, sprinting at center with the lantern; JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, sprinting at screen right. Dark farm yard at night, moonlight, an old red pickup truck ahead, shambling shadowy cartoon figures with glowing pale eyes closing in from both sides. One old red pickup truck, one kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S06 — Sprint to the truck. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tracking wide. The three sprint flat-out across the yard, dodge grabbing hands, and dive into the truck cab. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: running feet on dirt, moaning closing in, truck doors slamming. No music. No subtitles. No on-screen text.
```

### S07 · TWIST · close-up

- **Dialogue:** DALE: "Come on. Come on!"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in on the grind)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, in the driver seat of the old pickup, cranking the ignition key, teeth gritted, dashboard glow on his face, center frame. Inside an old pickup cab at night, rain-flecked windshield, shambling shadowy cartoon figures with glowing pale eyes in the side mirror. One ignition key. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S07 — The engine dies. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked close-up with a snap zoom on the line. Dale cranks the key; the starter grinds, the engine coughs and dies, and he slams the wheel. Immediately, within the first half-second, Dale says, gruff, desperate, through gritted teeth: "Come on. Come on!" Only Dale speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: starter grinding, engine sputter, fists pounding on the truck bed. No music. No subtitles. No on-screen text.
```

### S08 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.8 s (cut out as the truck clears the crowd)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. Seen from directly behind an old red pickup truck, headlights off, a crowd of shambling shadowy cartoon figures with glowing pale eyes filling the dark farm yard ahead, the farmhouse at the edge of frame. Farm yard at night, cold blue moonlight. One old red pickup truck. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S08 — Headlights through the horde. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked wide as the truck surges away. The engine roars to life, the headlights blaze across the yard, the figures reel back shielding their eyes, and the truck lunges through the gap. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: engine roar, tires spitting dirt, moaning scattering. No music. No subtitles. No on-screen text.
```

### S09 · PAYOFF · medium close-up

- **Dialogue:** JUNE: "Dale. The barn!"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~2.8 s (cut out on the brake screech)
- **Use Consistent Character:** JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, in the passenger seat of the pickup, twisting to look back through the rear window, orange firelight on her face, screen right. Inside a pickup cab at night; through the rear window a barn blazes orange behind the farmhouse. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S09 — June sees the barn. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. June whips around to the rear window, then grabs Dale's arm off-screen left. Immediately, within the first half-second, June says, steely voice cracking, fast: "Dale. The barn!" Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: distant fire roar, engine growl, brakes screeching. No music. No subtitles. No on-screen text.
```

### S10 · PAYOFF · wide

- **Dialogue:** JUNE: "We held."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.8 s (hard cut to black on the hug)
- **Use Consistent Character:** DALE, ROSA, JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, with a bandaged right hand, screen left, one arm out to catch June; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, center, grinning with relief, lantern hanging from her hand; JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, at screen right, throwing herself into Dale's side, eyeline up to him. Grassy ridge at dawn beside the old red pickup truck, distant smoke on the horizon, pale gold sunrise light. One old red pickup truck, one kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S10 — Dawn on the ridge. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in on the three. June throws her arm around Dale and Rosa piles into the hug. Immediately, within the first half-second, June says, calm and steely, exhausted relief: "We held." Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: birdsong, wind, a distant crackle. No music. No subtitles. No on-screen text.
```

## Edit notes

Before assembling, play or scrub every spoken clip (S01, S03, S05, S07, S09, S10). If any letters or a caption are drawn into the picture, regenerate that clip once with the same prompt, the dialogue kept, and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`

**≡** (top right) → **New**, click **Vertical 9:16** above the preview (the canvas keeps no fixed default after New), then drag S01…S10 from **My AI Videos** onto track 1 in order, by clip title, and click **Auto Align Clips** (the first clip snaps to 00:00, later ones land where dropped). **Zoom in** and measure pixels per second (a 5 s clip's width in pixels ÷ 5; each zoom step doubles the scale, about 160 px/s after three), then trim each clip to its target (Section 7c of PLAYBOOK.md) and click **Auto Align Clips** again. If your browser tool can't play media, use the default trim: no-dialogue clips lose the first 0.5 s and last 1.0 s (2.5 s left); dialogue clips lose the first 0.3 s and last 0.9 s (3.8 s left), so the total runs a little over the target. Play from 0:00 and confirm no gaps or frozen holds. Click **Save**; on a new project the **Save project** dialog asks for the **Project name:**, type `Hold the Line – Mini Drama`. Then **Export Video** → check **High** / **FullHD** / **mp4** → **Create** (if a **Progress 1/1** box for an earlier export opens instead, click **Close**, never **Stop**, wait about 30 seconds and click **Export Video** again). The file appears in **My Videos** with a download link, hosted for up to 50 days.
