---
name: awake-mobile-gpu-performance
description: >
  Mobile tile-based GPU (Adreno/Mali) fragment, bandwidth, Early-Z, instancing, LOD, and
  render-pass rules for Awake Core shaders, materials, and Vulkan/WebGPU passes. Use before
  editing ASL shaders, shadow sampling, terrain shaders, skinned instancing, LOD quality presets,
  post/outline passes, or auxiliary render targets.
license: Apache-2.0
metadata:
  author: awake
  last-updated: '2026-12-09'
---

# Awake Mobile GPU Performance

Desktop GPUs and Lavapipe hide fragment overdraw, texture bandwidth, and extra render passes that
cut frame rate in half on mobile tile-based deferred renderers (Adreno, Mali). Pair this skill with
[awake-render-pipeline](../awake-render-pipeline/SKILL.md) and
[awake-render-vulkan](../awake-render-vulkan/SKILL.md) before changing shaders or passes.

## Rule 1 — Never pay per-pixel work for inactive features

Every fragment instruction and texture fetch runs across the full scene target every frame. Guard
optional or zero-contribution work before touching memory or transcendentals:

- **Shadows (`cascadeShadowSampling`)**: return `1.0` / `-1` immediately when the active cascade
  count is `< 1` (shadows disabled) or `viewDepth` exceeds the last active cascade's reach — before
  `sqrt`, `textureDimensions`, `normalize`, or the cascade loop — and skip unused cascade slots.
- **Terrain layer blending (`terrainLayersShader`)**: guard each slot's `layerParams` fetch,
  tiling `pow()`, and `albedoLayers` fetch inside a positive-share `iff`, and guard height-blend
  math inside a positive-sharpness `iff` so single-layer pixels and linear palettes
  (`blendSharpness == 0`) do not pay for unused slots.
- **Full-screen overlays and outlines**: skip the pass completely when no drawable uses the style,
  and scissor the draw to affected screen bounds instead of shading every pixel of the frame.

## Rule 2 — Compute UV derivatives once in uniform control flow for guarded fetches

WGSL forbids implicit-derivative `textureSample` inside non-uniform `iff` branches. Do not remove
the `iff` guard to satisfy WGSL validation — instead:

1. Compute `dpdx(uv)` and `dpdy(uv)` once in uniform control flow before the branch.
2. Sample inside `iff(...)` with explicit gradients (`textureSampleGrad` for 2D textures or the
   2D-array gradient builtin in `awake:asset:shader-dsl`), scaling the precomputed derivatives by
   each layer's inverse tiling.

## Rule 3 — Preserve tile-based GPU Early-Z / FPK for opaque geometry

Never route `OPAQUE` geometry through `MASK` (alpha-tested `discard`) or `BLEND` pipelines or
passes. A single `discard;` in the fragment shader disables hardware Early-Z and Forward Pixel Kill
(FPK) on Adreno and Mali, forcing the GPU to shade occluded pixels behind walls, terrain, and
characters:

- Every opaque scene shader family in `PackShaderSets` must provide a discard-free `solidOpaque`
  companion with identical material-group bindings, selected via `PipelineTable`
  (`solidOpaque = true`) when a draw is opaque and unfaded.
- Keep skybox and celestial features drawing after opaque geometry with `depthCompareLessEqual`
  and depth writes disabled so opaque geometry rejects occluded sky fragments in Early-Z
  (guarded by `EarlyZAndFastTierShaderTest`).

## Rule 4 — Size auxiliary render targets to the scene, never a hardcoded constant

Never allocate full-precision or fixed-size auxiliary buffers (such as `2048×2048` `D32_SFLOAT`
arrays) independent of render scale. On mobile, auxiliary masks and intermediate targets must scale
with the scene render target and use the narrowest format and layer count the feature needs.

## Rule 5 — Minimize native-resolution load/store passes and CPU stalls on TBDR

Each separate render pass on the swapchain image forces a tile-based GPU to write the full native
framebuffer out to DRAM and read it back on the next pass:

- **Merge unscaled 1× direct-present Scene + UI into one render pass**: single-sample native 1×
  frames without swapchain post-passes or UI image passes must record Scene and UI inside a single
  direct-present swapchain render pass (`1` pass, verified by `VulkanUnscaledSceneUiMergeTest` and
  `RenderScaleParityTest`) instead of flushing full-resolution color to DRAM and reloading it.
