# 01 — Production Pipeline & Specialized AI Agents

This document defines the eight-stage filmmaking pipeline of **Herr Direcktor**, the specialized AI agents operating at each stage, their inputs/outputs, continuity enforcement rules, and how human review notes route back into targeted re-takes.

---

## 1. Pipeline Overview & Autonomous Execution Modes

**Herr Direcktor** is designed so specialized AI agents can **drive every single stage autonomously from start to finish**:

> **Book / Script → Structured Script → Breakdown & Production Design → Casting (`face, body, voice`) → Costumes & Makeup (`reusable scene looks`) → Scene Keyframes (`poses, dialogue, set`) → Scene Enacter (`raylib` MCP) → Parallel Scene Filming, Voice & Sound → Chaining, Score & Final Cut**

Every stage exposes **MCP + Embedded JS Code Mode** (`studio.eval_script` / `enacter.eval_script` running inside a sandboxed `rquickjs` engine against compact TypeScript `.d.ts` API declarations) alongside atomic inspection/render tools. This lets agents compose complex multi-entity mutations, trigonometry for camera/light choreography, and multi-shot NLE loops in a single turn—without tool-schema bloat or dozens of sequential round trips—while every script executes transactionally into canonical manifests.

### Supported Execution Modes
- **Autonomous End-to-End Mode *(Default Capability)*:** The user supplies a book or script (plus optional genre/tone brief and budget cap) and starts the pipeline. Specialized AI agents execute S1 → S8 autonomously, resolving QA flags via bounded self-retake loops (e.g., max 2 automatic retries per shot), and deliver a complete, watchable **First Cut** ready for human screening and annotation.
- **Stage-Gated Interactive Mode *(Optional)*:** The user can toggle pause gates on any stage (e.g., *"Pause after Casting"*, *"Pause after Costumes & Makeup"*, or *"Pause after Scene Keyframes"*) to inspect or edit before the AI continues.
- **Retake Loop Mode:** At any time during or after an autonomous run, the human user (tagged as **Director**, **Producer**, or **Writer**) attaches frame/region annotations and triggers a targeted retake across only the affected stages.

| Stage | Name | Input Artifacts | Output Artifacts | AI Control Surface |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | **Source Ingestion & Script Adaptation** | Book (EPUB/PDF/MD/TXT) or Script (Fountain/FDX) | Structured Screenplay, Act/Sequence Outline, Beat Sheet | `studio.eval_script` (`script.*` SDK) |
| **S2** | **Breakdown & Production Design** | Structured Screenplay, Visual/Director Style Brief | Scene Breakdowns, Location Blueprints, Props, Visual & Lighting Motifs, Preliminary Shot List | `studio.eval_script` (`bible.*` SDK) |
| **S3** | **Casting *(Face, Body & Voice)*** | Script Character Profiles, Style Brief, optional user photo refs | **Cast Actor Identity Packs**: chosen/composed Face & Body multi-angle reference sheets, exact body proportions (for Enacter rigs), Voice Profile | `studio.eval_script` (`casting.*` SDK) |
| **S4** | **Costumes & Makeup *(Reusable Scene Looks)*** | Locked Cast Identity Packs, Scene Breakdowns, Continuity Dependencies | Reusable **Costume & Makeup Look Sheets** (wardrobe, hair, makeup, wear/injury states) assigned across one or multiple scenes, keyframes, and takes | `studio.eval_script` (`wardrobe.*` SDK) |
| **S5** | **Scene Keyframe Strips (`poses, dialogue, set`)** | Scene Breakdown, Shot List, Cast Identity + Active Scene Look Sheets | Horizontal strip-like keyframe cutouts per scene carrying explicit **character poses, dialogue lines, set layout**, active Look IDs, framing, and durations | `studio.eval_script` (`strip.*` SDK) |
| **S6** | **Scene Enacter (`raylib` MCP Stage)** | Keyframe Strip (`poses, dialogue, set`), Cast Proportions, Active Scene Look IDs, Location Blueprint | Declarative Enactment Scene Graph, Precision Camera & Suggestive Moving-Light Curves, Actor Character/Mimic Tag Tracks, Multi-Pass Conditioning Bundle | `enacter.eval_script` (`scene/stage/actor/light/camera` SDK) + `inspect.*`, `render.*` |
| **S7** | **Scene Filming, Voice & Sound *(Parallel)*** | Conditioning Bundle, Locked Cast Identity + Active Scene Look Sheets, Voice Profiles, Dialogue & Mimic Tracks | Synchronized audiovisual scene takes: conditioned video takes + parallel **Voice/ADR** tracks + **Foley/Ambience** stems + QA Report | `studio.eval_script` (`filmgen.*`, `voice.*`, `sound.*` SDK) |
| **S8** | **Chaining, Score & Final Cut** | Approved/Best Audiovisual Scene Takes, Pacing Targets, Narrative Arc | Chained scene assembly, J/L cuts & transitions, Musical Score, Master Audio Mix, NLE Timeline, Master Export | `studio.eval_script` (`score.*`, `edit.*` SDK) |

