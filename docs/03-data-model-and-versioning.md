# 03 — Data Model, Local Storage & Retake Versioning

This document defines the canonical file layout, data schemas, local content-addressed storage (CAS), dependency DAG, and non-destructive take branching model for **Herr Direcktor**.

Because Herr Direcktor operates as a **single-user local studio with role-tagged review**, the storage model prioritizes:
- **Human-inspectable, Git-friendly manifests** (JSON/YAML) for all creative state.
- **Deduplicated binary blob storage** for heavy media (keyframe cutouts, multi-pass renders, video takes, audio stems).
- **Exact provenance & surgical invalidation** so a retake re-runs only what actually changed.

---

## 1. Local Project Directory Layout

Every film is a self-contained directory (`.hdproj` bundle or standard folder) that can be backed up, snapshotted, or synced cleanly:

```text
my-noir-film/
├── project.yaml                      # Root metadata, timebase, provider configs, budget caps
├── source/                           # Immutable imported book(s) or script(s)
│   └── manuscript.md
├── script/
│   ├── treatment.yaml                # Literary adaptation outline & source citations
│   ├── screenplay.json               # Canonical structured screenplay (Stage 1)
│   └── screenplay.fountain           # Auto-synced human-readable Fountain mirror
├── bible/                            # Production Design, Cast & Looks (Stages 2–4)
│   ├── visual_style.yaml             # Lens philosophy, color script, lighting motifs (S2)
│   ├── cast/                         # Stage 3: Cast Actor Identity Packs (Face, Body, Voice)
│   │   ├── cast_elena.yaml
│   │   └── cast_marcus.yaml
│   ├── looks/                        # Stage 4: Reusable Scene-Bound Costumes & Makeup Looks
│   │   ├── look_elena_trench_fresh.yaml
│   │   ├── look_elena_trench_soaked_bruised.yaml
│   │   └── look_marcus_rumpled_suit.yaml
│   ├── locations/
│   │   └── loc_rainy_apartment.yaml
│   └── props/
│       └── prop_brass_key.yaml
├── scenes/
│   └── sc_004_apartment_confrontation/
│       ├── breakdown.yaml            # Stage 2: Scene metadata, shot list, assigned look_ids
│       ├── strip.json                # Stage 5: Keyframe strip cutout panels (poses, dialogue, set)
│       ├── enactment.json            # Stage 6: Declarative 3D stage, lights, cameras, mimic tags
│       ├── annotations.json          # Role-tagged Director / Producer / Writer notes
│       ├── retakes/
│       │   └── rtk_003.json          # RetakeOrder logs & patch diffs
│       └── shots/
│           └── sh_004_02/
│               ├── shot.yaml         # Active take pointer, lock flags, duration
│               └── takes/
│                   ├── take_001.json # Stage 7: Audiovisual take manifest (video + voice + foley + QA)
│                   └── take_002.json # Forked retake manifest
├── edit/
│   ├── timeline.otio                 # Stage 8: OpenTimelineIO master cut
│   └── audio_mix.yaml                # Dialogue, foley, ambience, score stems & routing
├── .hd/
│   ├── blobs/sha256/                 # Content-addressed binary store (images, passes, mp4, wav)
│   ├── cache/                        # Regenerable thumbnails, waveforms, proxy caches
│   ├── mcp_audit.jsonl               # Append-only log of all agent & human MCP operations
│   └── index.sqlite                  # Fast local query index (derived; rebuildable from manifests)
```

---

## 2. Canonical Entity Schemas

### 2.1 `Project` (`project.yaml`)
```yaml
schema_version: "0.2"
project_id: "proj_rain_in_vienna"
title: "Rain in Vienna"
timebase:
  fps_num: 24
  fps_den: 1
aspect_ratio: "2.39:1"
master_resolution: [2048, 858]
proxy_resolution: [960, 402]
execution_mode: "autonomous"          # "autonomous" (Book -> Final Cut) | "gated"
auto_qa_max_retries: 2                # Bounded self-retakes during autonomous runs
default_enacter_backend: "raylib-native"
optional_tier2_backend: null          # Optional override e.g. "blender-cycles"
budget_guardrails:
  auto_approve_usd_limit: 5.00
  default_filmgen_tier: "proxy"
```

