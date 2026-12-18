# The Last Delivery — Realistic, 45 s

> A midnight courier delivers a package with her own name on it. The man who opens the door says she was never meant to. Then the doorman comes upstairs.

## Settings

| Field | Value |
|---|---|
| Style | **Realistic** |
| Image Type | **Photorealistic (Cinematic)** |
| Use Creative mode | **OFF** |
| Automatically enhance my image prompt | **OFF** |
| Aspect ratio | **Vertical 9:16** |
| Target length | **45 s** → 45 ÷ 3 = **15 shots** |
| Sum of trim targets | **≈ 44.6 s** |
| Lipsync HD / Narration | OFF (dialogue comes from the video prompt) |
| Share this in the public gallery | OFF (uncheck every shot) |

**Style tag (start of every prompt):**

```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16.
```

## Character Bible

Each character has two lines: the full line (first) and the upper-body line (second: hair, face, top and accessories only, nothing below the chest). The upper-body line goes into the character reference prompt and every close-up, extreme close-up and medium close-up Image Prompt, and close-ups and medium close-ups add "framed from mid-chest up, legs and feet out of frame"; the full line goes into medium, wide and over-the-shoulder Image Prompts. In the live test (2026-12-18) a close-up made from a full line naming trousers and boots, with a full-body reference, came out full-body. Paste the visual part verbatim; the voice goes into the dialogue tone.

- `NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag; voice: quick, husky, streetwise`
  - upper-body: `NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest`
- `VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand; voice: smooth, nervous, clipped`
  - upper-body: `VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand` (same words: nothing in the full line sits below the chest)
- `KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves; voice: deep, flat, gravelly`
  - upper-body: `KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves` (same words: nothing in the full line sits below the chest)

## Character reference images (Section 4, once per character)

Create Image with each prompt below (it returns two images: click the chest-up one to select it; if neither is chest-up, regenerate once), then hover it and click **Save Image** (the floppy icon; it lands in **Media Library → My Media → My AI Images**; if Save Image is missing, use **+ Consistent Character**). Note which My AI Images tile is which character. In each shot below, the named characters go into **Reference Photo** (and **Reference Photo 2** for a second one) via **Select Image → My AI Images → Choose**.

**NIA**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**VICTOR**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**KANE**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```

## Shot list

| Shot | Role | Framing | Dialogue | Manual Video Length | Trim target |
|---|---|---|---|---|---|
| S01 | HOOK | close-up | NIA: "This package is addressed to me." | 5 s | keep ~4.0 s |
| S02 | Escalation | medium | none | 4 s | keep ~2.8 s |
| S03 | Escalation | close-up | VICTOR: "You were never supposed to deliver it." | 5 s | keep ~3.2 s |
| S04 | Escalation | extreme close-up | none | 4 s | keep ~2.4 s |
| S05 | Escalation | medium | NIA: "Then who sent it?" | 5 s | keep ~3.0 s |
| S06 | Escalation | extreme close-up | none | 4 s | keep ~2.4 s |
| S07 | Escalation | over-the-shoulder | VICTOR: "Kane. The doorman. He's coming up." | 5 s | keep ~3.2 s |
| S08 | Escalation | wide | none | 4 s | keep ~2.8 s |
| S09 | Escalation | close-up | NIA: "It's calling me." | 5 s | keep ~2.8 s |
| S10 | TWIST | close-up | VICTOR: "Sorry, Nia. Kane works for me." | 5 s | keep ~3.2 s |
| S11 | Escalation | medium | none | 4 s | keep ~2.4 s |
| S12 | Escalation | wide | KANE: "Where is she?" | 5 s | keep ~3.0 s |
| S13 | Escalation | close-up | KANE: "She's got the phone!" | 5 s | keep ~2.8 s |
| S14 | PAYOFF | medium | none | 4 s | keep ~2.6 s |
| S15 | PAYOFF | close-up | NIA: "Next delivery: you, Victor." | 5 s | keep ~4.0 s |

### S01 · HOOK · close-up

- **Dialogue:** NIA: "This package is addressed to me."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~4.0 s (cut the near-frozen first frames; cut right after the last word)
- **Use Consistent Character:** NIA

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, standing at a penthouse door, rain dripping off her beanie, eyes snapping wide as she stares down at the shipping label on the box in her hands, center frame, eyeline down to the label. Marble penthouse hallway at midnight, brass wall sconces casting warm amber light from the sides, cold blue city glow from a window at the far end. One small brown cardboard box sealed with tape, a white shipping label on top. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S01 — Nia reads her own name. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast handheld push-in to her face. Nia jerks the box up to her eyes, rereads the label, and her jaw tightens. Immediately, within the first half-second, Nia says, husky and fast, stunned: "This package is addressed to me." Only Nia speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: rain dripping off her jacket, a sharp intake of breath, the low electrical hum of the hallway lights. No music. No subtitles. No on-screen text.
```