### Direct Human Intervention & Intermediate Editors
While AI agents can drive S1 → S8 autonomously end-to-end, **every intermediate stage ships with a dedicated graphical editor** so the human filmmaker can intervene directly at any point—editing script lines, casting/composing actor faces & bodies, styling and reusing costumes & makeup across scenes, editing keyframe poses/dialogue/set cards, 3D lights/cameras/mimic tags, video/voice/foley takes, or NLE cuts directly, or attaching role-tagged annotations for AI retakes. Every manual edit writes back to the same declarative manifest and can be marked `locked: true` so downstream or future AI runs respect human corrections.

---

## 2. Specialized AI Agent Roster

Each agent runs with a scoped system prompt, deterministic tool access, read-only access to the **Continuity Bible**, and write access only to its designated stage artifacts.

### Stage 1: Source Ingestion & Script Adaptation

#### 1.1 Literary Adapter Agent *(Book/Novel Mode)*
- **Role:** Converts long-form prose (novel, novella, short story) into cinematic structure.
- **Responsibilities:**
  - Chunks and indexes the source book (tracking plot threads, character arcs, interior monologue, and time jumps).
  - Externalizes internal thoughts into visual action, subtext, or dialogue.
  - Produces a multi-act **Treatment** and **Scene Beat Sheet** linked via citations back to source chapters/paragraphs.
- **Inputs:** Source book text, target runtime, genre/tone brief.
- **Outputs:** `treatment.yaml`, `beats.yaml`, source citation map.

#### 1.2 Screenwriter Agent
- **Role:** Drafts or normalizes the production screenplay.
- **Responsibilities:**
  - Writes properly formatted scenes (sluglines, action lines, character cues, parentheticals, dialogue, transitions).
  - When importing an existing script (Fountain / Final Draft), parses and normalizes it into the canonical structured screenplay format without altering the author's wording unless requested via a **Writer** annotation.
  - Annotates dramatic beats, emotional turns, and implied subtext per line (later consumed by the Blocking and Mimic-Tagging agents).
- **Outputs:** `screenplay.json` (plus readable Fountain export).

---

### Stage 2: Breakdown & Production Design

#### 2.1 Script Supervisor & Breakdown Agent
- **Role:** Extracts structured production metadata from every scene.
- **Responsibilities:**
  - Tags characters present, required costume/makeup transitions across story time, props, time of day, weather, continuity dependencies (e.g., "carries bruised knuckles from Scene 04 onward"), and estimated screen duration.
  - Proposes an initial **Shot List** per scene with shot types (WS, MS, CU, ECU, OTS, POV, Insert).

#### 2.2 Production Designer Agent
- **Role:** Establishes world geometry, environments, and visual grammar across the entire film.
- **Responsibilities:**
  - Generates **Location Blueprints** (schematic floor plan dimensions, doors/windows/practical light placements, visual reference boards) and hero **Prop Sheets**.
  - Defines the **Visual & Lighting Bible**: color script, lens family philosophy (e.g., anamorphic 35mm/50mm/85mm), and **Lighting Motifs** (e.g., "cold sodium streetlamp sweeping across blinds whenever character lies").

---

### Stage 3: Casting *(Algorithmic Sample-Based Face, Body & Voice Identity)*

