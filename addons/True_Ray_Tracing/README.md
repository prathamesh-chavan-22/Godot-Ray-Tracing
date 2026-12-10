# Godot-Ray-Tracing

**Hardware Ray Tracing Compositor for Godot 4.7+**

A real-time hardware ray tracing solution for Godot 4.7+ built on top of Vulkan Ray Tracing (`RenderingDevice` BLAS/TLAS pipeline) and packaged as a drop-in `CompositorEffect`.

As a foundational base, this project utilizes and builds upon the Godot 4 compute-based ray tracing concepts originally created by [NekotoArts](https://github.com/nekotogd/Raytracing_Godot4).

It has two modes:

- **Full ray tracing** (the default): the effect re-renders the frame with path traced lighting, reflections, refraction and GI from the scene's `StandardMaterial3D`s.
- **Hybrid mode**: Godot renders the frame as usual (any material, any shader) and the effect adds ray traced shadows and, optionally, one bounce of indirect light on top. Built for games: many lights, a moving camera, large worlds.

## Features

- **Hardware Acceleration:** Automatic BLAS build for `MeshInstance3D`, `CSGShape3D`, and `MultiMeshInstance3D`.
- **Lighting and Shadows:** Soft shadows with area light simulation for `OmniLight3D`, `SpotLight3D`, and `DirectionalLight3D`.
- **Global Illumination:** Indirect bounce lighting and color bleeding.
- **Advanced Materials:** `StandardMaterial3D` support (Albedo, Roughness, Metallic, Emission, UV1 Scale/Offset, Alpha Scissor cutout).
- **Refraction and Glass:** Snell's law refraction with Fresnel reflection and colored transmissive shadows.
- **Temporal Denoiser:** Edge-stopping spatial denoiser combined with progressive temporal accumulation.
- **Hybrid mode:** ray traced shadows and GI on top of Godot's own image, with a light grid for many lamps, reprojection and filtering for a moving camera.
- **RT bubble:** only ray trace what's near the camera or player, so large worlds stay fast.
- **Editor Friendly:** Renders inside the 3D editor viewport without hiding gizmos, selection boxes, or grids.

## Requirements

- Godot 4.7 or later
- Vulkan Forward+ renderer
- A GPU with hardware ray tracing (NVIDIA RTX series, AMD Radeon RX 6000+, Intel Arc)

## How to Install and Use

1. Copy the `addons/True_Ray_Tracing` folder into your project's `res://addons/` directory.
2. Go to **Project -> Project Settings -> Plugins** and enable **Hardware Ray Tracing Compositor**.
3. In your 3D scene, select your `WorldEnvironment` node.
4. In the Inspector, navigate to **Compositor -> Compositor Effects**.
5. Add a new element and choose `RayTracingCompositorEffect`.
6. Ensure **Effect Callback Type** is set to **Pre Transparent**.
7. *(Editor Tip)*: In the 3D viewport, click on **Perspective** (top-left) and enable **Update Continuously**.

## Hybrid mode

Turn on **Hybrid Mode**. Then, for every light that should get ray traced shadows, turn that light's own **Shadow > Enabled** *off*. Lights that keep their shadow maps are left to Godot, so nothing is shadowed twice. A common setup: the sun keeps its shadow map for the distance, while the street lamps are ray traced.

![Godot raster shadows, hybrid ray traced shadows, and the lighting factor](../../docs/hybrid_shadows.jpg)

*Left: Godot's own shadow maps. Middle: hybrid mode, with the sun and lamp traced. Right: the lighting factor (debug view `HYBRID_LIGHT_RATIO`).*

**How it works.** The visible surfaces are rebuilt from Godot's depth and normal buffers. For each pixel the effect computes, per colour channel,

```
factor = (ambient + Σ visibility_i · light_i) / (ambient + Σ light_i)
```

where `light_i` is the light's diffuse contribution as Godot computes it (its attenuation and spot cone) and `visibility_i` is traced. Godot's colour is multiplied by that factor. Albedo and textures cancel out, so custom shaders and any material keep their look. The factor, not the colour, is accumulated over frames, so the image stays sharp.

**Many lights.** Each frame the omni and spot lights are sorted into a 32×32 grid around the camera (up to 15 per cell), so a pixel only looks at the lights that can reach it. Of those, `hybrid_light_samples` are picked at random in proportion to their brightness there (weighted reservoir sampling, unbiased), so the cost stays flat as lamps are added. Soft shadows use each light's `light_size`.

![A night street with 64 ray traced lamps](../../docs/street_64_lamps.jpg)

**Moving camera.** While the camera moves:

- each pixel reuses last frame's factor where its surface was (reprojection, with surfaces rejected when their distance doesn't match);
- newly revealed pixels start from 4 samples;
- tracing is interleaved in 8×8 tiles, one frame in four;
- an edge-aware filter smooths what's left. It fades out as a still image converges.

