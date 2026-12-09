---
name: awake-render-webgpu
description: >
  Rules and invariants for Awake's WebGPU rendering backend (`awake:backend:webgpu` and wgpu4k/Dawn integration).
  Read before touching WebGPU pipelines, WGSL/SPIR-V shader bindings, WASM browser canvas resizing, or buffer upload paths.
  Trigger keywords - WebGPU, wgpu4k, Dawn, WGSL, GPUTexture, GPUBuffer, GPURenderPipeline, WASM canvas, canvas resize.
license: Apache-2.0
metadata:
  author: awake
  last-updated: '2026-12-09'
---

# WebGPU Backend Engineering in Awake

Awake's WebGPU backend (`:awake:backend:webgpu`) targets cross-platform GPU execution on Web (WasmJs) and native desktop via `wgpu4k`/Dawn.

Read [docs/architecture/architecture.md](https://github.com/awakekt/awake/blob/main/docs/architecture/architecture.md), [docs/mvp-plan.md](https://github.com/awakekt/awake/blob/main/docs/mvp-plan.md), and [skills/awake-render-pipeline/SKILL.md](../awake-render-pipeline/SKILL.md) first.

## Hardware only

This backend knows pipelines, buffers, textures, samplers and command recording. It must never
know what a skybox or a shadow *is* -- that is content, and content lives in the shared layer or
`samples/<game>/`. `verifyBackendLayering` enforces this on `check`; its scene-import exemption
ledger is empty. Before adding a content-shaped class here, read
`docs/reference/render-extensibility.md`.

## 1. Multiplatform Contract (WASM + Native)

- WebGPU backend uses `wgpu4k` bindings for unified WASM browser and native desktop execution.
- Web targets run on top of HTML5 Canvas (`wasmJs`); desktop targets use native window handles.
- **Rule**: Keep all WebGPU adapter, device, and pipeline initialization code backend-agnostic. Platform-specific surface acquisition stays isolated in platform adapters.

## 2. Canvas Sizing & High-DPI Handling

- In browser environments, the HTML5 canvas CSS size (`clientWidth`/`clientHeight`) differs from its backing buffer size (`width`/`height`).
- Always scale backing buffer dimensions by `window.devicePixelRatio` to maintain crisp rendering on Retina / high-DPI screens.
- Re-configure `GPUCanvasContext` on canvas resize events before beginning a new render pass.

## 3. Shader & Uniform Layout Agreement

- WebGPU and Vulkan backends share common uniform layout definitions in `awake:asset:shaders` (`LitShadowUniformLayout`, `TexturedUniformLayout`).
- **Rule**: Any uniform layout change must be verified against both backends to ensure binding indices and byte alignment match perfectly.
- Shader source, UI and 3D, is authored in `:awake:asset:shader-pack` ASL and emitted as WGSL in
  memory by `aslShaderSet`; no WGSL is generated into the repository. Change the ASL definition,
  then run `./gradlew :awake:asset:shader-pack:desktopTest` and
  `./gradlew :awake:engine:render:parity:desktopTest`. The same WGSL is naga's input for Vulkan,
  keeping the two backends on one shader definition.
- Every resource-path shader declaration must provide its `bindingsByGroup` map explicitly. The
  WebGPU factory rejects missing metadata, and pipeline code must never infer group usage by
  searching WGSL text for `@group(...)`.

## 4. Buffer Upload & Lifetime Management

- Use staging buffers or `queue.writeBuffer` with explicit byte offsets and sizes.
- Ensure all created `GPUTexture` and `GPUBuffer` objects have matching `.destroy()` calls when their owning scene or material is disposed.

## 4.5 What allocates on Kotlin/Wasm and not on the JVM

The browser pays for calls the JVM runs for free, so a JVM allocation probe cannot clear a
per-draw or per-renderer path. Measure in Chromium with the stage heap tests
(`MovingCameraStageHeapBrowserTest`, `PrepareHeapBreakdownBrowserTest`,
`PlanningHeapBreakdownBrowserTest`) and keep these out of per-frame, per-item loops:

| Shape | Cost a call |
|---|---|
| A call with four or more parameters that leaves any argument to its default | about 28 B |
| A lambda converted to a `fun interface`, a `Comparator` included | about 28 B |
| A function-typed parameter that takes or returns a primitive | boxes each value |
| Copying a float array with the standard library's ranged copy | about 84 B |

Pass every argument on a hot path, sort with an inline comparison, declare a primitive `fun
interface` for a writer, and copy with a plain loop. Core's `docs/reference/kotlin-wasm-allocation.md`
holds the measurements.

## 5. Pass Merging, Bind-Group Reuse, Instancing, and `Renderer` Hygiene

- **Direct-present 1× Scene + UI single-pass invariant and `SceneDepth` reuse gating**: Keep
  unscaled 1× Scene + UI frames to `1` render pass whenever no post-pass or active post-opaque
  `SceneDepth` reader requires splitting. When main-pass `SceneDepth` reuse is enabled (making
  single-sample scene depth textures sampleable), split opaque and read-only-depth post-opaque
  passes **only** when an active post-opaque `SceneDepth` consumer runs on that frame — never split
  normal 1× unscaled frames. Guard parity and residency with `RenderScaleParityTest` and
  `WebGpuSceneDepthResidencyTest`.
- **Inline offscreen UI and zero per-frame bind-group/staging allocations**: Record offscreen UI
  passes inline on the frame command encoder without synchronous queue/fence stalls. Cache bind
  groups on `Material.drawBindGroups` (evicting on texture drop, anisotropy change, and destroy)
  and reusable depth/pass bind groups in `GpuBufferPoolManager`; elide redundant `setPipeline`
  calls in `WebGpuUiRunRecorder` (resetting across image passes); discard transient depth and
  resolved MSAA color attachments with `GPUStoreOp.Discard`; share pass-scoped lazy cascade
  uniform uploads with pre-resolved depth pipelines (`DepthPrePassFeature`); and stage UI directly
  from coalesced runs (`WebGpuBackendHotPathTest`).
- **Textured skinned instancing**: Keep `VertexFormat.PositionNormalColorUvSkin` routed across
  color, discard-free `solidOpaque`, `PackShaderSets.SkinnedInstancedTexturedSimpleLit`, and
  opaque/masked caster-depth pipelines (`PackShaderSets.SkinnedInstancedTextured`,
  revision-tracked `SkinnedInstanceBuffer` uploads), verified for cross-backend pixel and
  draw-count parity by `TexturedSkinnedInstancingParityTest`.
- **Detekt LargeClass hygiene on `Renderer.kt`**: Keep
  `awake/backend/webgpu/src/commonMain/kotlin/com/awakekt/awake/webgpu/renderer/Renderer.kt` lean.
  Extract split-pass, depth-reuse, pass-execution, and draw-recording helpers into sibling files
  under `awake/backend/webgpu/src/commonMain/kotlin/com/awakekt/awake/webgpu/renderer/` (matching
  `GpuPassExecutor.kt`, `GpuBufferPoolManager.kt`, `RendererDraw3D.kt`, `RendererDrawUi.kt`,
  `RendererOpaqueDraws.kt`, `RendererMaskTarget.kt`) rather than growing `class Renderer` or
  suppressing LargeClass.

## 6. Backend boundary guard

`verifyBackendLayering` (in
`build-logic/src/main/kotlin/com.awakekt.awake.plugin.backend-layering.gradle.kts`) bans
`RenderDrawCommand`, `SceneLight`, `Lens`, and `EnvironmentUniforms` imports from every
`awake:backend:webgpu` source file. The ledger is intentionally empty. Scene lowering happens
in `render:passes`; WebGPU receives resolved `GpuPassInput` packets and hardware handles.

Any new scene import is a build failure and must be moved above the HAL rather than added to an
exemption.

See `docs/reference/render-hardware-interface.md` § HAL vs Render Graph for the full
vocabulary boundary and `awake-render-pipeline/SKILL.md` §0.5 for the two-layer model.