Casting separates an actor's **permanent anatomical identity** from scene-specific wardrobe/makeup. Instead of relying on nondeterministic text-to-image diffusion rolls that drift across camera angles, Herr Direcktor uses a **structured, algorithmic, sample-based Face & Body Generator** (identikit / morph-sample composer). Its output is deliberately **schematic and suggestive**—capturing unmistakable facial geometry, landmarks, hair silhouette, and body proportions that downstream film-generation AI models reliably re-dream into a coherent real actor from any angle.

#### 3.1 Casting Director Agent
- **Role:** Composes or auditions candidate actors for every role in the screenplay via the `casting.*` Code Mode SDK (or refines human-adjusted parameters) until a canonical **Cast Actor Identity Pack** is locked.
- **Responsibilities:**
  - **Algorithmic Face Composition (`face_genome`):** Selects and blends modular anatomical samples from the Face Sample Library (skull/jaw archetypes, cheekbone/brow planes, eye shape/spacing/tilt, nose bridge/tip/width, lip geometry, ears, hairline/hair silhouettes, age crease presets, facial hair, scars/marks, skin tone/undertone) using weighted sample mixes + parametric sliders (`0.0..1.0`). Deterministically renders neutral-lit schematic **Face Turnarounds** (front, 3/4 left/right, profile) and coarse expression anchor rigs with 100% geometric consistency.
  - **Algorithmic Body Composition (`body_genome`):** Blends body-build sample archetypes (ectomorph/mesomorph/endomorph/athletic/heavyset) with exact anthropometric ratios (`height_m`, shoulder width, waist/hip, torso-to-leg ratio, posture archetype) to generate both a deterministic schematic **Full-Body Turnaround** and the actor's **parametric 24-bone 3D mannequin rig** used directly in Stage 6 (`raylib` Scene Enacter).
  - **Optional Photoreal Anchor Projection:** The schematic turnaround + trait descriptor is the primary suggestive conditioning anchor; if a configured Stage 7 video model specifically prefers photorealistic portrait refs, a single optional image-to-image pass conditioned strictly on the schematic turnaround can be generated and attached.
  - **Voice Casting:** Selects or synthesizes a locked `voice_profile_id` (timbre, vocal age, accent, cadence) paired to the actor for Stage 7 parallel Voice/ADR generation.
  - **Audition Slate:** Generates 2–4 distinct algorithmic candidate genomes per principal role so either the human Director (in the Casting Studio) or the AI Director (in Autonomous Mode) can choose, tweak sliders, cross-blend two candidates, or lock the final cast member.
- **Outputs:** `bible/cast/cast_<id>.yaml` (`face_genome` + `body_genome`), deterministic schematic Face & Body turnaround images, parametric 3D mannequin asset, and optional photoreal anchor.

---

### Stage 4: Costumes & Makeup *(Reusable Scene Looks)*

Costumes & Makeup layers scene-bound wardrobe, hair styling, makeup, and story-continuity states (wet, dusty, bloodied, bruised, aging) **on top of each locked Cast Actor Identity Pack**.

#### 4.1 Costume & Makeup Designer Agent
- **Role:** Designs, composes, and assigns reusable **Costume & Makeup Looks** across the entire scene breakdown.
- **Responsibilities:**
  - Analyzes the screenplay's timeline and continuity dependencies to define the minimal, reusable set of looks per actor (e.g., `elena_rain_trench_fresh` for Scenes 01–03, `elena_rain_trench_soaked_bruised` inheriting the trenchcoat while adding wet hair + cheek bruise for Scenes 04–06).
  - Generates **Dressed & Made-Up Look Reference Sheets** (front/3/4/back + close-up hair/makeup portrait) conditioned strictly on the actor's Stage 3 **Cast Identity Pack**, ensuring the face and body never drift when changing clothes or makeup.
  - Maintains a **Look Reuse Matrix** mapping each `look_id` to all scenes, keyframe panels, and takes where it applies—so modifying a collar, coat color, or scar in one place cleanly flags every linked scene/keyframe/take in the DAG.
- **Outputs:** `bible/looks/look_<id>.yaml` + dressed/makeup reference sheets + scene/keyframe assignment bindings.

---

### Stage 5: Scene Keyframes (`poses, dialogue, set`)

