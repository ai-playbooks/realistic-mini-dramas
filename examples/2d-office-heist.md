# The Donut Job — 2D, 30 s

> An overconfident intern plans a midnight heist on the boss's golden donut. The boss is waiting. So is someone else.

## Settings

| Field | Value |
|---|---|
| Style | **2D** |
| Image Type | **2D** |
| Use Creative mode | **ON** |
| Automatically enhance my image prompt | **OFF** |
| Aspect ratio | **Vertical 9:16** |
| Target length | **30 s** → 30 ÷ 3 = **10 shots** |
| Sum of trim targets | **≈ 29.4 s** |
| Lipsync HD / Narration | OFF (dialogue comes from the video prompt) |
| Share this in the public gallery | OFF (uncheck every shot) |

**Style tag (start of every prompt):**

```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16.
```

## Character Bible

Each character has two lines: the full line (first) and the upper-body line (second: hair, face, top and accessories only, nothing below the chest). The upper-body line goes into the character reference prompt and every close-up, extreme close-up and medium close-up Image Prompt, and close-ups and medium close-ups add "framed from mid-chest up, legs and feet out of frame"; the full line goes into medium, wide and over-the-shoulder Image Prompts. In the live test (2026-12-18) a close-up made from a full line naming trousers and boots, with a full-body reference, came out full-body. Paste the visual part verbatim; the voice goes into the dialogue tone.

- `PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge; voice: squeaky, fast, overconfident`
  - upper-body: `PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge`
- `DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck; voice: deadpan, dry, quick`
  - upper-body: `DOT — 30, IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck`
- `MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie; voice: booming, pompous`
  - upper-body: `MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit jacket, bright red tie`

## Character reference images (Section 4, once per character)

Create Image with each prompt below (it returns two images: click the chest-up one to select it; if neither is chest-up, regenerate once), then hover it and click **Save Image** (the floppy icon; it lands in **Media Library → My Media → My AI Images**; if Save Image is missing, use **+ Consistent Character**). Note which My AI Images tile is which character. In each shot below, the named characters go into **Reference Photo** (and **Reference Photo 2** for a second one) via **Select Image → My AI Images → Choose**.

**PIP**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**DOT**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of DOT — 30, IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**MR. GRANT**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit jacket, bright red tie. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```

## Shot list

| Shot | Role | Framing | Dialogue | Manual Video Length | Trim target |
|---|---|---|---|---|---|
| S01 | HOOK | extreme close-up | PIP: "Tonight, we steal the donut." | 5 s | keep ~3.8 s |
| S02 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S03 | Escalation | medium | DOT: "Cameras down. Ninety seconds." | 5 s | keep ~3.0 s |
| S04 | Escalation | wide | none | 4 s | keep ~2.6 s |
| S05 | Escalation | medium | PIP: "I'm basically a secret agent." | 5 s | keep ~3.0 s |
| S06 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S07 | TWIST | medium | MR. GRANT: "Looking for this, intern?" | 5 s | keep ~3.0 s |
| S08 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S09 | PAYOFF | medium | DOT: "Thanks for the distraction." | 5 s | keep ~3.0 s |
| S10 | PAYOFF | close-up | PIP: "Best. Internship. Ever." | 5 s | keep ~3.8 s |

### S01 · HOOK · extreme close-up

- **Dialogue:** PIP: "Tonight, we steal the donut."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.8 s (cut the head before the lean)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Extreme close-up, vertical 9:16 composition. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, leaning into camera with a sneaky grin, glasses flashing white, rubbing his hands together, center frame, eyeline to camera. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S01 — Pip announces the plan. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom into his face. Pip leans into the lens, his glasses flash, and he wiggles his eyebrows. Immediately, within the first half-second, Pip says, squeaky, fast, overconfident whisper: "Tonight, we steal the donut." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a cartoon sparkle ding, office air-conditioner hum. No music. No subtitles. No on-screen text.
```

### S02 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (keep only the gleam)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition. The golden glazed donut glows under a spotlight on the boss's mahogany desk, light rays and sparkles bursting around the glass dome. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut on a red velvet cushion under a glass dome. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S02 — The golden donut. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. The spotlight blazes on and the donut gleams as cartoon sparkles pop around the dome. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a bright chime, sparkle twinkles. No music. No subtitles. No on-screen text.
```

### S03 · Escalation · medium

- **Dialogue:** DOT: "Cameras down. Ninety seconds."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in mid-spin)
- **Use Consistent Character:** DOT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck, spinning around in a desk chair to face camera, cracking her knuckles, three glowing monitors behind her, center frame. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. Three glowing monitors, one keyboard. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S03 — Dot kills the cameras. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Whip pan with her spin. Dot spins to face camera, cracks her knuckles, and slams the Enter key; the monitors behind her flick to static. Immediately, within the first half-second, Dot says, deadpan, dry, quick: "Cameras down. Ninety seconds." Only Dot speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: chair squeak, knuckle cracks, keyboard slam, static fizz. No music. No subtitles. No on-screen text.
```

