# 02 — Scene Enacter (`raylib` Native App) & Engine-Agnostic MCP Protocol

The **Scene Enacter** is the signature architectural bridge of **Herr Direcktor**. Positioned between the 2D **Scene Keyframes (`poses, dialogue, set`)** (Stage 5) and **Parallel Scene Filming, Voice & Sound** (Stage 7), it is a standalone, deterministic 3D staging application controlled over the **Model Context Protocol (MCP)**.

### Design Philosophy: Option A (Schematic & Suggestive Lighting, Realistic Camera)
Rather than spending heavy offline compute on photorealistic CGI over crash-test dummies (whose grey-clay bounce light is largely overwritten when the Film-Gen AI re-dreams real materials), the Scene Enacter defaults to **Option A**:
- **Realistic physical cameras & precision camera movements** (true projection matrices, focal length, aperture/DoF plane, dolly/crane/handheld splines, whip-pans, rack focus).
- **Suggestive, high-clarity expressive lighting** (real-time shadow maps, hard/soft spot cones, projected gobos, Kelvin/RGB gel transitions, moving light beams, and lightweight volumetric beam proxies) rendered into clean **`lit_rgb`** and **`lighting_irradiance`** passes.
- **Dummy placeholder actors & schematic sets** paired with exact frame-synchronized **Character & Mimic Textual Tags** and native G-buffer conditioning passes.

This gives downstream film-generating AI agents unambiguous spatial, optical, lighting-motion, and acting instructions while rendering a 5-second shot in **under a second**—fast enough for autonomous AI execution across an entire feature film.

---

## 1. Engine-Agnostic Architecture (`raylib` Primary + Optional Pluggable Adapters)

AI agents communicate exclusively with a standardized **MCP Scene Enacter Server** interface. The primary built-in implementation is a **single native `raylib` binary** with a purpose-built deferred GLSL pipeline; external DCCs remain strictly optional pluggable adapters over the identical MCP contract.

```mermaid
flowchart LR
    Agents["MCP Client Agents<br/>(Set, Blocking, Gaffer, DP)"] <-->|JSON-RPC / MCP| Router["Herr Direcktor<br/>MCP Scene Router"]
    UI["GPUI Studio UI &<br/>Viewport Image Components"] <-->|Offscreen RGBA Frame Stream<br/>+ Pointer/Gizmo Events| Router

    Router <--> Raylib["Primary (Tier 1): Offscreen raylib Enacter<br/>(Custom Deferred GLSL + G-Buffer AOVs)"]
    Router -. Optional (Tier 2) .-> Blender["Blender Adapter<br/>(EEVEE Next / Cycles Path-Traced GI)"]
    Router -. Optional (Tier 2) .-> Other["Other Adapters<br/>(Godot / Unreal)"]
```

### Offscreen `raylib` Viewport Streaming Architecture
To keep the **GPUI** desktop UI completely decoupled from OpenGL context ownership:
1. **Offscreen Render Targets:** The `raylib` Scene Enacter runs headless/offscreen (rendering into GPU FBOs / `RenderTexture2D`s for the **Stage Director View** and **Active Camera Monitor**, as well as any active G-buffer pass peek).
2. **Low-Latency Frame Stream:** Each rendered viewport frame is published as a raw RGBA buffer (via lock-free shared-memory ring buffer or local IPC pipe) to a plain **GPUI `ViewportImage` component**, which uploads and displays it natively at interactive frame rates.
3. **Input & Pick Forwarding:** Pointer orbit/pan/zoom, 3D gizmo drags, and entity click-picks captured on the GPUI `ViewportImage` are forwarded back to the `raylib` Enacter (which resolves exact 3D raycasts / `instance_mask` ID picks and emits declarative scene patches).
4. **Zero-Cost Pass & Backend Switching:** Switching the Camera Monitor between `Lit RGB`, `Lighting/Irradiance Only`, `Depth`, `Normals`, `Optical Flow`, `Instance Masks`, `Pose Skeleton`, `Tag Overlay`—or previewing an optional Tier 2 Blender frame—simply switches which frame buffer feeds the GPUI image stream without touching UI code.

### Backend Conformance Tiers