### S02 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.8 s (cut in on the grab, out on the slam)
- **Use Consistent Character:** NIA, VICTOR

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, spinning toward the door as it cracks open, box clutched to her chest, screen left, eyeline to the door gap; VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, half his face and one hand thrust through the door gap, grabbing for her jacket, screen right, eyeline to Nia. Marble penthouse hallway at midnight, brass wall sconces casting warm amber light from the sides, cold blue city glow from a window at the far end. One small brown cardboard box sealed with tape, a white shipping label on top. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S02 — Victor yanks her inside. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap whip pan following the motion. The door flies open, Victor grabs Nia by the jacket collar and yanks her inside, and the door slams behind them. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: door bang, jacket fabric snap, deadbolt clack. No music. No subtitles. No on-screen text.
```

### S03 · Escalation · close-up

- **Dialogue:** VICTOR: "You were never supposed to deliver it."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.2 s (cut the settle after the line)
- **Use Consistent Character:** VICTOR

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, back slammed against the closed front door, sweat on his forehead, one hand on the deadbolt, glaring at Nia off-screen left, center frame. Penthouse entryway at midnight, dark wood front door, cold blue window light from the left with warm amber lamp glow spilling in from the living room. One brass deadbolt. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S03 — Victor locks the door. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked close-up. Victor twists the deadbolt shut and whirls on Nia. Immediately, within the first half-second, Victor says, clipped and nervous, a hissing whisper: "You were never supposed to deliver it." Only Victor speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: deadbolt clack, rain on glass, ragged breathing. No music. No subtitles. No on-screen text.
```

### S04 · Escalation · extreme close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (keep only the rattling)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Extreme close-up, vertical 9:16 composition. The sealed box sits on a glass coffee table, jolting and rattling, blue light glowing through a split in the tape. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One small brown cardboard box sealed with tape, a white shipping label on top. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S04 — The box starts buzzing. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom in on the box. The box jolts and skitters across the glass table as something inside buzzes violently, blue light pulsing through the tape seam. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: violent phone vibration on glass, rattling cardboard, rain. No music. No subtitles. No on-screen text.
```

### S05 · Escalation · medium

- **Dialogue:** NIA: "Then who sent it?"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in on the rip)
- **Use Consistent Character:** NIA

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, kneeling at the glass coffee table, both hands ripping the tape off the box, eyes locked on it, center frame, eyeline down. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One small brown cardboard box sealed with tape, a white shipping label on top. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S05 — Nia rips the box open. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. Nia tears the tape off in one rip and flips the flaps open. Immediately, within the first half-second, Nia says, sharp and fast, defiant: "Then who sent it?" Only Nia speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: tape ripping, cardboard flaps snapping, buzzing. No music. No subtitles. No on-screen text.
```

