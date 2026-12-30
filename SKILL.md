---
name: cinematic-stylized-3d-story-video
description: Builds high-craft, cinematic vertical (9:16) stylized 3D animated storytelling videos in Blender (bpy + EEVEE Next/Cycles) and FFmpeg for any genre or topic. Use whenever the user asks to create a 3D animated Short, Reel, TikTok, or story video inspired by high-detail Roblox/blocky-stylized cinematic animation—with layered outfits, beveled geometry, expressive animated faces, deep 3D environments, golden-hour/day/night color scripting, dynamic camera choreography, VFX, SFX, and tight 1.4-1.8s viral pacing. Strictly forbids bare, flat-shaded, low-detail "plain cube" outputs.
---

# Cinematic Stylized 3D Story Video Skill

Use this skill to produce broadcast-quality, viral-retention **9:16 vertical 3D animated storytelling videos** in **Blender (`bpy`)** (with FFmpeg assembly and optional compositing) that work across **any topic or genre** (fantasy, horror, comedy, sci-fi, historical, thriller, slice-of-life, superhero, fable).

## 0. The Iron Law: Zero "Plain Cubes" (Anti-Boxiness Mandate)

Even when using stylized blocky/R6/Roblox-inspired character proportions, **never ship bare rectangular boxes with flat colors.** Every rendered frame must pass these minimums before export:

1. **Beveled edges everywhere**: Apply a `Bevel` modifier (`segments=2–3`, `width=0.015–0.04m`, `limit_method='ANGLE'`) on torsos, limbs, armor plates, props, pillars, curbs, and cobblestones so rim and key lights catch crisp specular highlights along edges.
2. **Minimum 10+ sub-parts per hero character**: Layered clothing/tunic collars, belts with metallic buckles, draped capes/cloaks with cloth folds and trim, stacked pauldrons/shoulder plates, cuffs/bracers, boots, fur tufts, badges/medals, neck chains, weapons/props, crowns/hats.
3. **Sculpted 3D hair & beards**: Multi-strand curved meshes (spiky clumps, braids, ponytails, curls, layered bangs, bushy beards/mustaches). Never put a single block on top of a head.
4. **Expressive animated 2D-on-3D face rig**: High-res stylized cartoon/anime facial atlas textures (minimum 1024×1024 per face card) with UV-offset or image-sequence switching for blinking, lip-sync, and instant emotion swaps (`neutral`, `smirk`, `shock`, `terror`, `rage`, `sad`, `exhausted`, `determined`, `smile`, `closed_eyes`).
5. **Hero-scale silhouette contrast**: Vary character height/width and posture (antagonist ~1.35–1.5x larger with wide armored silhouette; child ~0.65–0.75x; 25–40+ distinct background extras built via randomized modular wardrobe pools).
6. **Three-layer environment depth**: Detailed foreground (beveled patterned ground tiles, curbs, props, drifting dust/petals), rich midground (architecture with pitched shingled roofs, dormers, glowing windows, stalls, gates, trees, rotating/animated landmarks), and atmospheric background (layered mountains, forests, volumetric sky dome with stylized clouds, distance fog).
7. **Deliberate lighting & PBR materials**: Never rely on default grey/flat lighting or uniform roughness. Use metallic vs. matte vs. cloth vs. emissive contrast, 3-point + environment sky lighting, and distinct color scripts per scene mood.
8. **Zero static slideshow shots**: Every shot needs camera motion (push-in, orbit, crane, tracking, low-angle tilt, handheld drift, or impact shake) **and** secondary character/world motion (breathing, cape sway, cloud drift, embers, rotating windmills, water ripples).
9. **Clean artifact-free rendering**: Render directly from Blender with proper denoising (OpenImageDenoise or EEVEE Next temporal AA) and clean H.264 encoding. Never leave compression blocks, z-fighting, floating feet, clipped capes, or missing textures.

---

## 1. Technical Output Specifications