| Tier | Backend | Role & Strengths | Capabilities |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Primary Built-in)** | **Offscreen `raylib` + Custom Deferred GLSL** (C/C++/Rust) | Zero external dependencies, instant startup, decoupled offscreen RGBA stream into GPUI image components, deterministic `for f in start..end` frame-stepping, direct framebuffer-to-FFmpeg export, native MCP server in one binary | Schematic geometry, 24-bone articulated mannequins + gaze look-at, deferred G-buffer (`depth`, `normals`, `optical_flow`, `instance_mask`, `lit_rgb`, `lighting_irradiance`), real-time shadow maps, spot cones, gobo projection, Kelvin transitions, lightweight volumetric cone proxies, exact `GetWorldToScreen()` 2D mimic tag overlays |
| **Tier 2 (Optional Pluggable)** | **Blender** (EEVEE Next / Cycles via `bpy`) *(or Godot / Unreal)* | Strictly optional upgrade for rare shots whose visual hook depends on true multi-bounce indirect GI, mirror reflections, or physical caustics | Full Tier 1 MCP surface + path-traced multi-bounce lighting, true volumetric scattering, physical lens bokeh, 16/32-bit EXR AOV passes |

### Canonical Coordinate & Time Conventions (All Backends)
- **Coordinate System:** Right-handed, **Y-up**, meters (`1.0 unit = 1 meter`). Adapters targeting Z-up engines (Blender, Unreal) perform lossless transform conversion at the adapter boundary.
- **Rotations:** Intrinsic Euler `YXZ` (Yaw, Pitch, Roll in degrees) for human/agent readability, with quaternions supported for gimbal-free interpolation.
- **Timebase:** Exact integer frame index `f` over a rational frame rate (`fps_num / fps_den`, e.g., `24/1` or `24000/1001`).

---

## 2. Schematic Stage & Placeholder Actors

### 2.1 Schematic Sets
Sets are deliberately lightweight and semantically clean so AI agents can reason about geometry without visual clutter:
- **Architectural Primitives:** Rooms/enclosures, walls (with parametric doorway/window cutouts), floors, ceilings, stairs, columns, ground planes.
- **Schematic Props:** Box/cylinder/proxy-mesh furniture and hero props (tables, chairs, vehicles, weapons, glasses) tagged with `semantic_class` (e.g., `"prop.dining_table"`, `"prop.glass_whiskey"`) and `material_hint` (`"matte_plaster"`, `"wet_asphalt"`, `"reflective_glass"`, `"dark_wood"`).
- **Neutral Base Albedo:** By default, schematic sets use calibrated mid-grey (`#808080` matte) or subtle semantic pastel tinting so that **lighting, shadows, and color temperature transitions read with maximum contrast**.

### 2.2 Placeholder Actors *(Driven by Stage 3 Algorithmic Face & Body Genomes)*
Each character on stage is represented by an articulated schematic mannequin bound to a locked Stage 3 `cast_actor_id` and an active Stage 4 `look_id` (Costume & Makeup Look):
- **Parametric Face & Body Rig:** Instead of identical generic crash-test dummies, the mannequin's head geometry, facial planes (jaw, nose, brow, hair silhouette), and body build/proportions are instantiated **directly from the Stage 3 `face_genome` and `body_genome`** on a standard 24-bone humanoid rig (root, pelvis, spine, chest, neck, head, eyes, shoulders, elbows, wrists, hands, hips, knees, ankles). This means each actor's unmistakable facial/body silhouette is already present in the `lit_rgb`, `depth`, and `normals` passes from every camera angle—optionally paired with coarse schematic facial blendshape weights (brow furrow, jaw open, gaze) reinforcing the textual mimic tags.
- **Blocking & Locomotion:** Keyframed root paths (cubic splines on floor/surfaces), orientation/facing targets, procedural walk/sit/stand base postures, and explicit upper-body/head/hand pose overrides.
- **Gaze Solver:** Actors can lock eye/head gaze onto a world point, another actor's eyes (`actor:elena.eyes`), a prop (`prop:letter`), or the active camera lens (`camera:main`) with configurable blend weight and anticipation lag.
- **Distinct Instance Identity:** Every actor receives a deterministic unique `instance_id` color in the Segmentation Mask pass and a clean 3D silhouette.

---

## 3. Character & Mimic Textual Tagging System

Because placeholder mannequins have schematic faces and bodies, **performance nuance** is carried by a first-class, frame-accurate **Character & Mimic Tagging System**.

