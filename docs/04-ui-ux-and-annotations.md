# 04 — Graphical UI/UX (`GPUI`) & Role-Tagged Annotation System

This document specifies the **Rust / GPUI** native desktop studio interface of **Herr Direcktor**, the offscreen viewport-image streaming pattern, the six stage-oriented intermediate editors (covering Stages 1–8), live MCP/agent observability, and the unified human annotation & retake experience for **Director**, **Producer**, and **Writer** roles.

---

## 1. Desktop Studio Shell (`GPUI`) & Visual Language

Herr Direcktor is built natively on **GPUI** (GPU-accelerated Rust UI framework) using a **dark-room grading & NLE aesthetic** (neutral charcoal surfaces `#141518`–`#1E2026`, calibrated neutral grey viewports so lighting color temperatures and film footage are never visually skewed, crisp editor-grade typography, and high-contrast semantic accents).

### Core Viewport Rendering Pattern (`ViewportImage` Stream Component)
Rather than embedding foreign OpenGL/video contexts directly inside UI layout widgets, **all live 3D and video surfaces use a single reusable GPUI image component** that receives decoded RGBA frame streams:
- **Stage 6 (Scene Enacter Studio):** Two `ViewportImage` components (Stage Director 3D View + Active Camera Monitor) receive real-time RGBA frame streams from the **offscreen `raylib` MCP renderer** (via shared-memory ring buffer / local IPC pipe) and forward pointer/orbit/gizmo/pick events back to `raylib`.
- **Stage 7 & 8 (Dailies Screening Room & Final Cut NLE):** The exact same `ViewportImage` pattern receives frame-accurate decoded RGBA frames from a native **FFmpeg** decoder thread—making frame-locked **split-wipe comparisons** (Enacter stream on the left vs. AI Film Take stream on the right) and GPUI telestrator/mimic-tag overlays completely native and flicker-free.

### Global Chrome Layout

```text
+---------------------------------------------------------------------------------------------------+
| [Project: Rain in Vienna ▾]  [1 Script] [2 Cast/Looks] [3 Strips] [4 Enacter*] [5 Dailies] [6 Cut]|
| [▶ Run Book→Cut | Mode: Autonomous ▾] [Role: ● DIRECTOR (Alt+1) ▾] [Branch: main ▾] [Agents: 3]  |
+------------------+------------------------------------------------------------+-------------------+
| SCENE / SHOT     |                                                            | ANNOTATIONS &     |
| NAVIGATOR        |                                                            | RETAKE QUEUE      |
|                  |                 ACTIVE STAGE EDITOR                        |                   |
| ▾ Sc 04 Apt      |        (Direct Editing + Live AI Agent Updates:            | [● Dir] f42-78    |
|   • Sh 04_01 ✓   |    Script / Cast+Looks / Strips / Enacter / Dailies / NLE) |  Slow headlight   |
|   ▸ Sh 04_02 ★   |                                                            |  sweep by 2x      |
|     ├ take_001   |                                                            | [● Wrt] f40       |
|     └ take_002*  |                                                            |  Tighten line 12  |
|   • Sh 04_03     |                                                            |                   |
|                  |                                                            | [ Plan Retake ▶ ] |
+------------------+------------------------------------------------------------+-------------------+
| BOTTOM DOCK: [ Timeline / Curves / Mimic & Audio Tracks ]  [ Live MCP & Agent Stream ]  [ Log ]   |
+---------------------------------------------------------------------------------------------------+
```

### Persistent Controls
1. **Autonomous Pipeline Runner (`▶ Run Book → Cut` / `⏸ Pause` / Mode: `Autonomous` vs `Gated`):**
   - Launches full end-to-end AI execution across Stages 1–8 (live progress badges animate on the Stage Switcher as agents advance).
   - The human user can pause at any second, jump into any intermediate stage editor, apply direct manual corrections or drop annotations, and resume from that point—downstream stages automatically re-sync via the DAG.
2. **Stage Switcher:** Instant switching across all six intermediate editors (covering S1–S8) without losing playback position (frame-synced across Stages 5, 6, 7, and 8 for the active scene/shot).
3. **Active Role Selector (`Alt+1` Director / `Alt+2` Producer / `Alt+3` Writer):**
   - Changes the color coding, preset category tags, and default agent routing of every new annotation created by the user.
   - Allows filtering the annotation drawer and timeline markers by role (e.g., *"Show only unresolved Writer notes"*).
