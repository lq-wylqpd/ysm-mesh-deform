# AGENTS.md — AI Agent Guide for Authoring `deform.json` (`ysm-mesh-deform`)

This document gives AI coding agents (and technical modelers) the exact, bytecode-verified specification needed to generate a working `deform.json` for any **Yes Steve Model (YSM) 3.0** (`3.0-snap2`) character model using **`ysm-mesh-deform-0.1.0.jar`**.

Working reference example: [`examples/hikari_zero_deform.json`](examples/hikari_zero_deform.json).

---

## 1. Where `ysm-mesh-deform` Loads Configs From

`DeformConfigManager` resolves configs in two ways:

1. **Per-model sidecar (recommended for extracted models)**
   - Path: `<gameDir>/ysm/model/<model_dir>/deform.json`
   - **IMPORTANT**: The model MUST be an **extracted folder** inside `ysm/model/` (not a packed `.zip`, `.ysm`, or `.mxc` archive), because sidecar lookup checks `Files.isDirectory(sourcePath)` and reads `<model_dir>/deform.json`.
   - Matched automatically by YSM's exact `ModelId` hash (`byIdentity=true`); no `"match"` field is required.

2. **External user config (works for BOTH extracted folders AND packed `.ysm` / `.zip` / `.mxc` models)**
   - Path: `<gameDir>/config/ysm_mesh_deform/models/<any_name>.json`
   - Include a top-level `"match"` array of glob patterns (supporting `*`, case-insensitive, matched against the normalized model path and leaf filename after stripping `.ysm` / `.zip` / `.mxc` extensions):
     ```json
     {
       "schema": 1,
       "match": ["*my_model_name*"],
       "deformers": [ ... ]
     }
     ```
   - User configs in `config/ysm_mesh_deform/models/` take priority over model sidecars so users can override parameters without editing the model pack.

---

## 2. Exact `deform.json` Schema (Bytecode-Verified)

All field names match the exact Gson `@SerializedName` annotations in `local.ysmdeform.config.DeformConfig`:

```json
{
  "schema": 1,
  "match": [],
  "deformers": [
    {
      "id": "my_skirt",
      "type": "skirt_drape",
      "anchor_bone": "Body",
      "pelvis_bone": "Waist",
      "visibility_bone": "SkirtDrape",
      "target_bones": [
        "SkirtDrape",
        "SkirtFront",
        "SkirtBack",
        "SkirtSideL",
        "SkirtSideR"
      ],
      "seam_y": 17.18,
      "seam_lock_depth": 0.75,
      "skirt_length": 6.5,
      "ellipse_radius": [2.7, 1.75],
      "subdivisions": 5,
      "limbs": [
        { "start": "RightLeg", "end": "RightLowerLeg" },
        { "start": "LeftLeg", "end": "LeftLowerLeg" }
      ],
      "params": {
        "max_tilt_deg": 49.0,
        "front_shorten": 0.17,
        "side_back_shorten": 0.10,
        "idle_motion_shorten": 0.055,
        "floor_clearance": 0.16,
        "floor_anchor_drop": 6.7
      }
    }
  ]
}
```

### Field Reference & Exact Defaults