### 2.2 Production Design, Casting & Reusable Looks (`bible/`)

#### `CastActorIdentity` (`bible/cast/cast_<id>.yaml` — Stage 3)
Canonical, deterministic identity pack produced by the **Structured Algorithmic Sample-Based Face & Body Generator**—guaranteeing 100% geometric consistency across angles, serving as the suggestive reference for AI film generation, and instantiating the Stage 6 `raylib` mannequin rig directly:
```yaml
cast_actor_id: "cast_elena_v1"
role_name: "Elena"
locked: true
generator_version: "morph-lib-v1"
face_genome:                                    # Structured algorithmic sample blend + sliders
  archetype_samples:
    - { sample_id: "face_central_euro_angular_f", weight: 0.65 }
    - { sample_id: "face_nordic_highcheek_f", weight: 0.35 }
  parameters:                                   # Normalized parametric offsets (-1.0 .. +1.0)
    apparent_age_years: 36
    jaw_width: -0.20
    cheekbone_prominence: 0.55
    eye_spacing: 0.05
    eye_tilt: 0.12
    nose_bridge_height: 0.30
    nose_width: -0.15
    lip_fullness: -0.10
    brow_ridge: 0.18
  hair_base: { sample_id: "hair_short_bob_v2", color_hex: "#231B18" }
  skin_palette: { base_hex: "#D8B8A2", undertone: "cool_olive" }
  marks:
    - { type: "scar", region: "right_eyebrow", length_mm: 14, angle_deg: 22 }
  descriptor_summary: "Mid-30s woman, sharp cheekbones, narrow jaw, high nose bridge, faint scar above right eyebrow"
body_genome:                                    # Structured algorithmic body blend + exact metrics
  archetype_samples:
    - { sample_id: "body_lean_athletic_f", weight: 0.80 }
    - { sample_id: "body_tall_angular_f", weight: 0.20 }
  height_m: 1.71
  proportions: { shoulder_width_m: 0.40, waist_hip_ratio: 0.74, torso_ratio: 0.47, limb_ratio: 0.53 }
  posture_sample: "posture_guarded_upright"
derived_assets:                                 # Deterministically rendered from face_genome + body_genome
  schematic_face_turnaround_blob: "sha256:b21c..."   # Front, 3/4 L/R, profile (suggestive schematic)
  schematic_body_turnaround_blob: "sha256:e54f..."   # Full-body front/side/back (suggestive schematic)
  parametric_mannequin_mesh_blob: "sha256:77cc..."   # Direct 3D rig loaded by Stage 6 raylib Enacter
  optional_photoreal_ref_blob: null                  # Optional img2img projection if a video model prefers it
voice:
  voice_profile_id: "voice_elena_contralto_v1"
  timbre_notes: "Low, controlled contralto, faint Central European cadence"
audition_candidates:                            # Preserved alternative genomes for quick recasting/blending
  - { candidate_id: "aud_01", preview_blob: "sha256:11aa...", selected: true }
  - { candidate_id: "aud_02", preview_blob: "sha256:22bb...", selected: false }
```

#### `CostumeMakeupLook` (`bible/looks/look_<id>.yaml` — Stage 4)
Reusable scene-bound look layered onto a locked `CastActorIdentity`, shareable across multiple scenes, keyframes, and takes:
```yaml
look_id: "look_elena_trench_soaked_bruised"
cast_actor_id: "cast_elena_v1"
parent_look_id: "look_elena_trench_fresh"       # Optional inheritance: base wardrobe + continuity delta
locked: true
costume:
  summary: "Dark charcoal double-breasted wool trenchcoat, upturned collar, drenched shoulders"
  garments: ["charcoal_trenchcoat", "black_turtleneck", "dark_trousers", "worn_leather_boots"]
  wear_and_weather: "rain-soaked fabric, darkened wet lapels"
hair_and_makeup:
  hair: "damp dark bob tucked behind left ear, stray wet strands across forehead"
  makeup: "minimal pale complexion, subtle violet bruise along left cheekbone"
reference_sheets:
  full_body_turnaround_blob: "sha256:f65a..."   # Conditioned on cast_elena_v1 Face + Body
  closeup_hair_makeup_blob: "sha256:076b..."
assigned_to:                                    # Reusable across multiple scenes, keyframes & takes
  scenes: ["sc_004", "sc_005", "sc_006"]
  keyframe_overrides: []                        # Optional panel-level overrides
  take_overrides: []                            # Optional take-level overrides
```