#### 5.1 Storyboard / Strip Artist Agent
- **Role:** Translates the scene shot list into **comic-strip-like keyframe cutouts** that explicitly bind **character poses, dialogue, set layout**, and active **Cast + Costume/Makeup Look IDs** per beat.
- **Responsibilities:**
  - Produces a horizontal strip of visual cutout panels per scene (typically 1–3 keyframes per shot: start beat, apex/turn, end beat), visually grounded in each actor's Stage 3 Cast Identity + Stage 4 Scene Look Sheet.
  - Cuts out / masks foreground subjects vs. background set layers so framing, silhouettes, and eye-lines are unmistakable.
  - Populates structured per-panel **`poses`** (actor positions in frame, body posture, gesture, facial expression cue, gaze direction, active `look_id`), **`dialogue`** (exact dialogue line IDs, spoken text, speaker, delivery subtext), and **`set`** (active location ID, visible set architecture/props, spatial anchors, lighting mood note).
  - Attaches composition overlays (rule-of-thirds anchors, screen direction arrows, camera movement glyphs, estimated duration in frames) to each panel.
  - Ensures character silhouettes and spatial screen direction obey the 180-degree rule unless intentionally broken for dramatic effect.
- **Inputs:** Scene script, Shot List, Cast Identity Packs, Active Scene Look Sheets, Location Blueprints.
- **Outputs:** `strip.json` (with structured `poses`, `dialogue`, `set`, and `look_id` bindings) + cutout keyframe images per panel.

#### 5.2 Pacing & Continuity Critic Agent *(VLM)*
- **Role:** Automated pre-flight reviewer between S5 and S6 (enabling autonomous progression without human intervention).
- **Responsibilities:**
  - Inspects the strip visually with a Vision-Language Model to verify character identity fidelity, costume/makeup continuity, pose clarity, dialogue-to-beat alignment, set consistency, and 180-degree screen direction.
  - If defects are found in Autonomous Mode, triggers a bounded self-revision of the affected panel(s) before passing the strip to Stage 6.

---

### Stage 6: Scene Enacter (`raylib` MCP Staging & Cinematography)

This stage is executed collaboratively by **four specialized MCP client agents** operating on the shared 3D Scene Enacter server (specified in detail in [02-scene-enacter-mcp.md](./02-scene-enacter-mcp.md)).

```mermaid
sequenceDiagram
    participant Orch as Orchestrator
    participant Set as Set Builder Agent
    participant Block as Blocking & Mimic Agent
    participant Gaffer as Gaffer / Lighting Agent
    participant DP as Cinematographer (DP) Agent
    participant MCP as MCP Scene Enacter Server

    Orch->>Set: Build schematic stage from Location Blueprint
    Set->>MCP: stage.create_room, stage.place_prop, stage.place_practical
    Orch->>Block: Stage actors, trajectories & character/mimic tags
    Block->>MCP: actor.spawn, actor.set_path, actor.set_pose, actor.add_mimic_tag
    Orch->>Gaffer: Design static & dynamic expressive lighting cues
    Gaffer->>MCP: light.create, light.animate_transform, light.animate_color, light.set_gobo
    Orch->>DP: Place cameras, lenses, moves & transitions
    DP->>MCP: camera.create, camera.set_optics, camera.animate_rig, timeline.set_cut
    DP->>MCP: inspect.capture_preview (VLM self-check against Keyframe Strip)
    MCP-->>DP: Preview frames + framing/occlusion diagnostics
    Orch->>MCP: render.export_conditioning_bundle
    MCP-->>Orch: Multi-pass Conditioning Bundle (RGB, Depth, Normals, Flow, Masks, Light, Tags)
```

#### 6.1 Set Builder Agent
- **Role:** Constructs the schematic 3D set on the MCP stage.
- **Responsibilities:**
  - Instantiates architectural primitives (walls, ceilings, doorways, windows, stairs, furniture, hero props) from the Location Blueprint with semantic class labels and consistent world coordinates.
  - Places practical light fixtures (lamps, windows, screens, neon signs, car headlights) as both geometry and light anchors.