| Field | Type | Default | Required | Notes |
| --- | --- | --- | --- | --- |
| `schema` | `int` | `1` | No | Keep `1`. |
| `match` | `string[]` | `[]` | Only for `config/ysm_mesh_deform/models/*.json` | Glob patterns (`*`) matched against model path/name (extensions `.ysm`/`.zip`/`.mxc` stripped). Omit or leave empty for sidecar `deform.json`. |
| `deformers` | `DeformerSpec[]` | `[]` | **Yes** | Non-empty list of deformer entries. |
| `deformers[].id` | `string` | `"default"` | No | Human-readable identifier. |
| `deformers[].type` | `string` | `"skirt_drape"` | **Yes** | Must be `"skirt_drape"` (case-insensitive). Unknown types are skipped. |
| `deformers[].anchor_bone` | `string` | `"Body"` | **Yes** | Upper torso / bodice reference bone. Deformer is skipped if this bone does not exist in `models/main.json`. |
| `deformers[].pelvis_bone` | `string` | `"Waist"` | No | Pelvis/waist reference bone. Falls back to `anchor_bone` if omitted or missing. |
| `deformers[].visibility_bone` | `string` | `null` | No | Optional parent/toggle bone. When scaled to `0` (`\|sx*sy*sz\| < 1e-7`) or hidden (`childrenHidden != 0`), the entire deformer hides cleanly. |
| `deformers[].target_bones` | `string[]` | `[]` | **Yes** | Exact names of all skirt/drape bones whose cubes should be subdivided and deformed. Must contain valid bones with cubes. |
| `deformers[].seam_y` | `float` | `17.18` | **Yes** (tune to model) | Bind-pose Bedrock pixel Y coordinate of the waist/skirt seam (`16 px = 1 block`). |
| `deformers[].seam_lock_depth` | `float` | `0.75` | No | Distance (Bedrock px) below `seam_y` rigidly pinned to the anchor seam so the skirt never detaches from the bodice. |
| `deformers[].skirt_length` | `float` | `6.5` | **Yes** (tune to model) | Bind-pose vertical span (Bedrock px) from `seam_y` down to the bottom hem. |
| `deformers[].ellipse_radius` | `float[2]` | `[2.7, 1.75]` | **Yes** (tune to model) | `[rx, rz]` horizontal hip/pelvis clearance ellipse radii in Bedrock pixels (`X` = side-to-side, `Z` = front-to-back). |
| `deformers[].subdivisions` | `int` | `5` | No | Mesh subdivision count per cube face. Clamped to `[1, 12]` (`<= 0` defaults to `5`). `4–6` is the sweet spot for smoothness vs FPS. |
| `deformers[].limbs` | `{start, end}[]` | `[]` | **Yes** (for leg collision) | Leg bone pairs (e.g. upper leg -> lower leg / knee) used to compute real-time thigh/leg deflection vectors. |
| `params.max_tilt_deg` | `float` | `49.0` | No | Maximum outward skirt tilt angle (degrees) driven by leg swing. |
| `params.front_shorten` | `float` | `0.17` | No | Front panel arc shortening factor under hip bend / sitting. |
| `params.side_back_shorten` | `float` | `0.10` | No | Side and back panel shortening factor under bend. |
| `params.idle_motion_shorten` | `float` | `0.055` | No | Subtle hem shortening during walking/running leg swing. |
| `params.floor_clearance` | `float` | `0.16` | No | Minimum clearance (Bedrock px) kept above the ground plane during seated/low poses. |
| `params.floor_anchor_drop` | `float` | `6.7` | **Yes** (tune to model) | Vertical drop (Bedrock px) from `anchor_bone` pivot to the ground clamp level. |

---

## 3. Model Geometry, Bone & UV Requirements

Before generating `deform.json`, inspect the target model's `models/main.json`:

1. **Separate target bones cleanly**
   - `GeoModelStateMixin` hides **all cubes** on every bone listed in `target_bones` during YSM's rigid native extract pass, and `MeshDeformRenderer` re-emits them as subdivided, depth-sorted deformed quads.
   - **Never** include bones that also hold rigid body parts (legs, torso, arms, accessories, weapons) in `target_bones`. Put only skirt/drape geometry on `target_bones`.
   - Include every child skirt/hem bone explicitly in `target_bones` (listing only a parent group bone will NOT automatically collect cubes from unlisted child bones).
2. **Explicit per-face `{ "uv", "uv_size" }` on target cubes**
   - Every cube on `target_bones` should use explicit per-face UV objects (`"north": { "uv": [...], "uv_size": [...] }`, etc.) so subdivided quads interpolate cleanly across the texture atlas without stretching or bleeding.
3. **Measure bind-pose coordinates directly from `models/main.json`**
   - Coordinates in Bedrock geometry (`models/main.json`) are in **Bedrock pixels** (`16 px = 1 block`), with `Y = 0` at the character's feet.
   - Compute:
     - `seam_y` = highest `origin[1] + size[1]` among the upper skirt cubes (where the skirt meets the bodice/waist).
     - `skirt_length` = `seam_y - min(origin[1])` across all skirt/hem cubes.
     - `ellipse_radius` = `[rx, rz]` covering the model's upper-leg / hip bounding box half-widths (plus `~0.3–0.5 px` margin so thighs don't clip through the skirt in bind/idle pose).
     - `floor_anchor_drop` ≈ vertical distance from `anchor_bone`'s `pivot[1]` down to `Y = 0` minus comfortable clearance (or scaled to match the model's leg length; start near `0.55–0.65 * anchor_pivot_y` and verify in-game while sitting/crouching).