| Parameter | Target Spec | Notes |
| --- | --- | --- |
| Aspect Ratio | **9:16 vertical** | `1080×1920` standard (or `720×1280` draft preview) |
| Frame Rate | **30 fps** | Use `60 fps` only for high-speed action sequences |
| Render Engine | **EEVEE Next** (primary) or **Cycles** (hero stills/FX) | EEVEE Next gives crisp stylized shadows, bloom, and fast iteration; enable Raytracing/SSGI + Shadow Resolution `2048–4096` |
| Color Management | **AgX** (`Medium High Contrast` or `High Contrast` look) | Prevents blown-out emissives and keeps shadows rich |
| Video Codec | H.264 (`avc1`), `yuv420p`, CRF `16–18` | High bitrate (`6–12 Mbps` for 1080×1920) to preserve crisp edges & glowing VFX |
| Audio Master | Stereo AAC, `44.1 kHz` or `48 kHz`, `192 kbps` | Integrated loudness **-14.0 LUFS (±0.5)**, LRA **3.5–5.0 LU**, True Peak **-1.0 dBTP** |
| Target Duration | Flexible (`45–150s`) | Reference viral pacing: **~1.4–1.8s average shot length (ASL)** |

---

## 2. Universal Narrative & Pacing Blueprint (Works for Any Topic)

Adapt this 8-beat high-retention structure to **any** story or topic (fantasy, horror, comedy, sci-fi, historical, mystery, motivational):

1. **Hook & World Rule (0–5% of runtime, ~3–7s)**: Open on the most visually striking wide/low-angle shot featuring the central story landmark or threat. Immediately state the stakes/rule in one punchy sentence.
2. **Stakes & Power Contrast (5–13%)**: Show why the conflict feels impossible (antagonist scale, terrifying threat, huge crowd, obstacle, or comedic mismatch).
3. **Intimate Core / Inciting Moment (13–26%)**: Shift lighting/mood dramatically (e.g., quiet night scene, dimly lit room, close-up dialogue). Establish the promise, secret, flaw, or twist seed.
4. **Montage of Effort / Progression (26–38%)**: Fast 1.0–1.5s cuts showing time passing, failed attempts, comedic moments, training, or escalating tension in contrasting daylight/brighter mood.
5. **Escalation / Return of Threat (38–52%)**: Ground shakes, doors slam, lights flicker, or siren sounds. Bring back the central setpiece with heavier camera angles and tighter framing.
6. **The Turn / Realization (52–65%)**: Silent beat, crowd reaction, slow dolly-in, eye-expression snap, brief flashback callback (0.8–1.2s), grounded detail shot (foot cracking tile, hand gripping handle, switch flipping).
7. **Climax & Spectacle Payoff (65–82%)**: Peak VFX shot (energy ribbons, lighting shift, blooming environment, shockwave, dust burst, physics crash). Dynamic low-to-high crane or whip pan.
8. **Resolution & Memorable Callback (82–100%)**: Mirror an earlier shot/composition and line for maximum emotional or comedic satisfaction. End on a punchy sound hit / bass drop and dramatic final pose.

### Pacing & Cut Rules (Reference Benchmark)
- **Mean ASL**: **~1.6s** (Median **~1.4s**).
- **~50%** of shots: `0.7–1.5s` (action, reactions, montage beats, fast OTS dialogue).
- **~35–40%** of shots: `1.5–2.5s` (character movement, mid-shots, reveals).
- **~10–15%** of shots: `2.5–6.0s` (reserved strictly for emotional speeches, huge establishing reveals, or climax holds).
- Cut **on motion or vocal stress**, never on dead stillness. Avoid 3 consecutive shots from the same camera angle or distance.

---

## 3. Character Craft System (`bpy` Rig & Assembly Rules)

### 3.1 Proportions & Articulation
Build a reusable parametric R6/stylized-blocky armature generator in Python:
- Bones: `root`, `pelvis`, `torso`, `neck`, `head`, `shoulder_L/R`, `arm_L/R`, `forearm_hint_L/R`, `hand_socket_L/R`, `thigh_L/R`, `leg_L/R`, `cape_01..03` (spring/wave chain), `hair_accent` (secondary motion).
- Add **smooth edge bevels** to every limb/torso block.
- Ground contact invariant: solve foot world `Z = ground_height(x, y)` on every keyframe. Zero floating or floor-sinking characters.
- Weight & anticipation: add 3–5 frame squash/anticipation before jumps, slams, turns, or shouts; add 4–8 frame overshoot/settle after stops.