#### 6.2 Blocking & Performance (Mimic) Agent
- **Role:** Directs placeholder actors in space and time, and authors their textual performance metadata.
- **Responsibilities:**
  - Spawns proportioned placeholder actor mannequins linked to Stage 3 `cast_actor_id` (exact height/build) and the scene's active Stage 4 `look_id` (Costume & Makeup Look).
  - Choreographs actor movement paths, blocking marks, body orientation, gaze targets, and keyframed skeletal poses (e.g., reaching for glass, turning sharply, slumping into chair).
  - Attaches frame-accurate **Character & Mimic Textual Tags** (`cast_actor_id`, `look_id`, `facial_mimic`, `micro_expression`, `gaze`, `gesture`, `emotional_subtext`, `dialogue_sync`) anchored to the actor's head/body bones.

#### 6.3 Gaffer / Expressive Lighting Agent
- **Role:** Treats light—and **moving light / light transitions**—as an active storytelling instrument.
- **Responsibilities:**
  - Designs motivated and expressive lighting rigs (key, fill, rim, backlight, practicals, negative fill, volumetric shafts, projected gobos).
  - Choreographs **dynamic lighting transitions**: sweeping practicals (e.g., passing headlights raking across a room), motivated dimming/color shifts (sunset to twilight, fluorescent flicker, neon pulse), and dramatic theatrical/expressionist cues (isolating a face in a moving spotlight, cross-fading warm key to cold rim on a line of betrayal).
  - Verifies shadow geometry and luminance contrast via MCP inspection snapshots.

