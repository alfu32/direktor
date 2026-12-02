# Herr Direcktor — System Specification

> **Version:** 0.5.0 (Draft)  
> **Application Type:** Native GPU-accelerated desktop studio (**Rust / GPUI**) with decoupled offscreen **`raylib` MCP Scene Enacter**, embedded **MCP Code Mode (`rquickjs`)** scripting harness, and local agent orchestration  
> **Execution Modes:** Full **Autonomous End-to-End AI Run** (`Book → Script → Breakdown → Casting → Costumes & Makeup → Scene Keyframes → Scene Enacter → Filming + Voice/Sound → Chaining/Editing/Final Cut`) or **Stage-Gated Interactive Mode**, with direct intermediate stage editors, role-tagged human review (**Director**, **Producer**, **Writer**), and Git-like local project versioning  
> **Core Innovation:** Character coherence anchored by a **structured algorithmic sample-based Face & Body Generator** (schematic, deterministic, suggestive for downstream AI synthesis) and reusable **Costumes & Makeup** looks, paired with an offscreen native **`raylib` MCP Scene Enacter** (physically accurate cameras, suggestive expressive & moving lighting, and timecoded mimic tags) controlled via **MCP + Embedded JS Code Mode**.

---

## 1. Vision & Problem Statement

Modern generative video models can synthesize photorealistic or stylized footage, yet they remain notoriously difficult to *direct* with cinematic precision. Prompt-only workflows struggle with:

- **Spatial and blocking continuity** across cuts within a scene.
- **Deliberate camera choreography** (focal length choices, rack focus, dolly/crane arcs, match-on-action transitions).
- **Expressive lighting design** — especially *dynamic, moving light and timed lighting transitions*, a powerful cinematic language rarely accessible through text prompts alone.
- **Consistent character performance** (repeatable identity, subtle facial mimicry, gaze lines, and emotional subtext).
- **Iterative creative direction** (making a targeted note on frame 42 without throwing away an entire scene).

**Herr Direcktor** solves this by structuring AI filmmaking around a real studio production pipeline where **specialized AI agents can drive every single stage autonomously from start to finish**—from ingesting a book or script, to drafting the screenplay and production breakdown, to **casting each actor (face, body, voice)** and composing reusable **costumes & makeup looks** tied to scenes, to generating scene keyframes (with explicit **poses, dialogue, and set** layout), to staging and filming each scene via a native **`raylib` MCP Scene Enacter** and parallel AI film/voice/sound agents, all the way through **chaining, editing, score, and Final Cut**.

Every stage of the graphical application exposes structured agent/MCP control so the AI can deliver a complete, watchable first cut with zero mandatory manual steps. At any moment—during execution or after screening the assembled cut—the human filmmaker (switching hats as **Director**, **Producer**, or **Writer**) can inspect outputs, attach spatial/temporal annotations directly to frames or beats, and trigger surgical **re-takes** that propagate cleanly through the dependency graph.

---

## 2. End-to-End Production Pipeline

```mermaid
flowchart LR
    A["1. Book / Script<br/>Adaptation"] --> B["2. Breakdown &<br/>Production Design"]
    B --> C1["3. Casting<br/>(Face, Body, Voice)"]
    C1 --> C2["4. Costumes & Makeup<br/>(Reusable Scene Looks)"]
    C2 --> D["5. Scene Keyframes<br/>(Poses, Dialogue, Set)"]
    D --> E["6. Scene Enacter (raylib MCP)<br/>(Schematic 3D, Lights,<br/>Camera, Mimic Tags)"]
    E --> F1["7a. AI Film Generation<br/>(Visual Scene Takes)"]
    E --> F2["7b. Voice & Dialogue<br/>(Parallel Scene ADR)"]
    E --> F3["7c. Scene Sound & Foley<br/>(Parallel Ambience/SFX)"]
    F1 --> G["8. Chaining, Score & Final Cut<br/>(NLE Assembly, Mix, Master)"]
    F2 --> G
    F3 --> G

    G -. "Direct Stage Edits &<br/>Role-Tagged Retakes" .-> B
    F1 -. "Visual / Acting / Light<br/>Retake Notes" .-> E
    F2 -. "Dialogue / Voice<br/>Corrections" .-> E
    E -. "Framing / Pose / Set<br/>Corrections" .-> D
    D -. "Look / Wardrobe<br/>Corrections" .-> C2
```