4. **Live MCP & Code Mode Inspector Drawer:**
   - Displays a real-time feed of every **Code Mode JS script** (`enacter.eval_script`, `studio.eval_script`) and atomic MCP call (`inspect.capture_preview`, `render.export_conditioning_bundle`) executed by AI agents.
   - Clicking any entry reveals the syntax-highlighted JS source and resulting declarative manifest diff, lets the user **tweak & re-run** a script directly, jump the editor to modified entities/frames, click **Lock Entity (`🔒`)**, or **Revert Transaction** in one `Ctrl/Cmd+Z` undo step.
5. **Budget & Compute Pill:** Shows active session spend, local GPU utilization, and current render tier (`Proxy Daily` vs. `Master`).

---

## 2. Intermediate Stage Editors (Direct Human Intervention + AI Live Sync)

Because humans must be able to intervene and apply direct corrections at **any** point—not only via text notes—every intermediate stage provides a first-class interactive editor backed by the exact same canonical manifests that AI agents manipulate. Any manually edited element can be toggled **Locked (`🔒`)** so future AI passes preserve human edits.

### 2.1 Script & Production Breakdown Editor (Stages 1 & 2)
- **Three-Column Direct Editor:**
  - *Left:* Source Book/Manuscript viewer with highlighted passages linked to screenplay scenes (in Book Adaptation mode) or Scene Outline.
  - *Center:* Full interactive **Screenplay Editor** (Fountain syntax, direct editing of sluglines, action, dialogue, beat markers, emotional subtext chips, and **Writer** annotation margins).
  - *Right:* Tabbed **Production Design & Shot-List Editor** (**Locations**, **Props**, **Lighting Motifs**, **Scene Breakdowns**, **Shot List**). Directly edit room floorplan dimensions, practical light placements, prop references, or add/remove shots.
- **Pipeline Triggers:** *"Run Full Autonomous Movie"*, *"Adapt Chapter → Scenes"*, *"Rebuild Breakdown"*, *"Proceed to Casting & Looks ▶"*.

---

### 2.2 Casting Studio & Costumes/Makeup Wardrobe Room (Stages 3 & 4)
Dedicated two-tab editor separating **permanent actor identity** from **reusable, scene-bound wardrobe & makeup looks**:

- **Tab A — Casting Studio (`Algorithmic Face, Body & Voice Composer` — Stage 3):**
  - *Role Roster (Left):* Every speaking/featured role extracted from the script with lock (`🔒`) status.
  - *Live Schematic Preview & Audition Slate (Center):*
    - Interactive GPUI `ViewportImage` streamed directly from `raylib` displaying the actor's **algorithmically generated schematic Head & Full-Body model**—freely rotatable in 3D or toggled to the deterministic **4-View Turnaround Sheet** (Front, 3/4 Left, 3/4 Right, Profile) so the Director sees the exact suggestive silhouette and facial planes that will feed Stage 6 and Stage 7.
    - Side-by-side **Audition Strip** comparing 2–4 candidate genomes generated by the Casting Director Agent, with one-click **Blend Two Candidates** (`50/50` or custom slider) or **Mutate Seed**.
  - *Structured Parametric Composer (Right):*
    - **Face Sample Mixer & Sliders:** Pick & blend modular sample archetypes (skull/jaw, brow, eyes, nose, lips, ears, hair base, scars/marks, skin palette) and fine-tune normalized anatomical sliders (`jaw_width`, `cheekbone_prominence`, `eye_spacing`, `nose_bridge_height`, `apparent_age`) with instant real-time updates in the schematic preview.
    - **Body Sample Mixer & Metrics:** Blend body archetypes (`lean_athletic`, `tall_angular`, etc.) and adjust exact `height_m`, shoulder width, waist/hip, limb ratios, and posture archetype (updating the Stage 6 3D mannequin rig live).
    - **Voice Audition & Optional Photoreal Anchor:** Audition sample screenplay lines in the actor's `voice_profile_id`, and optionally trigger a single photoreal portrait projection strictly anchored to the locked schematic turnaround if required by the configured video-gen backend.
  - *Lock Cast Identity (`🔒`):* Locks `face_genome`, `body_genome`, derived schematic turnarounds, and `voice_profile_id` for film-wide character coherence.

- **Tab B — Costumes & Makeup Wardrobe Room (`Reusable Scene Looks` — Stage 4):**
  - *Look Composer (Top/Left):* Select a locked Cast Actor and compose a **Costume & Makeup Look** (garments, accessories, hair styling, makeup, weathering/rain/bruising/injury), optionally inheriting from a `parent_look_id` (e.g., *"Fork `trench_fresh` → add rain-soaked shoulders + left cheek bruise"*). Displays the generated full-body dressed turnaround + hair/makeup close-up sheet strictly conditioned on the locked Cast Identity Pack.
  - *Scene / Keyframe / Take Reuse Matrix (Bottom/Right):* Interactive grid mapping each `look_id` across all scenes (`Sc 01` … `Sc 24`) with one-click checkboxes to assign or reuse a look across multiple scenes, plus optional drill-down overrides for specific keyframes or takes. Hovering any look highlights every downstream scene/shot that will update if that look is modified.