#### `Location` & `LightingMotif` (`bible/locations/`, `bible/visual_style.yaml` — Stage 2)
- **`Location`:** `location_id`, `name`, `floorplan_bounds_m`, `default_enclosure_spec`, `practical_lights[]`, `visual_reference_images[]`, `ambient_sound_profile`.
- **`LightingMotif`:** `motif_id`, `name`, `description`, `key_kelvin`, `fill_kelvin`, `contrast_ratio`, `signature_motion` (e.g., `"slow_diagonal_sweep"`), `gobo_library_refs[]`.

### 2.3 `KeyframeStrip` (`strip.json` — Stage 5)
Represents the comic-strip-like horizontal cutout storyboard of a scene, explicitly encoding **`poses`**, **`dialogue`**, **`set`**, and active Stage 3/4 **`cast_actor_id` + `look_id`** per keyframe beat so Stage 6 agents can enact the scene autonomously:
```json
{
  "scene_id": "sc_004",
  "version": 3,
  "panels": [
    {
      "panel_id": "pnl_004_01a",
      "shot_id": "sh_004_01",
      "beat_role": "start",
      "duration_frames": 72,
      "image_blob": "sha256:9f82...",
      "foreground_cutout_blob": "sha256:4a11...",
      "framing": { "shot_size": "MS", "camera_angle": "eye_level", "movement_glyph": "slow_push_in" },
      "set": {
        "location_id": "loc_rainy_apartment",
        "visible_elements": ["door_entry", "window_blinds", "side_table_lamp"],
        "lighting_note": "Cold blue streetlamp through blinds; sweeping headlight beam across wall"
      },
      "poses": [
        {
          "cast_actor_id": "cast_elena_v1",
          "look_id": "look_elena_trench_soaked_bruised",
          "position_zone": "frame_left_doorway",
          "posture": "paused_hand_on_latch_shoulders_tense",
          "gaze": "towards_window_blinds",
          "mimic_cue": "guarded composure cracking into quiet dread"
        }
      ],
      "dialogue": [
        {
          "dialogue_line_id": "sc04_ln11",
          "speaker_id": "cast_elena_v1",
          "spoken_text": "You left the door unlatched.",
          "delivery": "whispered, clipped breath, ironic restraint"
        }
      ],
      "action_caption": "Elena pauses by the latch; headlights begin sweeping across the wall.",
      "locked": false
    }
  ]
}
```

### 2.4 `EnactmentManifest` (`enactment.json` — Stage 6)
Canonical, engine-agnostic 3D stage description synced 1:1 with the MCP Scene Enacter server:
- `meta`: `scene_id`, `timebase`, `frame_count`, `enacter_schema_version`
- `stage`: `enclosures[]`, `props[]`, `atmosphere`
- `actors[]`: `actor_id`, `cast_actor_id`, `look_id`, `rig_params`, `path_curve`, `pose_keyframes[]`, `gaze_tracks[]`, `mimic_tracks[]`, `locked`
- `lights[]`: `light_id`, `type`, `photometrics`, `gobo`, `transform_curves`, `photometric_curves`, `modifiers[]`, `locked`
- `light_transition_cues[]`: coordinated multi-light transitions
- `cameras[]`: `camera_id`, `sensor`, `rig_type`, `optics_curves`, `transform_curves`, `handheld_profile`, `locked`
- `camera_cuts[]`: shot intervals & in-camera transition definitions