### 3.1 Tag Schema
Every placeholder actor carries:
1. **Persistent Cast & Scene Look Binding:** Links to both the actor's Stage 3 **Cast Identity Pack** (`cast_actor_id`, locked face/body reference sheets & embeddings) and their active Stage 4 **Costume & Makeup Look** (`look_id`, reusable wardrobe/hair/makeup/condition state for this scene, e.g., `look_elena_trench_soaked_bruised`).
2. **Timecoded Mimic & Performance Tracks:** Overlapping temporal spans attached to specific body regions (`head`, `face`, `eyes`, `mouth`, `hands`, `torso`, `full_body`).

```json
{
  "actor_id": "actor_elena",
  "cast_actor_id": "cast_elena_v1",
  "look_id": "look_elena_trench_soaked_bruised",
  "mimic_tracks": [
    {
      "tag_id": "mim_001",
      "category": "facial_mimic",
      "region": "face",
      "start_frame": 24,
      "end_frame": 96,
      "intensity_curve": [[24, 0.2], [48, 0.9], [96, 0.7]],
      "text": "guarded composure cracking into quiet dread; tightened jaw, slight furrow between brows",
      "micro_tags": ["jaw_clench", "brow_furrow", "suppressed_fear"]
    },
    {
      "tag_id": "mim_002",
      "category": "gaze",
      "region": "eyes",
      "start_frame": 60,
      "end_frame": 96,
      "target": "actor_marcus.eyes",
      "text": "darting sideways glance avoiding direct eye contact until frame 84, then locks fiercely"
    },
    {
      "tag_id": "mim_003",
      "category": "dialogue_delivery",
      "region": "mouth",
      "start_frame": 40,
      "end_frame": 88,
      "dialogue_line_id": "sc04_ln12",
      "text": "whispered, clipped breath, ironic restraint",
      "spoken_text": "You left the door unlatched."
    }
  ]
}
```

### 3.2 Dual Export Representation for Film-Generating Agents
Different video-generation agents consume semantic performance instructions in different ways. The Scene Enacter therefore exports **both**:
1. **Structured Projected Sidecar (`mimic_timeline.jsonl`):** For every rendered frame `f`, the Enacter projects each visible actor's 3D bone anchors (`head`, `face`, `hands`, `full_body`) through the active camera into normalized 2D screen coordinates (`bbox: [x1, y1, x2, y2]`, `anchor: [u, v]`, `visibility: 0.0..1.0`, `depth_m`), paired with all active character/mimic/dialogue tags and their interpolated intensity at frame `f`. Film-Gen agents use this to drive regional attention, LoRA/identity grounding, and frame-windowed prompts.
2. **Optional Annotated Tag-Overlay Pass (`tag_overlay.mp4`):** A clean, high-contrast schematic video pass where compact callout badges (e.g., `[ELENA: guarded dread | gaze -> MARCUS]`) track each actor's bounding box—useful both for human director review and for multimodal VLM-guided film-generation pipelines.

---

## 4. Expressive Camera System

Cameras in the Scene Enacter model real cinema optics and mechanical grips so the DP agent (and human Director) can compose shots with precision.

### 4.1 Physical Optics Parameters (All Keyframeable)
- **Sensor Gate:** Super 35, Full Frame 36×24mm, 65mm Large Format, or custom aspect ratio (`2.39:1`, `1.85:1`, `16:9`, `4:3`).
- **Focal Length & Zoom:** Exact focal length in mm (e.g., `24mm`, `50mm`, `85mm`, `135mm`) with keyframeable optical zoom curves (supporting true **dolly-zoom / contra-zoom** when paired with dolly translation).
- **Aperture & Depth of Field:** T-stop (`T1.4` – `T22`), `focus_distance_m`, or `focus_target` (pin focus dynamically to `actor_elena.eyes` or rack-focus smoothly between two targets over `[f1, f2]`).
- **Shutter & Motion:** Shutter angle (default `180°`, adjustable for crisp staccato `45°` or dreamy smeared `360°`).