---

### 2.3 Scene Keyframe Strip Editor (`poses, dialogue, set` — Stage 5)
Designed around the **comic-strip-like keyframe cutout** metaphor with direct editing of every structured field feeding Stage 6:
- **Horizontal Scene Strips:** Each scene is rendered as a scrollable horizontal filmstrip row of cutout cards. Shots with multiple beats display grouped sub-panels (`Start` → `Turn` → `End`).
- **Cutout Card Anatomy & Direct Editing:**
  - Aspect-ratio-locked artwork with a toggleable **Cutout Layer View** (separating foreground subject cutouts from background set staging) plus in-place regenerate/inpaint/upload-replacement actions.
  - Inline editable structured tabs/chips on every card:
    - **`Poses`:** Edit actor (`cast_actor_id`), active **`look_id` badge** (quick-swap any Stage 4 Costume/Makeup Look for this panel!), screen zone, posture descriptor, gesture, gaze target, and mimic cue.
    - **`Dialogue`:** Edit linked dialogue line text, speaker, and vocal delivery cue directly on the beat.
    - **`Set`:** Edit active location ID, visible set props/architecture, and lighting mood note.
  - Visual overlays: framing badge (`MS`, `CU`, `OTS`), directional camera movement arrow glyph, **Lighting Motif** swatch pill, and beat duration bar in frames/seconds.
  - Inline **Lock Padlock (`🔒`)** icon (prevents agents from regenerating an approved panel) and **Annotate** trigger.
- **Direct Manipulation:** Drag cards to reorder beats, drag card edge handles to change estimated shot duration, click `+ Insert Cutout Beat` between panels, or click **"Enact Scene in `raylib` ▶"**.

---

### 2.4 Scene Enacter Studio (`raylib` Native 3D Editor — Stage 6)
The Scene Enacter Studio makes **precision cameras, suggestive moving lights, and actor mimic tags** immediately legible and directly editable alongside the AI agents.

```text
+--------------------------------------------+--------------------------------------------+
| STAGE DIRECTOR VIEW (3D Orbit / Top-Down)  | ACTIVE CAMERA MONITOR (2.39:1 Gate)        |
|                                            | [Pass: Lit RGB ▾] [☑ Mimic HUD] [☑ Guides] |
|   [Cam Dolly Spline]  \  /  (Gobo Beam)    |   +------------------------------------+   |
|         ○─────────────▶●    ╲              |   |  [ELENA: guarded dread (0.9)]      |   |
|                               ╲  [Elena]   |   |  [gaze -> MARCUS]                  |   |
|   [Headlight Sweep Path] ══════▶ 🧍        |   |         (Schematic Lit Actor)      |   |
|                                            |   |   ////// Venetian Blind Shadows    |   |
|   [Backend: Native raylib ▾] [60+ FPS]     |   +------------------------------------+   |
+--------------------------------------------+--------------------------------------------+
| TIMELINE & CURVE EDITOR (Frame 0 ──────────────────|48─────────────────────────── 144)  |
| ▾ CAMERAS      [ sh_04_01: 35mm Push-In ]──[whip]──[ sh_04_02: 85mm Rack Focus      ]   |
|   • Focal mm   ─────────────────────────────── 85mm ────────────────────────────────    |
|   • Focus Dist ───────── 2.4m (glass) ╱─────── 1.1m (elena.eyes) ───────────────────    |
| ▾ LIGHTS       ⚡ Cue: "Headlight Sweep" [f20 ━━━━━━━━━━━━━━▶ f92]                      |
|   • headlight  pos-spline ●══════════●  kelvin [5600K ░░░░░░▶ 3800K]  EV curve ╱╲       |
|   • key_lamp   intensity ━━━━━━━━━━━━╲___ (dim to silhouette)                           |
| ▾ ACTORS       [Elena] path: doorway → window                                           |
|   • mimic/face           [guarded composure ──▶ quiet dread (0.9)]                      |
|   • mimic/eyes                        [avoiding gaze]──[locks fiercely -> Marcus]       |
|   • dialogue                      ["You left the door unlatched." (whispered)]          |
+-----------------------------------------------------------------------------------------+
```