| Phase | Name | Primary AI Agents | Human Intermediate Editor | Key Artifacts |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Source Ingestion & Adaptation** | Literary Adapter, Screenwriter | **Script & Treatment Editor** | Structured Script (Fountain/JSON), Beat Sheet |
| **2** | **Breakdown & Production Design** | Script Supervisor, Production Designer | **Breakdown, Sets & Shot-List Editor** | Scene Breakdowns, Location Blueprints, Props, Lighting Motifs, Shot List |
| **3** | **Casting *(Algorithmic Face, Body & Voice)*** | Casting Director Agent | **Casting Studio & Parametric Composer** | Cast Actor Identity Packs: algorithmic sample-blended **schematic Face & Body genomes**, deterministic multi-angle turnaround sheets (suggestive for AI film-gen), parametric 3D mannequin rig, Voice Profile |
| **4** | **Costumes & Makeup *(Scene Looks)*** | Costume & Makeup Designer Agent | **Wardrobe, Makeup & Scene-Reuse Editor** | Reusable **Costume & Makeup Look Sheets** composed over locked Cast Identity Packs and bound to one or more scenes, keyframes, and takes |
| **5** | **Scene Keyframe Strips** | Storyboard Artist, Visual Continuity Agent | **Keyframe Strip Editor** | Horizontal strip-like keyframe cutouts per scene with explicit **poses, dialogue, set**, and active Look IDs |
| **6** | **Scene Enacter (`raylib` MCP Stage)** | Set Builder, Blocking Choreographer, Cinematographer (DP), Gaffer / Lighting Designer | **3D Scene Enacter & Curve Editor** | Declarative Enactment Scene Graph, Native `raylib` Schematic Render, Precision Camera & Suggestive Moving-Light Curves, Character/Mimic Tag Tracks, Multi-Pass Conditioning Bundle |
| **7** | **Scene Filming, Voice & Sound *(Parallel)*** | Film-Gen Director, **Voice/ADR Agent**, **Scene Sound/Foley Agent**, Continuity QA Critic | **Scene Dailies & Audio Take Editor** | Synchronized audiovisual scene takes: conditioned video takes (anchored to Cast + Scene Look refs) + parallel character voice/ADR + Enacter-synced foley/ambience stems |
| **8** | **Chaining, Score & Final Cut** | Film Editor & Chaining Agent, Musical Score Agent, Mastering Mixer | **Final Cut NLE & Mix Editor** | Chained scene assembly, J/L cuts & transitions, overarching Score, Multi-track NLE Timeline, Mastered Final Cut |

---

## 3. High-Level System Architecture

Herr Direcktor is designed as a **native GPU-accelerated Rust desktop application (`GPUI`)** paired with an **offscreen `raylib` MCP Scene Enacter** and local AI agent orchestration. Rendered 3D viewport frames (and decoded video frames in Dailies/NLE) stream directly into plain GPUI image components, keeping UI layout, text editing, and offscreen rendering cleanly decoupled.

