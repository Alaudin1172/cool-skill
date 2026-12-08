---
name: "what-if-cartoon-short"
description: "Make a vertical (9:16) animated 'What If…?' explainer in English: a recurring stick-figure host in cinematic 3D worlds (space, city, beach, kitchen), a timeline ladder (1 minute → 1 hour → 1 day → 1 year later), word-by-word captions, music and SFX at half the voice level. Researches the scenario with sources, writes the script, then turns the user's voiceover into a finished MP4 plus a YouTube publishing pack. Use when the user gives a 'what if' question, asks for ideas for the channel, or uploads a voiceover for a what-if video."
---

# What-If cartoon explainer: question → researched script → voiceover → finished MP4

Output: 1080x1920, 30 fps, exactly as long as the voiceover. **Short mode** ≤ 60 s (the default). **Long mode** 3-6 min (see 6.0 for the render cost; tell the user before starting). The voice is never edited. Music and SFX are synthesized and sit at **50 % of the voice level**. Captions appear one word at a time, plus a stage label ("1 HOUR LATER") at the top whenever the script jumps in time. Narration is **English**.

## 1. The channel brand (keep it identical in every video)
- **Host**: a recurring stick-figure professor (`who:'host'` in `sticks.js`: wild grey hair, round glasses, white coat, blue bow tie). Ask the user once for a name and a catchphrase, and reuse them (for example an opening "Let's find out…" and a closing line). The host stands inside the scene and reacts with his face (shock → worried → smug); he never speaks on screen.
- **Same ladder every time**: hook question → timeline stages → twist → payoff. Viewers learn the rhythm.
- **Same look**: same captions, same stage-label pill, same colours, same end-card gag style.
- **Title forms**: "What If <huge change>?" / "What If <everyone> <did X> at once?" / "What Happens If <number> …". Keep titles under 60 characters.
- Style reference: `kit/reference/` has contact sheets of the stick-figure explainer look this is modelled on. Stories, jokes and shots are always original; never copy another creator's video.

## 2. Rules
- **Accuracy first.** Every factual claim comes from a web search done for this video. Write `work/sources.md` (claim → source URL). Say "scientists estimate / models suggest" for estimates and "nobody knows" when true. No invented numbers. If sources disagree, say so in the script or pick the more conservative number.
- **Health and safety scenarios** (sleep, food, injuries): general information only, no instructions, and add one short line ("this isn't medical advice") in the script. Nothing graphic.
- No real, named living people as characters, no brand mascots or logos, nothing political.
- Never edit or re-time the voice. Every visual reaction lands 0-3 frames before its word.
- **Audio**: music = 50 % of the voice's gated RMS (−6 dB); SFX peaks = 50 % of the voice peak, capped at 0.7× the voice peak; `tools/mix.py` does this. One linear gain (to −14 LUFS) and a −1 dBFS limiter go on the whole mix in `tools/finish.py`. No ducking or compression.
- Keep the user informed with a task list. Send a stills contact sheet before the long render. Be honest in the final message about anything approximate (timing from silence detection, stylised planet textures, estimates).

## 3. Intake (always first)
- The user may send (a) a what-if question, (b) "give me ideas", or (c) a finished voiceover (plus ideally its script text).
- (a) → go to section 5 (research + script). (b) → section 4. (c) → skip to section 6; with no script text, ask for it, because Claude cannot hear audio and timing needs the words.
- Ask only: **Short (≤60 s) or Long (3-6 min)?** Default Short. Narration language is English.

## 4. Ideas (when asked)
Give 10 numbered ideas in one reply. Each has: **Title**, **Hook line** (the question plus the first shocking consequence), **The twist** (the surprising later consequence), **Visual moments** (3 big pictures), **Sources** (2-3 reliable sources you found), and an **RPM note** (money/economy topics pay more; see below).
Mix the 10: about 3 planet/space, 2 body/nature, 2 technology/society, 3 money/economy (finance and business topics attract higher ad rates, so keep about a third of the channel there). Topic banks that never run out: planets and space, human body, nature and animals, technology (internet, AI, GPS, power grid), cities and infrastructure, money and economies (currencies, banks, taxes, salaries), history what-ifs ("what if X had not been invented").
Avoid ideas that need unsupported speculation or cannot be shown simply. If an idea is a viral claim, verify it before offering it.