#### Key Direct Editing Features
- **Split 3D Stage + Camera Monitor (GPUI `ViewportImage` Streams ← Offscreen `raylib`):**
  - *Stage Director View:* Plain GPUI image surface streaming the offscreen `raylib` director camera, visualizing invisible cinematic machinery—camera frustums, dolly spline tracks, light cones, gobo projection rays, light motion paths, negative-fill flags, and actor blocking arcs. Pointer drags and clicks on the GPUI image forward straight to `raylib` 3D transform/rotation gizmos and raycast picking; every edit syncs directly to the MCP scene graph.
  - *Active Camera Monitor:* Plain GPUI image surface streaming the active cinema camera (aspect mask, focal length, DoF focus plane) with a single-click **G-Buffer Pass Peek Switcher** (`Lit RGB`, `Lighting/Irradiance Only`, `Depth`, `Normals`, `Optical Flow`, `Instance Masks`, `Pose Skeleton`, `Tag Overlay`).
  - *Optional Tier 2 Handoff:* Keep the default **Offscreen `raylib` (Option A)** active for instant staging and conditioning export, with an optional per-shot dropdown to send a specific hero shot to an external **Blender** MCP adapter if desired.
- **Character & Mimic Tag HUD & Inspector:**
  - Floating semantic tag badges track each mannequin's head/body in the Camera Monitor (toggleable).
  - Clicking a mimic pill on the timeline opens an inline editor to change textual description, micro-tags, target bone/region, gaze target, and intensity curve—or add a **Director** note asking the Blocking/Mimic agent to revise it.
- **Expressive Lighting Ribbon & Curve Editor:**
  - Light lanes display live **color-temperature & gel gradient bars** directly on the timeline; drag Bezier handles to reshape sweep timing, dimming curves, gobo rotation, or Kelvin shifts.

---

### 2.5 Scene Dailies, Voice & Sound Editor (Stage 7)
Built for reviewing and directly refining the **parallel visual, voice, and scene-sound takes** produced for each scene:
- **Interactive Visual Comparison Modes:**
  - *Draggable Split Wipe:* Drag a vertical curtain across the live playing video to compare **Enacter Schematic / Lighting-Only Pass** (left) vs. **Generated Film Take** (right) frame-for-frame.
  - *Side-by-Side A/B:* Compare `take_001` vs. `take_002` (or `Proxy` vs. `Master`) synchronized to the exact frame, plus quick-peek pin cards of the locked **Cast Identity** and active **Costume & Makeup Look** reference sheets to verify zero character/wardrobe drift.
  - *Mimic Tag Subtitle Strip:* Optional bottom ticker showing the active `mimic_tags` and dialogue cues at the current playhead frame.
- **Parallel Scene Audio Sub-Timeline (Direct Voice & Sound Editing):**
  - Displays the scene's **Voice / ADR stems** (with waveform, dialogue text, viseme markers, and speaker pan) alongside **Scene Foley** and **Room Ambience** tracks right under the shot player.
  - Humans can directly **slip audio timing** by frames, adjust per-stem gain/pan, mute/solo tracks, trigger a **Voice-Only Re-roll** (e.g., tweak delivery prompt or seed without re-rendering video), or swap/trim individual foley hits (footsteps, latch click, passing car) before sending the audiovisual take to Stage 8.
- **Take Branching & Conditioning Controls:** Horizontal/tree strip of all takes per shot with QA alignment scores (Silhouette IoU, Lighting Correlation, Cast Identity Similarity, Look Continuity, A/V Sync), direct conditioning weight sliders (`lit_rgb`, `lighting_irradiance`, `depth`, `pose_skeleton`, `instance_mask`), seed override, one-click **Set Active Take**, and **Promote Proxy → Master**.

---

### 2.6 Final Cut NLE & Mix Editor (Stage 8)
- **Multi-Track Editorial & Chaining Timeline:**
  - Video tracks (`V1`, `V2`) where every chained scene/shot clip displays its shot ID, active take badge (with inline dropdown to hot-swap sibling takes directly on the edit!), and continuity warnings if an upstream stage was edited.
  - Synchronized audio buses: `Dialogue / ADR` (from Stage 7), `Scene Foley` (from Stage 7), `Ambience`, and `Musical Score` (Stage 8).
- **Direct Editorial Controls:** Ripple/roll trim, razor split, J-cut / L-cut audio slip, optical transition handles, clip color-matching tweaks, volume automation/ducking curves, playback with full mix metering, and **Master Export** (MP4/ProRes + OpenTimelineIO `.otio`).

---

## 3. Unified Human Annotation & Retake System

Annotations work identically across **Stages 1–8** so the human filmmaker never has to leave the frame, cast sheet, look card, or scene they are inspecting.