```mermaid
flowchart TD
    subgraph Desktop["Herr Direcktor Native Desktop Studio (Rust / GPUI)"]
        UI["GPUI Intermediate Stage Editors<br/>(Script/Breakdown, Casting & Looks, Keyframe Strips,<br/>Enacter Studio, Dailies+Audio, Final Cut NLE)"]
        VP["GPUI Viewport Image Components<br/>(Receive RGBA Frame Streams from Offscreen<br/>raylib Enacter & Native FFmpeg Decoder)"]
    end

    subgraph Daemon["Local Studio Orchestrator"]
        ORCH["Autonomous Pipeline & Retake DAG Engine<br/>(Book → Script → Casting/Looks → Keyframes → Film+Audio → Cut)"]
        AGENTS["Specialized AI Agent Runtime<br/>(LLM + VLM + Video/Voice/Sound Providers)"]
        STORE["Local Project Store<br/>(JSON/YAML Manifests + CAS Media Blobs<br/>+ Branching Take History)"]
        MCPHUB["Studio MCP Hub + Code Mode Sandbox<br/>(Embedded rquickjs + Typed .d.ts SDKs for<br/>Script, Casting, Looks, Strip, Enacter, FilmGen, Audio, NLE)"]
    end

    subgraph Enacters["Offscreen MCP Scene Enacter Backends"]
        RAYLIB["Primary (Tier 1): Offscreen raylib Enacter<br/>(Custom Deferred GLSL + G-Buffer AOVs<br/>+ Shared-Memory / Pipe Frame Stream)"]
        BLENDER["Optional (Tier 2): Blender Adapter<br/>(EEVEE Next / Cycles Path-Traced GI)"]
        OTHER["Optional Adapters (Godot / Unreal)"]
    end

    subgraph Providers["Generative Model Providers (Local or API)"]
        IMG["Image / Keyframe Models"]
        VID["Conditioned Video-Gen Models"]
        AUD["TTS / Foley / Score Models"]
    end

    UI <--> ORCH
    UI <--> VP
    ORCH <--> AGENTS
    ORCH <--> STORE
    AGENTS <--> MCPHUB
    AGENTS <--> Providers
    MCPHUB <--> RAYLIB
    MCPHUB -. optional .-> BLENDER
    MCPHUB -. optional .-> OTHER
    RAYLIB -->|Offscreen RGBA Frame Stream| VP
    VP -->|Orbit / Gizmo / Pick Input| RAYLIB
```

### Key Architectural Principles

1. **Full Autonomous AI Control via MCP + Embedded JS Code Mode (`rquickjs`)**  
   Every production stage—Book/Script adaptation, Continuity Bible, Scene Keyframes (`poses, dialogue, set`), 3D Scene Enactment, AI Film/Voice/Sound Generation, and NLE Chaining/Editing/Final Cut—is controllable by specialized AI agents over **MCP**, featuring an embedded **sandboxed JavaScript/TypeScript Code Mode (`rquickjs`)**. Instead of executing 40+ chatty one-by-one JSON tool calls, agents read compact `.d.ts` SDK declarations and execute single-turn, mathematically precise scripts (e.g., choreographing orbital camera arcs, moving-light sweeps, or 30-shot J/L-cut loops) that compile transactionally into declarative manifest patches. Atomic MCP tools remain available for visual inspection (`inspect.*`), rendering (`render.*`), and simple queries.
2. **Schematic & Suggestive `raylib` Enacter First (Option A), Engine-Agnostic over MCP**  
   AI agents direct scenes through a single, versioned **MCP Scene Enacter Protocol**. The primary built-in backend is a lean, standalone **native `raylib` + custom deferred GLSL app** that pairs *physically accurate cameras & movements* with *suggestive, high-clarity directional & moving lighting* (shadow maps, spot cones, gobos, Kelvin transitions, volumetric cone proxies) and native G-buffer AOV pass export—fast enough for autonomous full-movie production and instant retakes. **Blender** (or Godot/Unreal) remains strictly an *optional* pluggable MCP adapter for rare shots requiring full path-traced bounce light.
3. **Declarative Source of Truth**  
   Every creative artifact—script, keyframe strip, 3D enactment timeline, camera/light animation curves, actor mimic tags, annotations, and edit list—is stored as deterministic, diffable JSON/YAML manifests referencing content-addressed binary assets (images, passes, video clips, audio).
4. **Expressive Light & Camera as First-Class Data**  
   Cameras and lights are not afterthoughts. Optical parameters (focal length, sensor size, T-stop, focus distance, shutter angle) and lighting choreography (fixture rigs, moving beams, motivated practicals, color temperature transitions, shadow/gobo cues, light-reveal wipes) are explicitly modeled and animated on precision curves.
5. **Conditioning-First Intermediate Representation**  
   The Scene Enacter does not waste compute trying to look photorealistic on grey dummies; it renders *maximally legible directorial intent* for film-generating agents—exporting synchronized geometric passes (depth, normals, optical flow, instance masks, pose skeletons), clear directional lighting/shadow passes, and frame-locked textual character/mimic tag streams.
6. **Non-Destructive Retake Branching**  
   Human annotations never destroy prior work. Triggering a retake forks a new take branch on the affected shot/scene node, replays only the invalidated downstream stages, and lets the user scrub and compare takes side by side.