### 2.5 `FilmTake` (`takes/take_NNN.json` — Stage 7)
Immutable record of a single parallel audiovisual scene-filming execution for a shot:
```json
{
  "take_id": "take_002",
  "shot_id": "sh_004_02",
  "parent_take_id": "take_001",
  "retake_order_id": "rtk_003",
  "quality_tier": "proxy",
  "created_at": "2026-12-01T14:22:00Z",
  "provenance": {
    "enactment_hash": "sha256:c17b...",
    "conditioning_bundle_hash": "sha256:e49a...",
    "cast_hashes": { "cast_elena_v1": "sha256:1b03..." },
    "look_hashes": { "look_elena_trench_soaked_bruised": "sha256:f65a..." },
    "model_provider": "video-gen-pro-v2",
    "seed": 48291033,
    "conditioning_weights": {
      "lit_rgb": 0.65,
      "lighting_irradiance": 0.85,
      "depth": 0.90,
      "pose_skeleton": 0.75,
      "instance_mask": 0.80
    }
  },
  "outputs": {
    "video_blob": "sha256:7d3e...",
    "thumbnail_strip_blob": "sha256:31fa...",
    "voice_stems": [
      {
        "cast_actor_id": "cast_elena_v1",
        "dialogue_line_id": "sc04_ln11",
        "audio_blob": "sha256:5c12...",
        "viseme_timing_blob": "sha256:9b20...",
        "start_frame": 40
      }
    ],
    "foley_stem_blob": "sha256:2e91...",
    "ambience_stem_blob": "sha256:6f04..."
  },
  "qa_report": {
    "silhouette_iou": 0.91,
    "lighting_correlation": 0.88,
    "cast_identity_similarity": 0.94,
    "look_continuity_score": 0.93,
    "av_sync_score": 0.96,
    "flagged_frames": []
  },
  "status": "candidate"
}
```

### 2.6 `Annotation` & `RetakeOrder`
Human feedback is structured so both the UI and AI agents can act on it with frame-and-pixel precision:

```json
{
  "annotation_id": "ann_042",
  "author_role": "director",
  "stage": "S7_film_gen",
  "target": {
    "scene_id": "sc_004",
    "shot_id": "sh_004_02",
    "take_id": "take_001"
  },
  "temporal_anchor": {
    "start_frame": 42,
    "end_frame": 78
  },
  "spatial_anchor": {
    "mode": "2d_region",
    "normalized_box": [0.34, 0.18, 0.56, 0.62],
    "entity_ref": "actor_elena",
    "markup_svg_blob": "sha256:88ac..."
  },
  "category": "lighting",
  "comment": "The headlight sweep crosses her face too fast and washes out the shadow. Slow the sweep by 2x and keep her left eye in hard shadow until frame 72.",
  "status": "queued_for_retake",
  "retake_order_id": "rtk_003"
}
```

A **`RetakeOrder`** (`rtk_003.json`) bundles one or more related annotations, records the Orchestrator's **Retake Plan** (which agents will run, which stage nodes are invalidated, estimated cost), tracks execution status, and links the resulting new take IDs (`resolved_by_take_ids[]`).

---

## 3. Dependency DAG & Surgical Invalidation

Herr Direcktor models every shot as a fine-grained Directed Acyclic Graph (DAG) of hashed sub-artifacts rather than a monolithic pipeline:

```mermaid
flowchart TD
    SCR["Script & Dialogue<br/>(S1)"] --> BRK["Breakdown & Sets<br/>(S2)"]
    SCR --> CAST["Cast Identity: Face, Body, Voice<br/>(S3)"]
    CAST --> LOOK["Costumes & Makeup Looks<br/>(S4 — Reusable Across Scenes)"]
    BRK --> LOOK
    BRK --> STRIP["Scene Keyframe Strip<br/>(S5)"]
    LOOK --> STRIP

    STRIP --> GEOM["Enactment: Set + Blocking + Camera<br/>(S6-Geom)"]
    CAST -. "Body Proportions" .-> GEOM
    STRIP --> LIGHT["Enactment: Lighting & Motion Cues<br/>(S6-Light)"]
    SCR --> MIMIC["Enactment: Character & Mimic Tags<br/>(S6-Mimic)"]
    LOOK --> MIMIC

    GEOM --> PASS_G["Depth / Normals / Flow / Masks / Pose"]
    GEOM --> PASS_L["Lit RGB & Lighting Irradiance Pass"]
    LIGHT --> PASS_L
    MIMIC --> PASS_T["Projected Mimic Timeline & Tag Overlay"]

    PASS_G --> FILM["7a. AI Film Take (S7-Video)"]
    PASS_L --> FILM
    PASS_T --> FILM
    CAST --> FILM
    LOOK --> FILM

    SCR --> ADR["7b. Voice / ADR Stems (S7-Voice)"]
    PASS_T --> ADR
    CAST --> ADR
    ADR -. "Optional viseme/lip-sync" .-> FILM

    GEOM --> FOLEY["7c. Scene Foley & Ambience (S7-Sound)"]
    LIGHT --> FOLEY
    BRK --> FOLEY

    FILM --> CUT["8. Chaining, Score & Final Cut (S8)"]
    ADR --> CUT
    FOLEY --> CUT
    SCR --> SCORE["8. Musical Score (S8-Score)"]
    SCORE --> CUT
```