### 3.2 Layered Wardrobe & Silhouette Rules
Every named character must have a dedicated `CharacterSpec` dictionary with:
- `scale`: overall multiplier (e.g., boss `1.45`, adult `1.0`, teen `0.9`, child `0.72`).
- `palette`: primary, secondary, accent, metallic trim, emissive glow color.
- `layers`: tunic/coat/armor chestplate, collar/scarf/fur mantle, shoulder pauldrons (stacked or spiked), waist belt + buckle + chains, draped asymmetric cape/cloak, leg wraps/boots, wrist bracers/gloves.
- `hair`: sculpted multi-curve/clump hair preset (`spiky_wild`, `long_flowing`, `braided`, `slick_noble`, `curly_twin`, `wild_mane`) + optional facial hair (`full_beard`, `mustache`, `braided_beard`).
- `props`: held items attached to `hand_socket_R/L` (lantern, jar, sword, trophy, coffee cup, phone, flashlight, wrench, etc.).
- `face_atlas`: path to generated 2D expression texture pack (crisp black vector-style outlines, clean shading, anime/cartoon eye highlights).

### 3.3 Background Crowd Diversity
When a scene includes a crowd (townspeople, soldiers, audience, passengers, students):
- Generate **at least 12–20 unique modular templates** (mix outfits, aprons, hats, robes, hair styles, skin tones, heights) and scatter with varied facing angles (`±25°`), slight idle head/torso sway, and staggered breathing phase offsets.
- Ensure no two identical extras stand side by side in the camera frame.

### 3.4 Secondary Animation
- **Capes & cloaks**: animate sinusoidal ripple or keyframed trailing lag opposite to torso velocity.
- **Breathing**: subtle vertical chest/shoulder cycle (`0.015–0.025m`, period `2.4–3.2s`, offset per character).
- **Blinking**: close eyes for `3–4` frames every `2.5–4.5s` (never synchronize blinks across characters).
- **Lip-sync**: drive mouth expression index from voiceover amplitude/phoneme timestamps.

---

## 4. Worldbuilding & Setpiece Architecture

Every video must anchor around **1 iconic hero setpiece** + **3 distinct depth planes**:

1. **Hero Setpiece**: A large, unmistakable architectural or mechanical focal point that physically represents the story's stakes (e.g., giant golden balance scale with runes & chains; towering haunted mansion door; neon rooftop vault; massive stadium scoreboard; futuristic control console). Always construct with:
   - Multi-part structural base, decorative trim, rivets/spikes/ornaments, and **real interlocked 3D chains/cables/pipes** (never flat cylinders).
   - Emissive storytelling details (glowing runes, gauges, flickering bulbs, pulsing gems, LED readouts).
   - At least one **dynamic mechanical state** that changes during the climax (tilting, exploding open, shattering, glowing, blooming, collapsing).
2. **Ground & Foreground**: Use patterned geometry or shader-based tile grids with real beveled seams (cobblestone plaza, cracked asphalt, hardwood planks, desert sandstone, wet alley bricks). Add small grounded scatter (crates, barrels, jars, pebbles, leaves, rugs, debris).
3. **Midground Architecture**: Build modular facades with depth (recessed windows with warm emissive interiors or reflections, window frames, shutters, pitched tiled roofs, awnings, arches, castle turrets, streetlights, market stalls, signs). Avoid flat untextured wall boxes.
4. **Background Vista & Sky**: Layered mountain silhouettes or skyline towers, stylized pine/oak/palm clusters, soft distance haze (`Volume Scatter` or `Mist Pass` compositing), and a custom **Stylized Gradient + Painted Cloud Sky Dome** matched to the scene mood.

---

## 5. PBR Materials & Shading Recipe

Build reusable node-group presets in `bpy`:

- **Stylized Painted Wood / Plaster / Stone**: Base color with subtle Hue/Saturation variation per tile/brick via `Object Info -> Random` or Voronoi, **procedural ambient occlusion (`ShaderNodeAmbientOcclusion`)** darkening creases (`factor 0.25–0.4`), bump/normal micro-grain, `Roughness 0.65–0.85`.
- **Rich Burnished Gold / Brass / Metal**: `Metallic = 0.92–1.0`, `Roughness = 0.18–0.32` (with subtle roughness noise map `±0.08` so highlights feel alive), warm gold `(0.95, 0.72, 0.22)` or dark forged iron `(0.08, 0.08, 0.09)` with edge wear highlight.
- **Cloth / Capes / Tunics**: `Roughness = 0.78–0.92`, `Sheen Weight = 0.35–0.6` (adds velvet-like rim softness), subtle woven normal bump, darkened inner folds via AO.
- **Skin (Stylized Toy-Matte)**: Clean warm tint, `Roughness = 0.42–0.52`, tiny `Subsurface Weight = 0.05–0.1` so harsh sunlight feels lively without looking waxy/photoreal.
- **Emissive Magic / Runes / Lanterns / Gems**: High saturation base + `Emission Strength 6.0–20.0`, paired with compositor `Glare (Fog Glow)` (`threshold=1.5–2.5`, `mix=-0.3` to `0.0`).
- **Stylized Translucent Hair**: `Roughness = 0.35–0.50`, slight anisotropic feel (`Specular IOR Level = 0.55–0.65`) to mimic crisp anime hair sheen.

---

## 6. Color Scripting & Lighting Moods (Genre-Adaptable)

Switch lighting deliberately across story acts so the viewer *feels* the shift instantly:

| Mood Preset | Sun / Key Light | Sky / Fill Light | Practicals / Accents | Best Use |
| --- | --- | --- | --- | --- |
| **Golden Hour Conflict** | Low angle (`12–20°`), warm amber `(1.0, 0.68, 0.35)`, strong shadows | Peach/magenta/violet gradient sky dome + cool lavender fill | Glowing lanterns, torches, gold reflections | Opening hook, climax standoff, epic drama |
| **Crisp Daylight** | High angle (`45–55°`), neutral warm `(1.0, 0.94, 0.84)` | Bright cyan/blue sky + soft white clouds | Vibrant saturated props | Flashback montages, comedy, sports, slice-of-life |
| **Emotional Night** | Cool moonlight `(0.55, 0.68, 1.0)` low intensity | Deep indigo starry sky dome + soft nebula clouds | Warm amber house windows/lamps `(1.0, 0.62, 0.25)` | Heart-to-heart talks, secrets, regret, loneliness |
| **Horror / Thriller** | Harsh rim/back light + deep crushed shadows | Desaturated teal/slate fog (`Mist Pass`) | Flickering single red/green/sodium practicals | Midnight suspense, chases, creepy reveals |
| **Cyber / Sci-Fi** | Cool electric blue/cyan key | Deep purple/midnight horizon | High-contrast magenta/orange neon signs & screens | Futuristic stories, heist, tech thrillers |
| **Power Climax Shift** | Sudden bright zenith key + rim boost | Rapid sky tint shift toward radiant gold/white/crimson | Emissive ground cracks, aura beams, lens bloom | Final reveal, transformation, plot-twist payoff |

**Always verify 3-point separation**: Every hero character must have a crisp rim highlight separating their hair/shoulders from the background.

---

## 7. Camera Grammar & Shot Composition (9:16 Vertical Framing)

Vertical 9:16 framing is narrower horizontally—compose vertically with foreground/midground/background stacking:

- **Safe Zone Rules**:
  - Keep faces and primary action in the **middle 55%** of the frame vertically (`Y: 22%–77%` from top).
  - Reserve bottom `~18–22%` for Shorts UI icons/buttons and optional subtitles.
  - Reserve top `~10%` for clean sky/headroom (avoid clipping crowns/hair/hat tips).
- **Focal Length Strategy**:
  - **22–28mm (Wide)**: Epic low-angle establishing shots, towering setpieces, dynamic speed/impact shots.
  - **35–45mm (Standard)**: Dialogue two-shots, walk-and-talk, action framing, crowd reveals.
  - **55–85mm (Telephoto Close-Up)**: Emotional close-ups, shock reactions, compressed dramatic depth of field (`f/2.8–f/4.0` subtle background bokeh).