- **Record offscreen UI passes inline without `vkWaitForFence` stalls**: enqueue offscreen UI
  layers (`drawUiToTexture`, blur chains, `compositeUiTargets`) to record inline at the start of
  the frame command buffer with image barriers rather than submitting mid-frame synchronous fence
  waits that stall the CPU-GPU pipeline (`VulkanInlineOffscreenUiTest`).
- **Gate main-pass `SceneDepth` reuse strictly on active post-opaque readers**: when reusing
  main-pass depth to eliminate a duplicate `SceneDepth` geometry pre-pass, split the main render
  pass into opaque store-depth + post-opaque read-only-depth phases **only** when an active
  post-opaque `SceneDepth` reader actually runs on that frame. Never split normal 1× unscaled
  frames that have no active `SceneDepth` consumer.
- Combine consecutive scaled passes (for example, drawing a scaled frame's upscale and UI in one
  swapchain render pass rather than clear + upscale + UI passes).
- Prefer `LOAD_OP_DONT_CARE` / `STORE_OP_DONT_CARE` (and `GPUStoreOp.Discard` on WebGPU) for
  transient depth, resolved MSAA color, and full-target opaque upscale attachments whose contents
  are not needed across passes.
- Keep `Low` mobile quality defaults free of anisotropic filtering and expensive multi-tap PCF.
- **Never let a consumer quality override silently escalate a mobile preset above Core's mobile
  budget**: `RenderQualitySettings.shadowBudgetOverride` and `effectQualityOverride` on mobile
  `Auto` / `Low` / `Medium` presets must stay at or below `ShadowBudget.Reduced` (2 × 1024²) and
  16-bit shadow depth; reserve `ShadowBudget.Default` (3 × 2048²) for explicit `High` or desktop
  presets, and lock mobile tier ceilings with a preset-budget unit test.

## Rule 6 — Cut crowd draw calls and descriptor traffic with textured skinned instancing

Crowded characters that share a textured skinned mesh and material must batch through textured
skinned instancing (`VertexFormat.PositionNormalColorUvSkin`, `SkinnedInstanceBatching.kt`, and
`PackShaderSets.SkinnedInstancedTextured` with its `solidOpaque`,
`PackShaderSets.SkinnedInstancedTexturedSimpleLit`, and shadow/masked depth variants) rather than
issuing per-character draw calls and descriptor writes. Keep palette uploads revision-tracked
(`SkinnedPose.poseRevision`) so static poses skip GPU buffer writes
(`TexturedSkinnedInstancingParityTest`).

## Rule 7 — Account for `LodQuality(bias = 1)` on Low and mobile close-ups

Low and mobile graphics presets commonly apply `LodQuality(bias = 1)`, which pushes every
`MSFT_lod` asset one level coarser even at close camera range (rendering LOD1 right in front of
the camera). Never cook aggressive `MSFT_lod` reduction ratios or leave interior UV seams unlocked
assuming LOD1 is only seen in the distance — verify close-up visual quality under forced
`LodQuality(bias = 1)` before enabling cooked LODs on open-boundary textured meshes (see
[awake-render-headless-verification](../awake-render-headless-verification/SKILL.md) Rule 8).

## Rule 8 — Guard shader, pass, and draw-count costs with automated tests

Visual parity tests catch wrong pixels, not wasted work. Pair shader and pass changes with tests:

- **Shader WGSL assertions**: verify emitted WGSL contains expected early-outs (`if (cascadeCount < 1)`,
  `if (viewDepth > ...)`), guarded `textureSampleGrad` fetches, guarded height-blend blocks, and
  discard-free `solidOpaque` companions (`ShadowFadeShaderTest`, `PagedTerrainLayersShaderTest`,
  `EarlyZAndFastTierShaderTest`).
- **Pass-count, inline-UI, and RT-size assertions**: verify normal 1× unscaled Scene + UI frames
  stay `1` render pass, scaled frames merge upscale + UI, offscreen UI triggers zero synchronous
  fence submits, and auxiliary buffers scale with the scene (`RenderScaleParityTest`,
  `VulkanUnscaledSceneUiMergeTest`, `VulkanInlineOffscreenUiTest`).
- **Instanced draw-count parity**: verify textured skinned crowds fold to one color draw and one
  shadow draw across Vulkan and WebGPU (`TexturedSkinnedInstancingParityTest`).