### 4.2 Camera Rigs, Movements & Transitions
- **Rig Presets:** `tripod_locked`, `dolly_track`, `crane_jib`, `steadicam`, `handheld` (with parameterized Perlin frequency/amplitude breath & micro-shake), `orbital_arc`, `free_spline`.
- **Precision Paths:** Position and look-at target (or orientation) defined via cubic Bezier / Catmull-Rom splines with explicit easing (`linear`, `ease_in_out`, `custom_bezier`).
- **In-Camera Transitions:**
  - `hard_cut`: Instantaneous switch between active cameras on the scene timeline.
  - `whip_pan_bridge`: Synchronized high-angular-velocity pan out of Shot A and into Shot B (generating matching motion-blur optical flow cues).
  - `occluder_wipe`: Camera passes behind a foreground schematic pillar/actor to create a motivated hidden cut.
  - `rack_defocus_transition`: Intentional extreme defocus out / focus in across a cut.
  - `optical_dissolve` / `match_cut_anchor`: Exported as timeline metadata + overlapping frame handles for the Film-Gen and Editor agents.

---

## 5. Expressive Lighting System (Static & Moving Light)

Lighting in Herr Direcktor is elevated to a **primary expressive and narrative instrument**—explicitly restoring moving lights, shifting color temperatures, and timed light transitions as directorial language.

### 5.1 Fixture Types & Photometrics
| Fixture Type | Key Parameters | Typical Cinematic Use |
| :--- | :--- | :--- |
| `area` (Softbox / Bounce) | `width_m`, `height_m`, `intensity_ev`, `kelvin`, `tint_rgb`, `spread_deg` | Soft key/fill, window skylight, overhead softboxes |
| `spot` (Fresnel / Leko) | `intensity_ev`, `kelvin`, `tint_rgb`, `outer_cone_deg`, `penumbra`, `barn_doors`, `gobo_pattern` | Hard dramatic key, theatrical pools, Venetian blind/window-pane shadow projections |
| `point` (Practical Bulb) | `intensity_ev`, `radius_m`, `kelvin`, `tint_rgb`, `falloff` | Lamps, candles, hanging bulbs, muzzle flashes |
| `directional` (Sun / Moon) | `elevation_deg`, `azimuth_deg`, `intensity_ev`, `kelvin`, `angular_diameter_deg` | Exterior daylight/moonlight, time-of-day shifts |
| `tube` (Linear LED / Neon) | `length_m`, `radius_m`, `intensity_ev`, `kelvin`, `tint_rgb` | Cyberpunk/noir neons, hallway fluorescents, accent rims |
| `negative_fill` (Flag / Cutter) | `width_m`, `height_m`, `opacity` | Carves shadows, blocks spill light to create noir contrast |
| `volumetric_medium` | `density`, `anisotropy`, `scatter_rgb`, `height_falloff` | Haze, rain mist, visible light shafts/god-rays |

### 5.2 Dynamic Light Choreography & Transitions
Every light attribute—**position, aim target, rotation, intensity, Kelvin temperature, RGB gel tint, cone angle, gobo offset/rotation, and volumetric density**—is keyframeable on precision animation curves, plus composable procedural behaviors:

- **Sweeping / Tracking Light Motion:** E.g., passing car headlights raking across a dark apartment wall and across an actor's face (`animate_transform` along a spline + animated `aim_target`), a swinging bare bulb casting oscillating shadows, or a searchlight/lighthouse beam.
- **Expressive Light Transitions (Cues):**
  - *Light-Reveal / Light-Wipe:* Opening a shot in near-darkness and sweeping a narrow spotlight or raising a motivated practical to reveal an actor or prop without moving the camera.
  - *Emotional Chromatic Cross-Fade:* Smoothly shifting key light from warm `3200K` amber to cold `6500K` cyan (or shifting key-to-rim ratio) synchronized to a dramatic dialogue beat.
  - *Silhouette Inversion:* Dimming the key while boosting backlight/volumetric haze to turn a figure into a stark silhouette on a plot twist.
  - *Procedural Modifiers:* `flicker` (dying fluorescent, firelight, TV screen glow), `pulse` (siren/neon), `swing_pendulum` (hanging lamp physics).
- **Light-Only Pass Guarantee:** Because the Enacter exports a dedicated **Lighting / Irradiance & Shadow-Only Pass** alongside the Lit Schematic RGB pass, even subtle moving shadows and color-temperature transitions are transmitted unambiguously to downstream video-generation models.

---

## 6. Multi-Pass Conditioning Export Bundle

To satisfy *any* current or future film-generating AI agent, the Scene Enacter exports a versioned, frame-synchronized **Conditioning Bundle** negotiated via capability profiles.

### 6.1 Available Conditioning Streams