- **Mandatory Shot Variety Sequence**:
  - Mix: Extreme Low Angle → High Bird's-Eye → Over-the-Shoulder (OTS) → Medium Close-Up (MCU) → Extreme Close-Up (eyes/feet/hands/prop) → Wide Reveal.
- **Camera Motion**:
  - Add gentle handheld noise (`amplitude 0.008–0.018`, slow freq) on tense scenes.
  - Use **damped spring shake** (`0.15–0.35s`) on impacts, slammed doors, roars, and ground cracks.
  - Use smooth Ease-In-Out dolly-ins on realizations and emotional lines.

---

## 8. Stylized VFX & "Juice" Toolkit

Build lightweight, clean 3D VFX in Blender (never rely on cheap flat stickers):

1. **Puffy Stylized Dust & Smoke**: Clustered icospheres (`Subsurf`, displaced slightly with noise) scaling up rapidly with soft cel-matte cream/grey shader and fading/shrinking out over `0.4–0.9s` on footsteps, landings, slams, and impacts.
2. **Ground Crack Glow**: Pre-modeled radial jagged cracks flush on the ground tile (`Z + 0.005m`) with animated emissive reveal mask radiating outward from the character's foot.
3. **Energy Ribbons / Aura Spirals**: Tapered Bezier curves spiraling around the hero with animated `Bevel Factor Start/End` + bright emissive white/gold/colored shader + compositor Fog Glow.
4. **Impact Frames & Flash Cuts**: Insert `2–3` frames of high-contrast white/gold flash or radial speed-line burst at the exact peak of a climax shout or impact.
5. **Atmospheric Particles**: Drifting golden embers, snow, rain streaks, floating dust motes, or flower petals lit by the key light.
6. **Interactive Environment Reaction**: Make the world react to the climax—e.g., giant flower blooms, lights surge, debris floats upward, birds scatter, leaves blow outward.

---

## 9. Audio Design, Voiceover & Subtitles

### 9.1 Voice Acting & Casting
- Cast distinct voices per role (never read antagonist, mentor, and narrator with the exact same flat tone):
  - **Narrator / Protagonist**: expressive, clear, steady pace with emotional dynamics.
  - **Antagonist / Boss**: deeper pitch/formant, slightly heavier compression, menacing reverb tail on shouts.
  - **Mentor / Emotional Lead**: warmer tone, slower cadence, gentle pauses.
- Trim dead air between sentences to `0.08–0.22s` for tight Shorts retention; keep intentional dramatic silence (`0.35–0.7s`) right before major twists.

### 9.2 Layered SFX & Music
- **Background Music**: Instrumental cinematic score matching the genre; **sidechain-duck `-10 to -14 dB`** under speech, swell cleanly during reveals and pauses.
- **Sync SFX to exact animation frames**:
  - Footstep thuds, cloth whooshes, metallic clanks, door/gate boom, crowd gasp/laughter, ground crack snap, magical rising shimmer, heavy sub-bass drop on climax line.
- **Final Mix**: `loudnorm=I=-14:TP=-1.0:LRA=4` via FFmpeg.

### 9.3 Subtitles (Optional Module — Check User Preference!)
- **Default to OFF** if the user asks for clean / no-subtitle / no-watermark video.
- **When requested** (for voiced storytelling Shorts matching viral style):
  - Display **1 word (or 1–2 short words)** centered at **~23–28% from bottom**.
  - Bold geometric sans-serif (e.g., Montserrat ExtraBold / Impact-style), pure white fill (`#FFFFFF`), heavy crisp black outline (`4–6 px` at 1080p) + soft drop shadow.
  - Subtle pop scale (`108% → 100%` over 3 frames) on spoken emphasis words.

---

## 10. End-to-End Execution Pipeline (for Claude Code)

Follow this modular Python workflow—never cram the entire film into one brittle script:

1. **Step 1 — Script & Shot Breakdown (`story_plan.json`)**
   - Write the script with exact timestamps/beats, voiceover lines, emotion cues, SFX triggers, mood preset, and shot list (camera angle, lens, duration, action, VFX). Verify **mean ASL ≈ 1.4–1.8s**.