### 3.1 Creating an Annotation
1. **Select Role Context:** Ensure the top-bar Role Pill matches the hat you are wearing (`Director`, `Producer`, or `Writer`).
2. **Anchor Temporally:** Click the current frame (`f48`) or drag an In/Out range (`[f42..f78]`) on any timeline (or attach directly to a Cast Actor or Costume/Makeup Look asset in Stages 3–4).
3. **Anchor Spatially (Visual Stages S3–S7):**
   - Use the **Telestrator Overlay Toolbar** directly on the reference sheet, cutout, viewport, or video:
     - `Pin` (point marker)
     - `Box` (region highlight—e.g., around an actor's face, collar/bruise, or shadow area)
     - `Arrow` (motion vector—e.g., show desired camera pan or light sweep direction)
     - `Freehand` (quick sketch markup saved as SVG overlay)
   - **Smart Entity Snap:** Because Stage 6 has the 3D scene graph and Stage 7 has the synchronized `instance_mask` pass, clicking inside an actor, prop, or light automatically suggests binding `entity_ref` (e.g., *"Attach to `actor_elena` / `look_elena_trench_soaked_bruised`?"*).
4. **Tag & Describe:** Choose a category (`casting`, `costume_makeup`, `lighting`, `camera`, `blocking`, `mimic_performance`, `dialogue_story`, `visual_style`, `pacing_budget`, `continuity`) and write the note.

### 3.2 Role-Specific Defaults & Affordances

| Role | Accent Color | Default Categories | Typical Actions |
| :--- | :--- | :--- | :--- |
| **Director** | Amber (`#F59E0B`) | `casting`, `costume_makeup`, `lighting`, `camera`, `blocking`, `mimic_performance`, `visual_style` | Cast face/body direction, costume/makeup tweaks, telestrator framing/light arrows, mimic performance tweaks, take A/B approval |
| **Writer** | Cobalt (`#3B82F6`) | `dialogue_story`, `mimic_performance`, `continuity` | Line rewrites, subtext adjustments, beat additions/cuts linked to screenplay lines |
| **Producer** | Emerald (`#10B981`) | `pacing_budget`, `continuity`, `costume_makeup`, `approval_gate` | Runtime trim targets, wardrobe/location reuse locks across scenes, switching proxy vs. master render budget |

### 3.3 The Retake Execution Flow

```mermaid
flowchart LR
    A["Human drops 1..N<br/>Role-Tagged Annotations"] --> B["Click 'Plan Retake'"]
    B --> C["Orchestrator Displays<br/>Retake Plan & DAG Preview"]
    C --> D{"Human Confirms<br/>(or edits locks/tier)"}
    D -->|Confirm| E["Agents Execute Minimal<br/>Scoped Patch & New Take Branch"]
    E --> F["Screening Room Opens<br/>A/B Diff: Old vs New Take"]
    F -->|Approve| G["Annotations Marked<br/>'Resolved by take_NNN'"]
    F -->|Refine| A
```

1. **Retake Plan Modal:** Before spending tokens or GPU time, Herr Direcktor presents a transparent **Retake Plan**:
   - Lists the bundled annotations and their target entities/frames.
   - Lists exactly which AI agents will run (e.g., `Gaffer Agent` → `Enacter Render (Lit + Irradiance only)` → `Film-Gen Director`).
   - Shows which cached passes and locked entities will be preserved untouched.
   - Displays estimated runtime and API/GPU cost, with a toggle between `Proxy Daily` and `Master`.
2. **Auditability & Resolution:** Once the new take completes, the Screening Room automatically queues an A/B comparison between `parent_take_id` and the new take, with the original annotations pinned on the timeline so the user can verify every note was satisfied before marking them **Resolved**.

---

## 4. Accessibility, Ergonomics & Keyboard-First Speed

- **Transport & Scrubbing:** Standard NLE shortcuts (`J` / `K` / `L` shuttle, `,` / `.` single-frame step, `I` / `O` mark annotation range, `Space` play/pause).
- **Quick Annotate:** Press `M` at any frame to drop an annotation immediately under the active Role (`Alt+1` Director, `Alt+2` Producer, `Alt+3` Writer).
- **Viewport Pass Hotkeys (Stage 6 & 7):** `1` Lit RGB, `2` Lighting/Irradiance Only, `3` Depth, `4` Normals, `5` Instance Masks, `6` Pose Skeleton, `T` Toggle Character/Mimic Tag HUD, `W` Toggle Wipe Comparison.
- **Global Undo/Redo:** Unified `Ctrl/Cmd+Z` stack spanning both manual UI edits and individual AI agent MCP calls.