| Stream ID | Format | Description & Downstream Purpose |
| :--- | :--- | :--- |
| `lit_rgb` | MP4 / PNG seq (sRGB) | Schematic sets & mannequins illuminated by the exact expressive lighting rig, shadows, and colored gels. Primary visual guide for lighting + composition. |
| `lighting_irradiance` | EXR / PNG seq | Pure lighting, bounce, and shadow intensity on uniform white clay (`#FFFFFF`) geometry—isolates moving lights, gobos, and light transitions cleanly from albedo. |
| `depth` | EXR (metric) + PNG (normalized) | Camera-space Z-depth per pixel. Drives 3D geometric consistency, parallax, and ControlNet/depth-conditioned video models. |
| `normals` | PNG / EXR (camera & world space) | Surface orientation normals for crisp architectural edges and relighting alignment. |
| `optical_flow` | FLO / EXR / visualized PNG | Exact 2D screen-space motion vectors (forward & backward) capturing camera pans/dollies and actor movement. |
| `instance_mask` | PNG seq + `id_map.json` | Crisp per-actor and per-prop color/integer ID masks for regional prompting, character identity locking, and inpainting. |
| `pose_skeleton` | JSON (2D/3D joints) + PNG overlay | OpenPose/MediaPipe-compatible skeletal keypoints per actor for posture and gesture fidelity. |
| `camera_track` | `camera.jsonl` | Per-frame camera intrinsics (`fx, fy, cx, cy, focal_mm, t_stop, focus_m`) and 4×4 extrinsics matrix. |
| `mimic_tags` | `mimic_timeline.jsonl` | Per-frame active character IDs, wardrobe states, facial mimic tags, gaze targets, dialogue cues, and 2D screen-space bounding boxes. |
| `tag_overlay` | MP4 (optional) | Schematic RGB with cleanly rendered actor/mimic textual callout badges for human review or VLM-conditioned generators. |

### 6.2 Capability Negotiation
When invoking `render.export_conditioning_bundle`, the Film-Gen Director agent specifies the `requested_streams` matching the active video-generation backend (e.g., a depth+pose+lit_rgb+mimic_tags model vs. a full irradiance+flow+mask pipeline). Unused passes are skipped to save render time and disk space.

---

## 7. MCP Server Protocol & Embedded Code Mode (`rquickjs`)

The Scene Enacter exposes a standard **Model Context Protocol (MCP)** server (transport: stdio for local adapters or Streamable HTTP/WebSocket for embedded/remote servers).

To eliminate tool-schema context bloat and multi-turn round-trip latency—and let AI agents use real math, loops, and choreography helpers when directing cameras, moving lights, and mimic timelines—the primary authoring interface is **Embedded MCP Code Mode (`enacter.eval_script`)** backed by a sandboxed **`rquickjs` (QuickJS)** JavaScript runtime embedded directly in the Rust daemon.

### 7.1 MCP Resources (Read-Only State & SDK Inspection)

| Resource URI | Content Type | Description |
| :--- | :--- | :--- |
| `enacter://sdk/types.d.ts` | `text/plain` | Compact TypeScript declaration file defining the full `scene`, `stage`, `actor`, `light`, `camera`, and `timeline` JS API available inside `enacter.eval_script`. Loaded once by agents instead of 40+ JSON tool schemas. |
| `enacter://capabilities` | `application/json` | Declares backend adapter name, tier (`tier1`/`tier2`), supported passes, volumetric/raytracing support, and max resolution. |
| `enacter://scene/graph` | `application/json` | Full declarative scene tree (sets, props, actors, lights, cameras, lock flags). |
| `enacter://scene/timeline` | `application/json` | Frame range, rational FPS, active camera cut track, animation curves summary, and mimic tag intervals. |
| `enacter://scene/lighting_cues` | `application/json` | Dedicated summary of all light fixtures, light transitions, and procedural modifiers. |
| `enacter://render/{job_id}/manifest` | `application/json` | Status, progress, and content-addressed file paths of an exported Conditioning Bundle. |

### 7.2 Primary Authoring Tool: Embedded MCP Code Mode (`enacter.eval_script`)