2. **Step 2 — Voiceover & Audio Timeline (`audio_master.wav`)**
   - Generate or ingest VO tracks, compute exact word/line timestamps, align shot durations to real audio beats (never guess durations before audio exists!).
3. **Step 3 — Reusable Asset Modules (`assets/`)**
   - `assets/materials.py` (beveled PBR & AO shaders)
   - `assets/faces.py` (procedural/PIL 1024×1024 expression atlases)
   - `assets/characters.py` (articulated beveled R6 rigs, sculpted hair, layered armor/cloth, crowd pool)
   - `assets/environment.py` (hero setpiece, beveled plaza/ground, midground buildings, mountains, sky dome)
   - `assets/vfx.py` (puffy dust, energy ribbons, ground cracks, embers, bloom setup)
4. **Step 4 — Scene Builders & Camera Sequencer (`shots/`)**
   - Build each act/mood in clean Blender scenes (`mood_golden`, `mood_day`, `mood_night`, etc.), animate characters + camera markers + VFX using exact frame ranges derived from `story_plan.json`.
5. **Step 5 — Look-Dev Contact Sheet Verification (Mandatory Gate!)**
   - Before full video render, render **6–8 keyframe preview stills** (hook wide, hero close-up, antagonist low-angle, night emotional shot, montage frame, climax VFX frame).
   - **Visually inspect every still** with an anti-boxiness audit:
     - Are beveled edge highlights visible?
     - Are outfits layered and hair 3D-sculpted (no plain blocks)?
     - Are faces expressive, crisp, and centered properly?
     - Is foreground/midground/background depth clearly readable?
     - Are feet grounded, no clipping/floating/z-fighting?
     - Does each mood have strong rim light and AgX contrast?
   - Fix any weak shot *before* rendering the full sequence.
6. **Step 6 — Final Render & FFmpeg Assembly**
   - Render frames/clips cleanly (`1080×1920`, `30 fps`, PNG sequence preferred for crash safety), mux with mastered `audio_master.wav`, apply optional subtitle burn-in (`libass`), and encode H.264 `yuv420p` (`CRF 16–18`).
   - Run final `ffprobe` + loudness check (`ebur128`) and spot-check output frames across cuts.

---

## 11. Universal Adaptation Examples

Apply this exact architecture to **any** topic without losing visual quality:
- **Fantasy / Action**: Giant runic balance scale or floating fortress, armored kings, lava/ice heroes, golden hour + starry night flashback, aura spirals & booming lotus climax.
- **Horror / Suspense**: Dimly lit hallway/front door at midnight, flashlight cone cutting through fog, peeling wallpaper/beveled floorboards, flickering amber bulb, sweaty terror face swaps, tight telephoto door-handle close-ups, bass heartbeat SFX.
- **Comedy / Slice-of-Life**: Cozy detailed apartment/kitchen/school courtyard, exaggerated elastic arm/face swaps, bright crisp daylight, rapid montage cuts (`0.8–1.2s`) over a tiny silly object (last pizza slice, cursed button, alarm clock), dramatic zoom-in punchlines.
- **Sci-Fi / Mystery**: Rain-slicked neon alley or orbital bay, holographic consoles with emissive glyphs, metallic beveled mechs/suits, cyan/magenta lighting, steam vents & floating dust motes.
- **Historical / Biographical**: Cobblestone ancient city/bazaar/citadel, woven robes/turbans/armor, warm desert sunset, dust clouds behind horses/caravans, dramatic wide crane reveals.

---

## 12. Strict Pre-Delivery Quality Checklist

Before delivering any finished video, verify every item:
- [ ] Zero bare flat-shaded cubes anywhere in foreground or midground.
- [ ] Every hero character has beveled edges, 10+ layered wardrobe parts, sculpted 3D hair, and dynamic face expressions.
- [ ] World features 1 unmistakable hero setpiece + 3-layer depth (foreground / midground / background sky & haze).
- [ ] At least 2–3 distinct color/lighting moods matching story emotion shifts.
- [ ] Mean shot length stays punchy (`~1.4–1.8s` for viral Shorts, unless a slower mood is explicitly requested).
- [ ] Smooth camera motion + secondary character/environment motion in every shot.
- [ ] Clean impact/aura/dust VFX tied to story beats.
- [ ] Audio synced to exact frames and mastered to `-14 LUFS`, `LRA ~3.5–5.0 LU`.
- [ ] Subtitles match user request (OFF by default if clean video requested; 1-word bold outlined lower-middle style if requested).
- [ ] Rendered cleanly with zero artifacts, zero z-fighting, zero floating feet, and zero watermarks.