#### 6.4 Cinematographer (DP) Agent
- **Role:** Operates physically modeled cameras to match—and elevate—the Keyframe Strip.
- **Responsibilities:**
  - Selects sensor format, focal length, aperture (DoF), and focus pull targets (e.g., rack-focus from foreground prop to actor's eyes).
  - Choreographs precision camera rigs and paths: locked-off tripod, dolly-in/out, dolly zoom (Vertigo effect), crane/jib arc, orbital track, handheld micro-shake, whip-pan, or match-cut camera transition.
  - Runs visual self-verification via `inspect.capture_preview`, comparing the live camera view against the S5 Keyframe Strip panels and checking for unintended occlusions or bad headroom before triggering the multi-pass render export.

---

### Stage 7: Scene Filming, Voice & Sound Generation *(Parallel Per-Scene Execution)*

Stage 7 executes **three specialized production tracks in parallel for each scene**, all synchronized to the exact same rational frame timebase, script dialogue cues, locked **Cast Identity + Scene Look Sheets**, and Stage 6 Scene Enacter bundle:

```mermaid
flowchart LR
    S6["Stage 6: Scene Enacter Bundle<br/>(Passes + Mimic/Dialogue + Event Timeline)"] --> V["7a. Film-Gen Director Agent<br/>(Conditioned Visual Takes)"]
    CAST["Stage 3 Cast + Stage 4 Scene Look Refs"] --> V
    S6 --> A["7b. Voice & Dialogue (ADR) Agent<br/>(Character Voices + Viseme/Timing Sync)"]
    CAST --> A
    S6 --> F["7c. Scene Sound & Foley Agent<br/>(Footsteps, Props, Room Ambience)"]
    A -. "Optional phoneme/lip-sync<br/>timing alignment" .-> V
    V --> QA["7d. Audiovisual Continuity QA Critic"]
    A --> QA
    F --> QA
```

#### 7.1 Film-Gen Director Agent
- **Role:** Translates the Scene Enacter's **Conditioning Bundle** plus Stage 3 **Cast Identity Packs** and Stage 4 **Costume & Makeup Look Sheets** into finished cinema using the configured video-generation model(s).
- **Responsibilities:**
  - Adapts the Conditioning Bundle to the active video model's capabilities via a **Model Capability Profile** (e.g., feeding `depth` + `pose_skeleton` + `lighting_irradiance` + `lit_rgb` + locked Cast Face/Body & active Costume/Makeup Look reference images + frame-windowed mimic/dialogue prompts).
  - Compiles timecoded **Character & Mimic Tags** into temporally segmented conditioning prompts or regional attention masks so the video generator reproduces exact expressions, cast identities, and scene wardrobe/makeup.
  - Consumes optional phoneme/viseme timing from the parallel Voice/ADR Agent when lip-sync conditioning is supported by the video backend.
  - Handles long-shot chunking with overlap/latent-blending or first/last-frame anchoring to maintain temporal coherence across cuts.
  - Supports **Two-Tier Rendering**: fast low-res *Proxy Dailies* for rapid review, and high-res *Master Takes* once approved.

#### 7.2 Voice & Dialogue (ADR) Agent *(Parallel Track)*
- **Role:** Synthesizes character dialogue takes in parallel with scene filming, locked to the scene's frame timebase and actor mimic cues.
- **Responsibilities:**
  - Generates expressive voice performances using locked Stage 3 `voice_profile_id` profiles, taking delivery direction directly from the Enacter's `dialogue_delivery` and `facial_mimic` tracks (whispered, clipped, breathless, hesitant).
  - Produces frame-aligned audio stems plus phoneme/viseme timing markers and spatial stereo/panning metadata derived from the actor's 3D position relative to the active camera.
  - Supports rapid **voice-only retakes** (re-rolling vocal intonation or timing without re-rendering video unless lip-sync duration changes significantly).

#### 7.3 Scene Sound & Foley Agent *(Parallel Track)*
- **Role:** Generates diegetic scene-level foley and environmental ambience alongside each filmed scene.
- **Responsibilities:**
  - Derives frame-accurate foley triggers directly from the Stage 6 Enacter event log (footsteps from actor walk paths, door latch/slam from prop animation keyframes, fabric rustle, passing vehicle sound synced to moving headlight sweeps, light-switch clicks from light cues).
  - Generates continuous location ambience / room tone (rain on blinds, distant city hum, apartment creaks) matched to the Continuity Bible location profile.

#### 7.4 Audiovisual Continuity & Take QA Agent *(VLM + Audio QA)*
- **Role:** Evaluates each scene's generated visual, voice, and sound takes against the Cast Identity Pack, active Scene Costume/Makeup Look Sheet, and Scene Enacter ground truth.
- **Responsibilities:**
  - Checks optical flow / silhouette alignment against the schematic pass (did the model obey the camera move and actor blocking?).
  - Checks lighting adherence against the `lighting_irradiance` pass (did the moving light transition actually appear in the generated footage?).
  - Checks **cast identity coherence**, **costume/makeup continuity**, facial mimic fidelity, and audio-visual sync (dialogue overlap with mouth movement, foley alignment with prop/footstep frames).
  - In Autonomous Mode, automatically triggers bounded self-retakes on failed tracks before passing the synchronized audiovisual scene take to Stage 8.

---

### Stage 8: Chaining, Musical Score & Final Cut

All editorial assembly, scene chaining, overarching score composition, final audio mixing, and mastering are driven programmatically via the `score.*` and `edit.*` studio tool surfaces—and remain directly editable by the human user in the Final Cut NLE.

#### 8.1 Musical Score & Sound-Bridge Agent
- **Role:** Composes and places non-diegetic musical score and scene-bridging sonic textures across the assembled film.
- **Responsibilities:**
  - Generates cohesive musical cues and leitmotifs aligned to act structure, emotional arcs, and edit cut points (ducking gracefully under Stage 7 dialogue stems).
  - Designs audio bridges (pre-lapping ambient room tone or score swells across scene transitions).

#### 8.2 Film Editor & Chaining Agent
- **Role:** Chains all filmed audiovisual scenes together into a coherent **Final Cut** NLE timeline and renders the master film.
- **Responsibilities:**
  - Automatically selects the highest-scoring QA take per shot (or the human-approved active take) with its synced Stage 7 voice and foley stems, and chains shots within scenes and scenes across acts.
  - Executes editorial rhythm trims (removing dead frames/handles), match-on-action cuts, J-cuts and L-cuts (overlapping dialogue/ambience across scene boundaries), and motivated optical/audio transitions (`hard_cut`, `cross_dissolve`, `dip_to_black`, `whip_pan_stitch`, `sound_bridge`).
  - Evaluates overall pacing and continuity across chained scenes using a VLM Editorial Reviewer, applies color/exposure matching LUTs across adjacent takes if drift occurred, balances final LUFS loudness across Dialogue / Foley / Ambience / Score buses, and exports the complete mastered movie (plus `.otio` NLE timeline) automatically.

---

## 3. Agent Orchestration & Retake Routing

A core strength of Herr Direcktor is **surgical re-taking**: when the human user (acting as **Director**, **Producer**, or **Writer**) attaches annotations and clicks **Order Retake**, the Orchestrator does not blindly restart the film.

### Role-Aware Retake Routing Matrix

| Human Role Tag | Typical Annotation Intent | Primary Target Stage | Agents Invoked | Downstream Ripple |
| :--- | :--- | :--- | :--- | :--- |
| **Writer** | Rewrite dialogue, change beat motivation, add/remove action | S1 (Script) or S2 (Breakdown) | Screenwriter → Script Supervisor | Updates mimic/dialogue tags in S6; optionally regenerates affected strip panels (S5), re-enacts (S6), re-films & re-voices (S7). |
| **Director** *(Casting / Actor)* | "Recast Elena with sharper cheekbones", "Make Marcus 10cm taller" | S3 (Casting) | Casting Director | Rebuilds Cast Identity Pack → regenerates dependent S4 Costume/Makeup sheets → updates S6 mannequin proportions (if body changed) & re-films affected S7 takes. |
| **Director** *(Costume / Makeup)* | "Add rain-soaked collar & darker bruise on left cheek for Scenes 04–06" | S4 (Costumes & Makeup) | Costume & Makeup Designer | Updates shared `look_id` sheet → keeps S6 Enacter passes intact → re-films only shots/scenes referencing that `look_id` in S7 (and optionally refreshes S5 strip art). |
| **Director** *(Blocking / Framing)* | "Move actor closer to window", "Tighter close-up", "Slow push-in instead of static" | S6 (Scene Enacter) | Blocking Agent and/or DP Agent | Re-enacts shot in MCP → exports fresh Conditioning Bundle → re-generates S7 take → updates S8 clip slot. |
| **Director** *(Lighting / Mood)* | "Sweep the blue headlight slower across her face", "Harder noir shadow on reveal" | S6 (Scene Enacter) | Gaffer Agent | Modifies light rig/curves only (preserves actor blocking & camera!) → re-exports lighting/RGB passes → re-generates S7 take. |
| **Director** *(Performance / Mimic)* | "More reluctant smirk at frame 64, avoid eye contact until frame 90" | S6 (Mimic Tags) → S7 | Blocking/Mimic Agent → Film-Gen & Voice Agents | Updates actor mimic tag & gaze track → re-generates S7 visual take (and parallel S7 Voice/ADR if vocal delivery changed). |
| **Director** *(Style / Render)* | "Film grain too heavy", "Face drifted from Cast ref at 00:03" | S7 (Film Generation) | Film-Gen Director | Keeps S6 Conditioning Bundle untouched → re-runs S7 with adjusted seed/guidance/Cast reference weights. |
| **Producer** *(Pacing / Budget / Continuity)* | "Trim 4 seconds from this scene", "Reuse coat look from Scene 02", "Switch to proxy preview" | S2, S4, S5, or S8 | Film Editor / Wardrobe / Orchestrator | Adjusts edit timeline, binds shared `look_id`/location reuse, or changes render tier without unnecessary regeneration. |

### Agent Execution Contract & Safety Rails

1. **Transactional Code Mode & Scoped Patch Semantics:** Whether an agent uses `eval_script` (Code Mode) or atomic MCP tools, execution is **atomic**: if a script throws an error or attempts to mutate a human-locked entity, the entire transaction rolls back cleanly with a structured diagnostic error. During a retake, agents receive the *previous manifest/script + exact spatial/temporal human annotations* and produce minimal diffs (e.g., the Gaffer agent must not move cameras when addressing a lighting note).
2. **Idempotent Checkpoints:** Every agent step emits a signed manifest snapshot (plus the exact executed JS source in `.hd/mcp_audit.jsonl`) before advancing.
3. **Human Lock Flags:** Any element (a keyframe panel, a camera curve, a light cue, a mimic tag, or an approved take) can be marked `locked: true` by the human user; AI agents are strictly prohibited from mutating locked elements unless explicitly unlocked.
4. **Cost & Time Estimation:** Before executing a multi-shot S7 generation batch, the Orchestrator calculates estimated GPU time / API credits and presents a confirmation summary (or executes immediately if under the user's configured auto-approve threshold).