### Partial Pass Reuse on Retake
Because Casting (`S3`), Reusable Looks (`S4`), and Scene Enactment (`S6-Geom`, `S6-Light`, `S6-Mimic`) have independent provenance hashes:
- A **Costume & Makeup edit (`S4`)** (e.g., changing a coat fabric or adding a cheek bruise on `look_elena_trench_soaked_bruised`) **reuses the entire Stage 6 Enacter Conditioning Bundle** (`depth`, `normals`, `flow`, `lighting_irradiance`, `pose`) and invalidates *only* the Stage 7 video takes (and optional Stage 5 strip art) for the exact scenes/keyframes bound to that `look_id`.
- A **Casting face-only edit (`S3`)** updates dependent `S4` look sheets and re-films affected `S7` takes while **reusing** `S6` Enacter passes (whereas a **body-height/proportion edit** also updates the `S6-Geom` mannequin rig).
- A **Director lighting note** mutates only `S6-Light` → re-renders only `lit_rgb` and `lighting_irradiance`, **reusing** cached `depth`, `normals`, `optical_flow`, `instance_mask`, and `pose_skeleton` directly from `.hd/blobs/`, then generates a new `FilmTake`.
- A **Director mimic/expression note** (without changing physical blocking) mutates only `S6-Mimic` → re-projects `mimic_timeline.jsonl` in milliseconds (no 3D geometry or light re-render!), then generates a new `FilmTake`.
- A **Director render-style note** mutates only S7 generation parameters → reuses the entire Stage 6 Conditioning Bundle.
- A **Writer dialogue rewrite** updates `S1` + `S6-Mimic` + `S7-Voice` and prompts whether shot duration/blocking (`S6-Geom`) also needs to expand or contract.

---

## 4. Take Branching, Project Snapshots & Storage Hygiene

1. **Per-Shot Take Trees:** Every shot maintains a tree of takes (`take_001` → `take_002`, `take_003`). The user can switch `active_take_id` instantaneously in the Screening Room or Final Cut NLE without losing alternative takes.
2. **Project-Level Snapshots (Git-Like Local Versioning):**
   - Because all manifests under `script/`, `bible/`, `scenes/`, and `edit/` are compact text files referencing immutable `.hd/blobs/sha256/*`, Herr Direcktor supports lightweight local **Project Snapshots / Branches** (e.g., `snapshot: "Before Act 2 rewrite"`, `branch: "noir-high-contrast-pass"`), optionally backed directly by an embedded Git repo with `.hd/blobs/` tracked externally or pruned via reference counting.
3. **Storage & Garbage Collection:**
   - Binary blobs are deduplicated by SHA-256.
   - Users can configure retention policies (e.g., *"Keep all active & starred takes + last 5 unstarred proxy takes; prune unreferenced intermediate EXR passes after 14 days"*).
4. **Open Export & Interoperability:**
   - **Screenplay:** Fountain (`.fountain`), Final Draft (`.fdx`), PDF.
   - **Keyframe Strips:** PDF storyboard sheets, PNG strips.
   - **3D Enactment:** Universal Scene Description (`.usd`) / `.gltf` + `enactment.json`.
   - **Final Cut:** OpenTimelineIO (`.otio`), FCPXML / EDL (for finishing in DaVinci Resolve or Premiere), and mastered video (MP4 H.264/H.265, ProRes 422/4444).