---

## 13. Skill Activation, User Intent & Scope

Before building anything, identify the requested deliverable and the user's constraints.

- Use this skill when the user explicitly requests a stylized 3D animated story, Short, Reel, TikTok, trailer, or scene sequence.
- Do not force a full cinematic pipeline onto requests for a single image, a simple 2D animation, editing an existing video, or a text-only script. Explain the scope mismatch and use the appropriate workflow instead.
- Preserve the user's requested genre, story, characters, language, duration, aspect ratio, subtitle preference, and visual references.
- If essential information is missing, ask only the smallest number of questions needed. Otherwise, make reasonable, clearly stated assumptions and proceed.
- Never invent factual claims in documentary, educational, religious, or historical stories. Flag uncertain details and separate dramatization from fact.
- Do not depict the Prophet Muhammad. For religious content, follow the user's stated representational boundaries and avoid presenting invented religious quotations as authentic.
- Do not imitate a living artist's exact style. Translate references into general visual traits such as lighting, shape language, palette, and camera grammar.

## 14. Preflight: Environment & Capability Detection

Do not assume Blender, FFmpeg, fonts, audio tools, GPU acceleration, or external assets are installed.

At the start of an execution session:

1. Detect operating system, available Python version, Blender version, FFmpeg/ffprobe availability, CPU/GPU availability, and free disk space.
2. Check the actual Blender render engine identifiers and supported features for the installed version. Do not blindly assume that a setting or node exists in every Blender release.
3. Check whether required Python modules are available inside the Python environment that will execute the script. Blender's bundled Python may differ from system Python.
4. Check input assets, file paths, fonts, audio duration, and write permissions before rendering.
5. Report blockers before starting expensive work.

If a dependency is missing, provide the exact installation command for the detected platform when safe and appropriate. Do not claim installation succeeded until it has been verified.

### Capability profiles

Choose a render profile based on the actual machine and the user's deadline:

| Profile | Use | Suggested approach |
| --- | --- | --- |
| Preview | Fast composition and timing checks | Reduced resolution, samples, and effects |
| Standard | Balanced final delivery | EEVEE where supported, moderate samples and texture sizes |
| High Quality | Powerful workstation or render farm | Higher samples, resolution, and selected Cycles effects |

The quality checklist remains the target, but do not make the project unusable by insisting on expensive settings that the available hardware cannot support. Explain any quality trade-off.

## 15. Project Structure & Reproducibility

Create a clean, portable project instead of one oversized script.

Recommended structure:

```text
project_name/
├── README.md
├── requirements.txt
├── config/
│   ├── project.json
│   └── render_profiles.json
├── scripts/
│   ├── main.py
│   ├── preflight.py
│   ├── build_scene.py
│   ├── render.py
│   └── validate_output.py
├── assets/
│   ├── models/
│   ├── textures/
│   ├── audio/
│   └── fonts/
├── scenes/
├── previews/
├── renders/
├── output/
└── logs/
```

- Keep user-editable settings in `config/project.json`, not scattered through scripts.
- Use relative paths based on the project directory. Avoid machine-specific absolute paths in delivered project files.
- Save a `.blend` file before rendering and save checkpoints after major scene-building stages.
- Make scripts safe to rerun: clean or reuse generated objects predictably, avoid duplicate collections, and do not overwrite user files without warning.
- Record Blender and FFmpeg versions, render settings, asset sources, and the final command in the README.
- Keep large generated renders and temporary caches out of source-control by default. Include a `.gitignore`.

## 16. Script Reliability & Error Recovery

Every execution stage must fail clearly and leave enough information to diagnose the problem.