![Moving camera: before, hybrid mode now, converged reference](../../docs/moving_camera.jpg)

*Left: one sample per frame (before). Middle: reprojection, interleave and filter. Right: the converged still image at the same camera position.*

**GI** (`hybrid_gi_strength`). This replaces Godot's flat ambient light with one traced bounce:

- a ray that escapes brings the sky or ambient light, so blocked directions darken corners;
- a ray that hits a surface on screen brings that surface's colour from Godot's image, with its real textures and lights;
- off screen, an estimate from the hit material.

![GI off and on: the red wall bleeds onto the white floor](../../docs/gi_bounce.jpg)

| Setting | Default | What it does |
|---|---|---|
| `hybrid_mode` | off | Hybrid instead of full ray tracing |
| `hybrid_light_samples` | 1 | Shadow rays per pixel shared by the omni/spot lights (0 = trace every light) |
| `hybrid_max_lights` | 64 | At most this many lights per frame, the ones that matter most near the camera |
| `hybrid_temporal` | on | Reproject last frame's lighting while moving |
| `hybrid_interleave` | on | While moving, trace each 8×8 tile one frame in four |
| `hybrid_filter_strength` | 1.0 | Edge-aware smoothing while the image is still noisy |
| `hybrid_gi_strength` | 0.0 | One bounce of traced indirect light instead of the flat ambient |
| `hybrid_gi_distance` | 30 m | How far GI rays look for surfaces |
| `quality_preset` | Custom | LOW / MEDIUM / HIGH set the hybrid settings in one go |

Without hardware ray tracing the effect leaves the frame alone. In hybrid mode, check before turning shadow maps off:

```gdscript
if RayTracingCompositorEffect.hardware_supported():
    lamp.shadow_enabled = false   # ray traced
```

## RT bubble (large worlds)

Set `rt_radius` (in metres) and only geometry and lights within that distance of the camera are put in the acceleration structure. If a node in the `rt_bubble_center` group exists (the player, for example), the bubble follows that node instead.

- **Rescans:** the scene tree is walked again only after the centre moves `bubble_rescan_distance`, and then in slices of `bubble_scan_budget_ms` per frame. The same goes for packing the new acceleration structure, so walking through the world doesn't hitch.
- **Moving objects:** put them in the `rt_dynamic` group so they're updated every frame.
- **Edge:** over the last `bubble_fade` metres the ray traced result fades into Godot's own. In full mode, objects beyond the bubble are drawn by Godot.

![Full ray tracing of a 4 km world: whole scene vs a 150 m bubble](../../docs/rt_bubble.jpg)

## Debug views

| Debug mode | Shows |
|---|---|
| `HYBRID_POSITION` / `HYBRID_NORMAL` / `HYBRID_VELOCITY` | What Godot's buffers say (1 m grid, normals, motion) |
| `HYBRID_POSITION_ERROR` / `HYBRID_NORMAL_ERROR` | Rebuilt surface vs the traced one (1.0 = 10 cm / 45°) |
| `HYBRID_LIGHT_RATIO` | Hybrid mode's lighting factor |

`stats` reports the CPU time of the scene sync, the render-thread time, the TLAS size and the GPU time of the effect.

## Performance

Measured on an RTX 3050 Ti laptop GPU at 1280×720.

| Test | Before | Now |
|---|---|---|
| 4 km world (2,000 buildings, 64,000 props), camera moving, full mode | 259 ms/frame | 5.3 ms/frame with a 150 m bubble |
| Same world, hybrid mode: frames over 12 ms | 24 | 0 (worst 9 ms) |
| Night street, hybrid, 16 → 64 lamps (GPU) | 0.93 → 2.53 ms | 0.63 → 0.59 ms |
| Night street, moving camera: difference to converged image | 3.39 / 255 | 1.29 / 255 |
| Test scene: Godot raster / hybrid traced shadows / full mode | | 1.1 / 1.3 / 2.9 ms per frame |
| Hybrid GI, night street (GPU) | | +0.4 ms still, +0.2 ms moving |

Hybrid shadows match Godot's own shadow maps to within 0.46/255 on average. With every light keeping its shadow map, the image is identical to Godot's.

## Known limits

- Hybrid mode needs the Forward+ renderer's depth and normal buffers; elsewhere it skips the frame and prints a warning.
- Transparent objects aren't in Godot's depth buffer. They're drawn after the effect with Godot's own lighting, but they still cast tinted ray traced shadows.
- A single `MultiMeshInstance3D` is gathered in one go during a rescan (a 2,000-instance chunk costs up to about 7 ms).
- GI hits that are off screen use an estimate (albedo × ambient and directional light).
- While moving, the filter softens fine shadow detail; it sharpens again once the camera stops.

## License

Distributed under the MIT License. See `LICENSE` for more information.