- **Signature:** `enacter.eval_script(code: string, agent_role?: string, reason?: string, dry_run?: boolean)`
- **Sandbox Guarantees (`rquickjs`):**
  - Zero filesystem, network, environment, or OS process access—only pure JS stdlib (`Math`, arrays, objects) plus the injected typed `scene` / `stage` / `actor` / `light` / `camera` / `timeline` SDK bindings.
  - Hard memory cap (e.g., 32 MB) and execution timeout (e.g., 500 ms per script).
  - **Atomic Transactions:** Every SDK call records declarative patches into an in-memory transaction buffer. If the script throws an exception or attempts to mutate any entity with `locked: true`, the entire script rolls back with zero partial state and returns exact line/entity diagnostics.
  - **Declarative Portability:** Scripts execute *once* to mutate the canonical `enactment.json` manifest (and log the exact JS source in `.hd/mcp_audit.jsonl` as a single undoable transaction). Optional Tier 2 backends (e.g., Blender) simply load the resulting declarative `enactment.json`.

#### Example Single-Turn Code Mode Choreography (Gaffer + DP Agent)
```js
// Stage a sweeping headlight beam + synchronized Kelvin shift + rack focus in ONE turn
const elena = scene.actor("actor_elena");
const glass = scene.prop("prop_whiskey_glass");

const headlight = light.create("headlight_sweep", {
  type: "spot",
  kelvin: 5600,
  ev: 4.8,
  outerConeDeg: 28,
  penumbra: 0.35,
  gobo: "venetian_blinds"
});

const REVEAL_START = 20, REVEAL_END = 92;
for (let f = REVEAL_START; f <= REVEAL_END; f += 12) {
  const t = (f - REVEAL_START) / (REVEAL_END - REVEAL_START);
  headlight.keyframeTransform(f, {
    pos: [-4.0 + t * 8.0, 2.1, -3.2],
    aim: elena.bone("head")
  });
  headlight.keyframePhotometrics(f, {
    kelvin: 5600 - t * 1800,
    ev: Math.sin(t * Math.PI) * 5.2
  });
}

const cam = camera.get("cam_main");
cam.setOpticsCurve({
  focalMm: [[0, 50], [92, 85]],
  focusTarget: [[0, glass.ref()], [48, glass.ref()], [72, elena.bone("eyes")]]
});

elena.addMimicTag({
  category: "facial_mimic",
  region: "face",
  startFrame: 48,
  endFrame: 92,
  intensityCurve: [[48, 0.2], [72, 0.9], [92, 0.7]],
  text: "guarded composure cracking into quiet dread; tightened jaw",
  microTags: ["jaw_clench", "suppressed_fear"]
});
```

### 7.3 Underlying SDK Surface & Atomic MCP Tools

Every operation below is exposed both inside the **`enacter.eval_script` JS SDK** (preferred for multi-step staging and choreography) and as **optional atomic MCP tools** (for external clients or single-property edits). All mutating operations respect `locked: true` and fail with `LOCKED_ENTITY` if violated.

#### Scene Lifecycle (`scene.*`)
- `scene.init(scene_id, fps_num, fps_den, frame_count, aspect_ratio, ambient_color)` — Initializes or resets a scene workspace.
- `scene.load_manifest(manifest_path)` — Hydrates the 3D stage from a declarative `enactment.json` file (enabling seamless switching between Built-in Viewport and Blender/Godot/Unreal).
- `scene.save_manifest(manifest_path)` — Serializes the current stage back to canonical declarative JSON.

#### Stage & Set (`stage.*`)
- `stage.create_enclosure(id, dimensions_m, openings[], material_hint)` — Creates schematic room geometry with doors/windows.
- `stage.place_prop(id, semantic_class, shape_or_mesh, transform, scale_m, material_hint)` — Places furniture or hero props.
- `stage.animate_prop(id, keyframes[])` — Animates props (e.g., opening door, falling glass, passing car).
- `stage.set_atmosphere(density, anisotropy, scatter_rgb, height_falloff)` — Configures haze/fog for volumetric light beams.

#### Placeholder Actors & Mimic Tags (`actor.*`)
- `actor.spawn(actor_id, cast_actor_id, look_id, initial_transform)` — Spawns a placeholder mannequin automatically proportioned from the Stage 3 `cast_actor_id` body profile and tagged with the active Stage 4 `look_id`.
- `actor.set_look(actor_id, look_id, frame?)` — Swaps or keyframes the active Costume & Makeup Look ID (e.g., if a character removes a coat mid-scene).
- `actor.set_path(actor_id, waypoints[], interpolation, locomotion_mode)` — Defines actor movement across frames.
- `actor.set_pose(actor_id, frame, pose_preset_or_bone_rotations, blend_frames)` — Keyframes skeletal posture/gestures.
- `actor.set_gaze(actor_id, start_frame, end_frame, target_ref, weight)` — Directs head/eye gaze line.
- `actor.add_mimic_tag(actor_id, category, region, start_frame, end_frame, text, micro_tags[], intensity_curve[], dialogue_line_id?)` — Attaches a timecoded character/mimic textual tag.
- `actor.update_mimic_tag(actor_id, tag_id, patch)` / `actor.remove_mimic_tag(actor_id, tag_id)` — Surgical edits during retakes.