- Use modular functions with clear inputs and outputs.
- Validate JSON configuration and required fields before scene construction.
- Check that referenced assets exist before loading them.
- Use deterministic random seeds when procedural variation must be reproducible.
- Log progress, warnings, elapsed time, and exceptions to a project log.
- Avoid silently swallowing exceptions. Include the failing stage and a useful error message.
- After a failed render, preserve completed frames and resume from the last valid checkpoint where possible.
- Verify that output files exist and have non-zero size before reporting success.
- Never report a render as complete merely because a process was launched.

For Blender background execution, use the installed executable and verify its exit code. For FFmpeg, capture stderr and check the exit code. Do not assume command-line flags are identical across versions.

## 17. Story & Production Planning Improvements

Before producing assets, create a compact production brief containing:

- One-sentence premise and intended audience.
- Genre, emotional arc, and ending/payoff.
- Main characters and their visual identifiers.
- Location list and reusable environment assets.
- Voiceover/script language and pronunciation notes.
- Target duration and platform.
- Required assets versus optional polish.
- Technical constraints and selected render profile.

### Shot-plan validation

For every shot, include:

- Unique shot ID and start/end time.
- Camera position, target, lens, and movement.
- Character action and facial expression.
- Environment motion and VFX.
- Dialogue or voiceover cue.
- SFX/music cue.
- Lighting and color mood.
- Continuity notes.

Validate that shots cover the full timeline without unintended gaps or overlaps. Ensure dialogue fits the available shot duration. Use the requested pacing as a guide, not a rigid rule that damages emotional clarity.

## 18. Accessibility, Captions & Localization

- Ask for or infer the spoken language from the user's request; do not silently switch languages.
- Preserve names and specialist terms accurately.
- Generate captions from the final approved voiceover, not from an earlier draft.
- Check subtitle spelling, punctuation, timing, line length, contrast, and safe-zone placement.
- Keep captions clear of platform controls and important visual action.
- If the user requests no subtitles, do not burn captions into the video.
- If text is placed inside the 3D scene, proofread it separately because generated textures and render workflows can distort lettering.

## 19. Asset Rights, Privacy & Safe Handling

- Prefer original procedural assets, user-provided assets, or assets with clear reuse permissions.
- Track the source and license of third-party models, textures, fonts, sound effects, and music in `assets/ASSET_CREDITS.md`.
- Do not use copyrighted music or assets without permission. Do not imply that a track is royalty-free unless its license has been checked.
- Do not expose API keys, access tokens, private URLs, credentials, or personal information in scripts, logs, screenshots, or repository commits.
- Put secrets in environment variables or a local ignored `.env` file. Include `.env.example` with placeholder names only.
- Do not run untrusted scripts, downloaded executables, or shell commands without inspecting what they do and obtaining user approval where needed.

## 20. Final Delivery Contract

Before delivery, provide:

1. The actual output file or a verified path/link to it.
2. A concise summary of what was created.
3. The actual resolution, frame rate, duration, codec, and audio status, measured from the exported file.
4. Any known limitations, missing assets, or quality compromises.
5. The project source files and a short README when the user asks for a reusable project.

### Automated validation

Use `ffprobe` to verify:

- Video stream exists and is readable.
- Width, height, frame rate, and duration match the requested target within reasonable tolerance.
- Audio stream exists when audio was requested.
- Codec and pixel format are compatible with the target platform.

Then inspect representative frames from the beginning, middle, end, and major scene transitions. Check for black frames, missing textures, clipping, subtitle errors, and abrupt audio cuts.

Never claim "zero artifacts" or "broadcast quality" without inspection. Describe quality honestly based on the checks actually completed.

## 21. Practical Decision Rules

When quality requirements conflict with time, hardware, or budget:

1. Preserve story clarity and readable character acting first.
2. Preserve correct framing, continuity, and audio intelligibility.
3. Prioritize hero characters and the main setpiece over background detail.
4. Use procedural detail and reusable assets to control production cost.
5. Reduce expensive effects or render settings before reducing output resolution, unless the user approves a lower resolution.
6. Tell the user what was simplified and why.

The skill must optimize for the best achievable result on the available system, not for a theoretical workstation that may not exist.
