# Godot-Ray-Tracing

**Hardware Ray Tracing Compositor for Godot 4.7+**

A real-time Hardware Ray Tracing solution for Godot 4.7+ built on top of Vulkan Ray Tracing (`RenderingDevice` BLAS/TLAS pipeline) and packaged as a drop-in `CompositorEffect`.

As a foundational base, this project utilizes and builds upon the Godot 4 compute-based ray tracing concepts originally created by [NekotoArts](https://github.com/nekotogd/Raytracing_Godot4).

## Features
- **Hardware Acceleration:** Automatic BLAS build for `MeshInstance3D`, `CSGShape3D`, and `MultiMeshInstance3D` with dynamic TLAS updates every frame.
- **Lighting and Shadows:** Real-time soft shadows with area light simulation for `OmniLight3D`, `SpotLight3D`, and `DirectionalLight3D`.
- **Global Illumination:** Real-time indirect bounce lighting and color bleeding.
- **Advanced Materials:** Full `StandardMaterial3D` support (Albedo, Roughness, Metallic, Emission, UV1 Scale/Offset, Alpha Scissor cutout).
- **Refraction and Glass:** Physical Snell's law refraction with Fresnel reflection and colored transmissive shadows.
- **Temporal Denoiser:** Edge-stopping spatial A-Trous denoiser combined with progressive temporal accumulation.
- **Editor Friendly:** Renders directly inside the 3D editor viewport without hiding gizmos, selection boxes, or grids.

## Requirements
- Godot 4.7 or later
- Vulkan Forward+ Renderer
- A GPU with dedicated Hardware Ray Tracing Cores (NVIDIA RTX series, AMD Radeon RX 6000+, Intel Arc)

## How to Install and Use
1. Install via the **Godot Asset Library**, or copy the `addons/True_Ray_Tracing` folder into your project's `res://addons/` directory.
2. Go to **Project -> Project Settings -> Plugins** and enable **Hardware Ray Tracing Compositor** (verify the exact plugin name in `plugin.cfg`).
3. In your 3D scene, select your `WorldEnvironment` node.
4. In the Inspector, navigate to **Compositor -> Compositor Effects**.
5. Add a new element and choose `RayTracingCompositorEffect`.
6. Ensure **Effect Callback Type** is set to **Pre Transparent**.
7. *(Editor Tip)*: In the 3D viewport, click on **Perspective** (top-left) and enable **Update Continuously**.

## License
Distributed under the MIT License. See `LICENSE` for more information.