#### Expressive Lighting (`light.*`)
- `light.create(light_id, type, transform, aim_target?, intensity_ev, kelvin, tint_rgb, optics_params)` — Spawns an area, spot, point, directional, tube, or negative_fill fixture.
- `light.set_gobo(light_id, pattern_id_or_path, scale, rotation_deg, focus_softness)` — Assigns a projected shadow pattern (venetian blinds, window mullions, foliage, bars).
- `light.animate_transform(light_id, keyframes[], aim_keyframes[], interpolation)` — Choreographs moving lights and sweeping beams.
- `light.animate_photometrics(light_id, intensity_keyframes[], kelvin_keyframes[], tint_keyframes[], cone_keyframes[])` — Choreographs timed lighting transitions, dimming, and chromatic shifts.
- `light.add_modifier(light_id, type, params, start_frame, end_frame)` — Adds procedural light behavior (`flicker`, `pulse`, `swing_pendulum`, `passing_vehicle_sweep`).
- `light.create_transition_cue(cue_id, name, start_frame, end_frame, light_changes[], easing)` — High-level macro for coordinated multi-light transitions (e.g., warm-to-cold beat shift or light-reveal wipe).

#### Cameras & Transitions (`camera.*`, `timeline.*`)
- `camera.create(camera_id, sensor_preset, focal_mm, t_stop, rig_type, transform, aim_target?)` — Creates a physical cinema camera.
- `camera.set_optics_curve(camera_id, focal_keyframes[], t_stop_keyframes[], focus_distance_keyframes[], focus_target_keyframes[])` — Animates optical zoom and rack focus.
- `camera.animate_rig(camera_id, position_keyframes[], aim_keyframes[], roll_keyframes[], handheld_profile?, interpolation)` — Choreographs camera movement.
- `timeline.set_camera_cuts(cuts[])` — Defines shot cuts and in-camera transition metadata (`hard_cut`, `whip_pan_bridge`, `occluder_wipe`, `rack_defocus_transition`, `optical_dissolve`).

#### Visual Inspection & Self-Check (`inspect.*`)
- `inspect.capture_preview(frames[], camera_id?, stream="lit_rgb", include_tag_overlay=true, resolution="768x432")` — Renders fast preview frames returned as image content so VLM agents (DP, Gaffer, Blocking) can visually verify framing, shadows, eye-lines, and tag placement before full rendering.
- `inspect.check_visibility(actor_ids[], frame_step=6)` — Returns per-actor screen coverage %, occlusion warnings, and 180-degree axis checks.
- `inspect.light_meter(target_ref, frames[])` — Measures incident luminance (EV), key-to-fill contrast ratio, and dominant color temperature hitting an actor's face or prop across frames.

#### Rendering (`render.*`)
- `render.export_conditioning_bundle(shot_ids[], requested_streams[], resolution, quality_tier="proxy"|"master", frame_range?)` — Launches asynchronous multi-pass export and returns a `job_id` referencing `enacter://render/{job_id}/manifest`.

---

## 8. Human-Agent Co-Editing Synchronization

Because the human Director can also grab a light, drag a camera spline, or tweak a mimic tag directly in the graphical **Scene Enacter Studio**:
1. Every UI edit emits the exact same declarative patch as an MCP tool call and appends to the unified Undo/Redo stack.
2. When the human manually adjusts a property (e.g., nudges a spotlight angle), the UI offers a one-click **Pin / Lock** toggle so future AI agent retakes respect that manual creative choice.
3. Switching backends (e.g., staging and rendering 95% of the movie in the primary **Native `raylib` Enacter**, then optionally sending one hero mirror/indirect-bounce shot to **Blender**) simply invokes `scene.load_manifest` on the optional Blender MCP adapter using the identical `enactment.json` manifest.