---

## 4. Specification Suite Index

This specification is organized into four focused documents:

1. **[01 — Pipeline & Specialized AI Agents](docs/01-pipeline-and-agents.md)**  
   Detailed walkthrough of all six production stages, the specialized AI agent roster, inter-agent handoff contracts, continuity enforcement, and retake routing logic.
2. **[02 — Scene Enacter & MCP Protocol](docs/02-scene-enacter-mcp.md)**  
   Complete specification of the schematic 3D stage, placeholder actor rigs, expressive camera & moving-light systems, character/mimic textual tagging, multi-pass conditioning export bundles, the full MCP tool/resource contract, and backend adapters.
3. **[03 — Data Model, Storage & Versioning](docs/03-data-model-and-versioning.md)**  
   Project directory layout, canonical entity schemas, content-addressed media store, dependency DAG invalidation, take branching, and export/import formats.
4. **[04 — Graphical UI/UX & Annotation System](docs/04-ui-ux-and-annotations.md)**  
   Desktop studio shell, stage-specific workspaces (Script Desk, Keyframe Strip Board, Scene Enacter Studio, Screening Room, Final Cut NLE), live MCP/agent observability, and the role-tagged (**Director / Producer / Writer**) annotation and retake workflow.

---

## 5. Non-Functional Requirements & Constraints

- **Viewport Responsiveness:** Built-in schematic viewport targets >= 60 FPS for typical scenes (up to 15 placeholder actors, 20 dynamic lights, schematic set geometry).
- **Frame Accuracy:** All timelines (keyframes, enactment curves, mimic tags, conditioning passes, video takes, audio, NLE cuts) share an exact rational timebase (e.g., `24000/1001`, `24/1`, `25/1`, `30/1`).
- **Provider Agnosticism:** LLM, VLM, Image-Gen, Video-Gen, and Audio-Gen backends are abstracted behind adapter interfaces so new film-generating models can consume subsets or supersets of the Enacter's conditioning bundle.
- **Observability & Human Override:** Every MCP tool call made by an AI agent is logged, replayable, undoable, and directly editable by the human user via 3D gizmos or curve editors.
- **Budget & Compute Guardrails:** Before executing expensive Film Generation runs, the orchestrator estimates token/GPU/API cost and supports low-res proxy dailies vs. final master renders.

---

## 6. Glossary

| Term | Definition |
| :--- | :--- |
| **Continuity Bible** | Canonical project database of cast identity packs, costume & makeup looks, set layouts, props, visual style, and lighting motifs shared by all agents. |
| **Cast Actor Identity Pack** | Canonical reference bundle created in Stage 3 (**Casting**) using the **algorithmic sample-based Face & Body Generator** (`face_genome`, `body_genome`, deterministic schematic multi-angle turnarounds, parametric 3D rig, optional photoreal projection, and voice profile) to guarantee character coherence across the entire film. |
| **Costume & Makeup Look** | A reusable visual state created in Stage 4 (**Costumes & Makeup**) layered onto a Cast Actor Identity Pack (wardrobe, hair, makeup, wear/weathering/injury) that can be assigned across one or multiple scenes, keyframes, and takes. |
| **Keyframe Strip** | A horizontal, comic-strip-like sequence of cutout visual frames representing the beats, poses, dialogue, set layout, and pacing of a scene before 3D enactment. |
| **Scene Enacter** | The MCP-controlled 3D staging application that films placeholder actors in schematic sets with physically accurate cameras, expressive lighting, and semantic mimic tags. |
| **Mimic Tag** | A timecoded, character-attached textual descriptor specifying facial expression, micro-expression, gaze target, posture, or emotional subtext during schematic enactment. |
| **Conditioning Bundle** | The synchronized multi-pass visual and metadata package exported by the Scene Enacter for consumption by a film-generating AI agent. |
| **Retake Order** | A structured change request generated from one or more human role-tagged annotations that specifies which pipeline stage to re-execute and which downstream artifacts must regenerate. |
| **Take Branch** | An immutable versioned execution of a shot or scene (e.g., `take-01`, `take-02-darker-keylight`) stored alongside sibling takes for comparison and rollback. |