4. **Limb bone pairs (`limbs`)**
   - Inspect the leg hierarchy in `models/main.json`.
   - Standard 2-segment legs: `{ "start": "RightLeg", "end": "RightLowerLeg" }` and `{ "start": "LeftLeg", "end": "LeftLowerLeg" }`.
   - Single-bone legs (no knee child bone): if there is a foot/shoe child bone, use `{ "start": "RightLeg", "end": "RightFoot" }`. Both `start` and `end` must exist in `models/main.json`, otherwise that limb entry is ignored.

---

## 4. Known Rigging & Animation Pitfalls (Read Carefully!)

1. **The `hip_fold` Overstretch Trap (Deep Forward/Backward Lean Animations)**
   - Internally, `SkirtDrapeDeformer` computes `hipFold = smoothstep(30°, 85°, angle(anchor_up, pelvis_up))`.
   - If a custom animation bends the upper torso sharply on `Body` (`anchor_bone`) alone while keeping `Waist` (`pelvis_bone`) near `0°` (for example, `Waist.rotX = +6°`, `Body.rotX = +114°` -> `114°` relative angle), `hipFold` saturates at `1.0` and stretches the rear skirt panel abnormally (~2× bind length).
   - **Rule**: In deep crouching, bowing, or lying animations, **split torso pitch across both `Waist` and `Body`** (e.g. `Waist ≈ +55°`, `Body ≈ +65°` with compensating leg rotations) so the relative angle between `anchor_bone` and `pelvis_bone` stays reasonable.

2. **Model Packed as `.zip` / `.ysm`**
   - Placing `deform.json` inside a `.zip` or `.ysm` file will **not** be read by the sidecar loader (`tryLoadLocalSidecar` requires a directory).
   - Either extract the model into `ysm/model/<model_dir>/` OR place the JSON in `config/ysm_mesh_deform/models/<model_dir>.json` with `"match": ["*<model_dir>*"]`.

3. **YSM 3.0 Compiled Cache**
   - Whenever you edit `models/main.json`, controllers, or animations while testing `deform.json`, delete `<gameDir>/ysm/cache/` (or run YSM reload) before relaunching so stale baked meshes are rebuilt.

4. **Wardrobe / Clothing Hide Toggles**
   - If the model has an animation toggle that hides the skirt, scale `visibility_bone` (or each bone in `target_bones`) to `[0, 0, 0]`. `GeoModelStateMixin` checks both `visibility_bone` and per-bone scale/hidden flags automatically.

---

## 5. Step-by-Step Workflow for an AI Agent

When a user asks you to adapt `ysm-mesh-deform` to their YSM 3.0 model:

1. **Locate the model's `models/main.json`** (and `ysm.json` / `animations/*.json` if present).
2. **Write a short Python inspection script** to list:
   - All bone names, parents, and `pivot` coordinates;
   - All skirt/dress/cape bones, their cube `origin`/`size` min/max X/Y/Z bounds, and UV format check;
   - Leg bone chains (`RightLeg`/`LeftLeg` and knee/foot child bones) and torso/waist bones (`Body`/`Waist`).
3. **Derive exact parameters** from the measured geometry (`anchor_bone`, `pelvis_bone`, `visibility_bone`, `target_bones`, `seam_y`, `seam_lock_depth`, `skirt_length`, `ellipse_radius`, `limbs`, `subdivisions = 5`, `params`).
4. **Write `deform.json`** into `<model_dir>/deform.json` (or `config/ysm_mesh_deform/models/<model_name>.json` with `"match"` if the model is packed) and validate JSON syntax (`python3 -m json.tool`).
5. **Verify in-game (`latest.log`)**:
   - Look for:
     - `YSM Mesh Deform: bound 1 deformer(s) (<N> target bones) to model '<name>' (byIdentity=true)`
     - `YSM Mesh Deform: rendered <M> depth-sorted deformed quads between opaque and translucent passes`
   - Test standing idle, walking, sprinting, crouching/sneaking, sitting, and jumping (plus Iris/Oculus shaders if used), then tune `ellipse_radius`, `seam_lock_depth`, `max_tilt_deg`, and `floor_anchor_drop` if any thigh clipping or floor clipping appears.