## 5. Research and script
1. Web-search the scenario: authoritative sources (space agencies, universities, major encyclopaedias, peer-reviewed summaries, central banks for economics). Collect the key numbers and the order of consequences. Save `work/sources.md`.
2. Write the narration (no stage directions). Words per second: about 3.2 for a lively narrator, 2.6 for a deep one. Short: 150-200 words. Long: 900-1,100 words.
   - **Hook (first 3 s)**: the question, then the first consequence. No intro, no "welcome back".
   - **Ladder**: 4-6 stages, each opening with its time marker so the label tool can catch it ("In the first minute…", "After one day…", "One year later…"). One consequence per stage, escalating. One exaggeration joke.
   - **Twist**: the counterintuitive consequence ("and the strangest part…").
   - **Payoff**: could it really happen? (one honest line) and a closing gag that lands on the last word.
   - Plain spoken English, contractions, 8-15 word sentences, numbers as words, units in plain words. Never describe what the viewer already sees.
3. Reply with: the script in a copyable block (word count, estimated length), a one-paragraph visual plan, the key sources, and recording tips (one steady narrator, ElevenLabs speed 1.05-1.1 works, mp3/wav without music, natural pauses). End with "Upload the voiceover when it's ready."

## 6. Build (after the voiceover arrives). Do everything without stopping.