### S06 · Escalation · extreme close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (cut out as the figure fills the screen)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Extreme close-up, vertical 9:16 composition. Inside the open box, a black smartphone lies face-up on crumpled brown paper, its screen glowing with a live security-camera view of the marble hallway outside. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One black smartphone, one open cardboard box. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S06 — Phone shows the hallway. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom onto the phone screen. On the phone screen the hallway feed flickers and a dark figure strides into view toward the camera. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: electronic glitch crackle, the buzzing cuts dead, a low electrical thrum. No music. No subtitles. No on-screen text.
```

### S07 · Escalation · over-the-shoulder

- **Dialogue:** VICTOR: "Kane. The doorman. He's coming up."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.2 s (cut in on the jerk back)
- **Use Consistent Character:** VICTOR

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Over-the-shoulder, vertical 9:16 composition. VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, pressed to the door peephole, seen over his shoulder from behind, screen right, one eye squinting through the peephole. Penthouse entryway at midnight, dark wood front door, cold blue window light from the left with warm amber lamp glow spilling in from the living room. One brass deadbolt. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S07 — Victor at the peephole. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld over-the-shoulder. Victor jerks back from the peephole, face draining white, and spins toward Nia off-screen left. Immediately, within the first half-second, Victor says, clipped, panicked whisper: "Kane. The doorman. He's coming up." Only Victor speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: distant elevator ding, a sharp breath, rain. No music. No subtitles. No on-screen text.
```

### S08 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.8 s (cut out on the glove snap)
- **Use Consistent Character:** KANE

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Wide, vertical 9:16 composition. KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves, striding fast down the center of the hallway toward camera, tugging a black leather glove tight, eyes fixed ahead on the penthouse door. Marble penthouse hallway at midnight, brass wall sconces casting warm amber light from the sides, cold blue city glow from a window at the far end. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S08 — Kane strides the hallway. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast dolly back as he advances. Kane powers down the hallway, snaps his glove tight, and rolls his shoulders. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: heavy boot steps on marble, leather glove creak, elevator doors closing behind him. No music. No subtitles. No on-screen text.
```

### S09 · Escalation · close-up

- **Dialogue:** NIA: "It's calling me."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~2.8 s (cut the head before the ringtone)
- **Use Consistent Character:** NIA

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, snatching the glowing black smartphone out of the box, the phone ringing in her hand, eyes flicking to the screen, center frame. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One black smartphone. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S09 — The phone rings. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap push-in. Nia snatches the phone as it erupts with a ringtone and stares at the screen. Immediately, within the first half-second, Nia says, low, tense, fast: "It's calling me." Only Nia speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: harsh ringtone, rain, a sharp breath. No music. No subtitles. No on-screen text.
```

### S10 · TWIST · close-up

- **Dialogue:** VICTOR: "Sorry, Nia. Kane works for me."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.2 s (cut out right after 'me')
- **Use Consistent Character:** VICTOR

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, standing tall and suddenly calm, a thin smile, twirling Nia's courier ID badge on its lanyard, glasses catching the lamp light, screen right, eyeline to Nia off-screen left. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One courier id badge on a yellow lanyard. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S10 — Victor reveals the setup. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked close-up with a snap zoom on the line. Victor's fear vanishes; he twirls Nia's ID badge around his finger and pockets it. Immediately, within the first half-second, Victor says, smooth and cold, suddenly calm: "Sorry, Nia. Kane works for me." Only Victor speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: lanyard whip, rain on glass, a heavy knock on the door. No music. No subtitles. No on-screen text.
```

### S11 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.4 s (cut out as she leaves frame)
- **Use Consistent Character:** NIA, VICTOR

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, lunging forward, both hands ramming the glass coffee table into Victor's shins, screen left; VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, toppling backward over a sofa, arms flailing, screen right. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right. One glass coffee table. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S11 — Nia shoves the table. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld whip with the shove. Nia rams the glass table into Victor; he crashes backward over the sofa and she sprints for the window. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: glass table scraping, a body crashing into cushions, running footsteps. No music. No subtitles. No on-screen text.
```

### S12 · Escalation · wide