### S04 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.6 s (cut out on the clatter)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Wide, vertical 9:16 composition. PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, army-crawling at full speed under a row of desks, elbows pumping, tongue sticking out in concentration, moving from screen left to right. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. One stapler on the floor. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S04 — Pip crawls under desks. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tracking wide. Pip scrambles under the desks, bonks his head on one, and sends a stapler skittering across the floor. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: squeaky elbow scuffs, a hollow bonk, stapler clatter. No music. No subtitles. No on-screen text.
```

### S05 · Escalation · medium

- **Dialogue:** PIP: "I'm basically a secret agent."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in on the drop)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, dangling upside-down from an open ceiling vent on a tangle of orange extension cords above the boss's desk, arms spread in a spy pose, center frame. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Orange extension cords, one golden glazed donut on a red velvet cushion under a glass dome on the desk below. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S05 — Pip drops from the vent. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap tilt down with his drop. Pip drops out of the vent, bounces to a stop on the cords, and strikes a spy pose. Immediately, within the first half-second, Pip says, squeaky, smug, fast: "I'm basically a secret agent." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: vent clang, a cord boing, creaking cords. No music. No subtitles. No on-screen text.
```

### S06 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (cut out the instant the dome lifts)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, hanging upside-down, both hands stretching for the glass dome, eyes huge behind his glasses, center frame, eyeline down to the donut. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut on a red velvet cushion under a glass dome. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S06 — Pip lifts the dome. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom on his fingers. Pip's fingertips grip the glass dome and whip it up off the donut. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a glass ting, creaking cords. No music. No subtitles. No on-screen text.
```

### S07 · TWIST · medium

- **Dialogue:** MR. GRANT: "Looking for this, intern?"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in on the lamp click)
- **Use Consistent Character:** MR. GRANT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie, swiveling around in a big leather desk chair to face camera, holding the golden donut up between two fingers, a smug grin under his mustache, center frame, eyeline up to Pip off-screen. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight, the glass dome lifted and the velvet cushion empty. One golden glazed donut. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S07 — Grant was waiting. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium with a snap zoom on the line. The desk lamp clicks on and Mr. Grant swivels his chair around, holding up the donut. Immediately, within the first half-second, Mr. Grant says, booming, pompous: "Looking for this, intern?" Only Mr. Grant speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: lamp click, leather chair creak, a cartoon record scratch. No music. No subtitles. No on-screen text.
```

### S08 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (cut out on the splat)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, falling face-first toward the desk, snapped extension cords flying around him, glasses popping off, center frame. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Snapped orange extension cords, scattered papers. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S08 — Pip face-plants. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tilt with the fall. The cords snap and Pip belly-flops onto the desk as papers explode everywhere. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: cord snap, a big cartoon splat, papers fluttering. No music. No subtitles. No on-screen text.
```

### S09 · PAYOFF · medium

- **Dialogue:** DOT: "Thanks for the distraction."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut out as she vanishes into the vent)
- **Use Consistent Character:** DOT, MR. GRANT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck, zipping down from the ceiling vent on a fishing line behind Mr. Grant, snatching the donut from his raised hand, screen right; MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie, frozen in shock, hand still raised, screen left. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut, one fishing line. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S09 — Dot snatches the donut. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Whip pan up to the vent. Dot zips down on a fishing line, plucks the donut from Mr. Grant's hand, and zips back up into the vent. Immediately, within the first half-second, Dot says, deadpan, dry, quick: "Thanks for the distraction." Only Dot speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: zip-line whizz, a pop, a gasp. No music. No subtitles. No on-screen text.
```

### S10 · PAYOFF · close-up

- **Dialogue:** PIP: "Best. Internship. Ever."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.8 s (hard cut to black on the thumbs-up)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, flat on the desk in a pile of papers, glasses crooked, grinning up and giving a shaky thumbs-up, center frame, eyeline to camera. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Scattered papers. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S10 — Pip's verdict. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. Pip pops his head up from the papers, shoves his glasses straight, and flashes a thumbs-up. Immediately, within the first half-second, Pip says, squeaky, dazed, delighted: "Best. Internship. Ever." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: paper rustle, a cartoon twinkle. No music. No subtitles. No on-screen text.
```

## Edit notes

Before assembling, play or scrub every spoken clip (S01, S03, S05, S07, S09, S10). If any letters or a caption are drawn into the picture, regenerate that clip once with the same prompt, the dialogue kept, and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`

**≡** (top right) → **New**, click **Vertical 9:16** above the preview (the canvas keeps no fixed default after New), then drag S01…S10 from **My AI Videos** onto track 1 in order, by clip title, and click **Auto Align Clips** (the first clip snaps to 00:00, later ones land where dropped). **Zoom in** and measure pixels per second (a 5 s clip's width in pixels ÷ 5; each zoom step doubles the scale, about 160 px/s after three), then trim each clip to its target (Section 7c of PLAYBOOK.md) and click **Auto Align Clips** again. If your browser tool can't play media, use the default trim: no-dialogue clips lose the first 0.5 s and last 1.0 s (2.5 s left); dialogue clips lose the first 0.3 s and last 0.9 s (3.8 s left), so the total runs a little over the target. Play from 0:00 and confirm no gaps or frozen holds. Click **Save**; on a new project the **Save project** dialog asks for the **Project name:**, type `The Donut Job – Mini Drama`. Then **Export Video** → check **High** / **FullHD** / **mp4** → **Create** (if a **Progress 1/1** box for an earlier export opens instead, click **Close**, never **Stop**, wait about 30 seconds and click **Export Video** again). The file appears in **My Videos** with a download link, hosted for up to 50 days.