### 6.0 Environment facts (learned the hard way)
- Tool calls stop at about 300 s and **background processes die when the call returns**. Render in foreground batches: `RESUME=1 CAST=sticks node render.mjs frames "0-N" 268`, repeated until `ls frames | wc -l` equals the frame count. The static server must start inside node (`serve.mjs` does).
- CPU WebGL (1 core, 1080x1920, MSAA 2): about 2.5-4 s per frame; depth of field adds ~2 s on those frames. A 48 s Short ≈ 1,450 frames ≈ 70-90 min ≈ 15-20 batches. **Long mode**: 4-6 min is 7,000-10,000 frames, i.e. roughly 6-10 hours here. Tell the user before starting and let them choose Short, a shorter Long, or a GPU machine (the kit's scripts should run much faster with a real GPU browser by dropping the swiftshader flags in `render.mjs`; this is untested). `MS=0` saves ~0.7 s/frame but is jagged.
- Only `npm i three@0.160.0` needs the network. Never disable TLS or bypass the proxy. View files by absolute path (`/root/...`), not `/home/claude`.

### 6.1 Get the kit
`find / -name SKILL.md -path "*what-if-cartoon-short*" 2>/dev/null` → `kit/` is next to this file. Run `bash <skill>/kit/tools/setup.sh ~/shorts/<slug>`. If `kit/` is missing, tell the user in one line and ask for the zip.
Kit: `engine/web/main.js` (renderer, toon materials, ink pass, depth of field, sky/stars, ground/sea, cards, effects; story-agnostic, calls into `story.js`), `worlds.js` (**space**: Earth with atmosphere, Moon, sun glow; **city**: skyline with lit/dark windows, street lamps, cars), `sticks.js` (stick-figure cast incl. the `host`), `paint.js` (painted textures), `chars.js` (effects cards), `story.example.js` (a working What-If sample: space → vanish → city → host close-up → Earth), `story.lighthouse.example.js` (older beach/kitchen/map example), `tools/` (timing, captions + stage labels, labels_from_script, mix, finish, contact sheets), `audio/synth.py` + `build.example.py`.
Render with `CAST=sticks`. Worlds are selected per shot with `world:'space'|'city'|'beach'|'kitchen'` in `SHOTS`; per-frame world state comes from an optional `worldAt(f)` (`earthRot`, `moonPos`, `moonVis`, `cityLit`, `skyMoon`). Light presets: `day`, `night`, `blackout`, `space` (add more in `LIGHTS`). **New settings are built per story** by following the pattern in `worlds.js` (a group placed far from the origin, built from primitives with painted textures, shown by the shot's `world`). The Earth and Moon textures are stylised, not real maps; say so if asked.

### 6.2 Timing
`python3 timing.py voice.mp3 script.txt --out work` → `work/phrases.json` (silence detection + syllable alignment, no speech recognition). Check that pauses fall at sentence ends. Timing inside long sentences is estimated; say so in the final message.

### 6.3 Shot plan (`work/PLAN.md`)
One row per shot: frames, words, world, light, camera move, host pose/expression, effects, SFX. Rules:
- **One shot per ladder stage** (about 6-12 s in Short mode). Few hard cuts, constant camera: orbit, push, crane, fly from space down to the city. A 6-frame flash (≤0.9) marks each time jump.
- Frame 0 is already the hook image: the "before" scene, then the change hits on the first beat (the Moon vanishes, the lights go out) with a kick (shake) + SFX.
- The host reacts in every stage: shock in the first, worry as it escalates, smug at the twist. At least one head-fills-the-frame close-up per video.
- Show consequences with the world: light presets (`day` → `blackout`), `cityLit`, water level, shaking camera, simple props. Scale gags are cheap and effective (tiny host, huge Earth).
- Money what-ifs: use the city world with signs, stacks of coins/notes as props, simple bar-chart props, a map view for countries.
- Narrow vertical frame: horizontal half-width = d·tan(hfov/2), hfov = 2·atan(tan(vfov/2)·0.5625). Stagger characters in depth. Project key points through the camera in Node before trusting a framing.

### 6.4 Look check, captions, stage labels
- Render stills at each shot's middle plus the transitions (`CAST=sticks node render.mjs stills/a "5,40,..."`, then `python3 sheet.py stills/a stills/sheet_a.jpg 6`) and fix: subject cropped or too small, camera inside geometry, planet too large for the frame, a card under 2 m from the camera, wrong tint. Send the sheet to the user with a one-line shot summary, then render.
- `python3 labels_from_script.py work/phrases.json work/labels.json` finds the time-stage phrases; edit the JSON by hand if needed. Then `python3 captions.py work/phrases.json captions.ass --labels work/labels.json`. Check one burned-in frame.

### 6.5 Sound
Rewrite the cue table in `audio/build.py` (synths stay): a whoosh on each camera move or time jump, a low boom + shimmer when the change happens, thuds on impacts, a rising tone for the ladder, ting on reveals, a sting on the twist, quiet ambience (wind, city hum, silence in space). Music: a short curious plucked loop that thins out at the twist. Build stems, then `python3 mix.py voice.mp3 audio/music.wav audio/sfx.wav audio/mix.wav` and confirm music shows −6.0 dB. Lock picture timing first.

### 6.6 Render + finish
1. Render in ≤268 s batches (6.0) until all frames exist; re-render only an edited shot's range afterwards.
2. `python3 finish.py --ass captions.ass --audio audio/mix.wav --out out/final.mp4` (one gain to −14 LUFS, −1 dBFS limiter, H.264 CRF 18 + AAC, black/white/frozen-frame QA, `out/final_qa.jpg`). Look at the QA sheet. A frozen span usually means a settled camera: add a creeping push and re-render only those frames.
3. **Publishing pack** (`out/publish.md`): 3 title options (under 60 characters), a description (hook line, 2-3 sentence summary, chapter timestamps from the ladder, sources list from `work/sources.md`), 10-12 tags, 5 hashtags, and a thumbnail idea (host reacting + the changed world).
4. Deliver the MP4, the contact sheet, `sources.md` and `publish.md` with a few lines per shot. State plainly what is approximate or untested.

## Engine gotchas (keep them if you change the engine)
- `#include <fog_vertex>` / `<fog_fragment>` / `<colorspace_fragment>` go on their own lines; put `<colorspace_fragment>` after the last `gl_FragColor` assignment.
- The normal+depth pass swaps materials per mesh (world → normal/depth, cards → alpha-tested mask, sky/stars/glows hidden, water → its own shader). The target is FloatType RGBA cleared to alpha 0; shaders read alpha ≤ 0 as far.
- Ink goes on the near side of depth jumps only; width ≈ 5 px near → 3.2 px far at 1080; it fades at ~140-520 m. Depth of field skips pixels whose circle is under 0.6 px (this keeps wide shots cheap).
- Space scenes: the camera far plane is 900; keep planets within ~100 m of the camera and fog far at 9000.
- Three.js: `mesh.position` is read-only (use `.set()`); GLSL needs a semicolon before a closing brace.
- Everything in `story.js` is a pure function of the frame number.