- **Dialogue:** KANE: "Where is she?"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~3.0 s (cut in on the smash)
- **Use Consistent Character:** KANE

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Wide, vertical 9:16 composition. KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves, bursting through the splintering front door shoulder-first, head snapping toward an open window, center frame. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, city lights behind, cold blue window light from the left with one warm amber floor lamp on the right, one window flung open, white curtains whipping in the wind and rain, the room otherwise empty. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S12 — Kane bursts in. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked wide, the door bursting toward camera. Kane smashes the door open, wood splintering, and snaps his head toward the open window. Immediately, within the first half-second, Kane says, deep, flat, gravelly roar: "Where is she?" Only Kane speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: door splintering, wind and rain rushing in, curtains flapping. No music. No subtitles. No on-screen text.
```

### S13 · Escalation · close-up

- **Dialogue:** KANE: "She's got the phone!"
- **Manual Video Length:** 5 s
- **Trim target:** keep ~2.8 s (cut out on the fist slam)
- **Use Consistent Character:** KANE

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves, leaning out of an open window into heavy rain, gripping the frame, glaring down, seen from a low angle, center frame. High-rise window at night, heavy rain, magenta and cyan neon glow from the street below, cold blue light. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S13 — Kane at the window. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Low angle, rain hitting the lens. Kane leans out into the rain and slams his gloved fist on the window frame. Immediately, within the first half-second, Kane says, gravelly roar: "She's got the phone!" Only Kane speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: pounding rain, fist slam on the metal frame, sirens far below. No music. No subtitles. No on-screen text.
```

### S14 · PAYOFF · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Trim target:** keep ~2.6 s (cut in mid-drop)
- **Use Consistent Character:** NIA

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, dropping off the bottom of a wet iron fire escape, landing in a crouch beside a black fixed-gear bike, messenger bag swinging, center frame. Narrow rain-soaked alley at night under a fire escape, puddles reflecting red and cyan neon, steam rising from a grate. One black fixed-gear bike. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S14 — Nia hits the alley. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tilt down following her drop. Nia drops the last few feet, lands in a splash, vaults onto the bike, and stamps the pedals. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: splash, bike chain whir, rain, distant shouting. No music. No subtitles. No on-screen text.
```

### S15 · PAYOFF · close-up

- **Dialogue:** NIA: "Next delivery: you, Victor."
- **Manual Video Length:** 5 s
- **Trim target:** keep ~4.0 s (hard cut to black on the smirk)
- **Use Consistent Character:** NIA

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, riding the fixed-gear bike hard through the rain, the black smartphone clipped to the handlebars and glowing with an incoming call, a fierce half-smile, eyeline down to the phone, center frame. Rain-soaked city street at night, streaking red and cyan neon, motion-blurred traffic lights. One black smartphone on the handlebars. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S15 — Nia rides with the phone. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast handheld tracking alongside. Nia swerves between headlights, glances at the ringing phone, and smirks. Immediately, within the first half-second, Nia says, husky, fast, dangerous: "Next delivery: you, Victor." Only Nia speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: rain, tires hissing on wet asphalt, phone ringing, a car horn. No music. No subtitles. No on-screen text.
```

## Edit notes

Before assembling, play or scrub every spoken clip (S01, S03, S05, S07, S09, S10, S12, S13, S15). If any letters or a caption are drawn into the picture, regenerate that clip once with the same prompt, the dialogue kept, and this sentence added right after the spoken line: `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.`

**≡** (top right) → **New**, click **Vertical 9:16** above the preview (the canvas keeps no fixed default after New), then drag S01…S15 from **My AI Videos** onto track 1 in order, by clip title, and click **Auto Align Clips** (the first clip snaps to 00:00, later ones land where dropped). **Zoom in** and measure pixels per second (a 5 s clip's width in pixels ÷ 5; each zoom step doubles the scale, about 160 px/s after three), then trim each clip to its target (Section 7c of PLAYBOOK.md) and click **Auto Align Clips** again. If your browser tool can't play media, use the default trim: no-dialogue clips lose the first 0.5 s and last 1.0 s (2.5 s left); dialogue clips lose the first 0.3 s and last 0.9 s (3.8 s left), so the total runs a little over the target. Play from 0:00 and confirm no gaps or frozen holds. Click **Save**; on a new project the **Save project** dialog asks for the **Project name:**, type `The Last Delivery – Mini Drama`. Then **Export Video** → check **High** / **FullHD** / **mp4** → **Create** (if a **Progress 1/1** box for an earlier export opens instead, click **Close**, never **Stop**, wait about 30 seconds and click **Export Video** again). The file appears in **My Videos** with a download link, hosted for up to 50 days.
