---
name: awake-render-vulkan
description: >
  Rules and invariants for Awake's Vulkan rendering backend (`awake:backend:vulkan` and its JNI/C++ bindings).
  Read before touching Vulkan swapchain creation/resizing, GPU resource allocations, command recording,
  JNI bindings generator, or Android Vulkan verification. Trigger keywords - Vulkan, VkSwapchainKHR, VkDevice,
  VkImage, VkBuffer, vkCmdBindPipeline, vkQueueSubmit, VulkanView, Android Vulkan, MoltenVK, JNI bindings.
license: Apache-2.0
metadata:
  author: awake
  last-updated: '2026-12-09'
---

# Vulkan Backend Engineering in Awake

Awake's Vulkan backend (`:awake:backend:vulkan`, `:awake:backend:vulkan:bindings`, and `:awake:backend:vulkan:bindings:android-native`) provides direct, high-performance hardware rendering without large engine runtime overhead.

Read [docs/architecture/architecture.md](https://github.com/awakekt/awake/blob/main/docs/architecture/architecture.md), [docs/mvp-plan.md](https://github.com/awakekt/awake/blob/main/docs/mvp-plan.md), and [skills/awake-render-pipeline/SKILL.md](../awake-render-pipeline/SKILL.md) first.

## Hardware only

This backend knows pipelines, buffers, textures, samplers and command recording. It must never
know what a skybox or a shadow *is* -- that is content, and content lives in the shared layer or
`samples/<game>/`. `verifyBackendLayering` enforces this on `check`; its scene-import exemption
ledger is empty. Before adding a content-shaped class here, read
`docs/reference/render-extensibility.md`.

## 1. Resource Lifetime Symmetry

Every Vulkan creation path must have an explicit, symmetrical destruction path:
- `VkDevice` / `VkInstance` / `VkSwapchainKHR` destruction ordering must match standard Vulkan spec rules.
- Texture and buffer objects must track their memory allocations (`VkDeviceMemory` / VMA allocator) and destroy them symmetrically when unbind/dispose occurs.
- Never rely on JVM finalizers or GC to release GPU handles.
- **Frames in flight own what they read.** Before freeing, reallocating or overwriting anything a
  submitted command buffer reads (a depth target, a sampler, a per-frame uniform block), wait for
  the frames in flight and for submitted offscreen work. An offscreen view submits against the
  current frame slot, so a frame that draws nothing must still await it before writing that slot.
- **The backend releases apart from Core.** A fix in `awake:backend:vulkan` reaches a consumer with
  the next `vulkan-v*` tag, not with the Core version that contains its source. A consumer drops a
  workaround only on that backend version, and a headless test on both versions is the proof.

## 2. JNI Bindings & Generated Code Contract

- `awake:backend:vulkan:bindings` contains ~126 generated files (`models/`, `enums/`) and 6 hand-authored root files (`Vulkan.kt`, `Common.kt`, `Annotations.kt`, `Flags.kt`, `VulkanSurface.kt`, `Version.kt`).
- **Rule**: Never hand-edit files in `models/` or `enums/` or the C++ JNI accessors. Always run the code generator in `:awake:backend:vulkan:generator`.
- Check [`awake/backend/vulkan/README.md`](https://github.com/awakekt/awake/blob/main/awake/backend/vulkan/README.md) before modifying binding layers.

## 3. Swapchain & Surface Resize Behavior

- Window resize sets `SwapchainManager.surfaceResized`. If the surface really changed, the next frame's acquire recreates the swapchain with `Renderer.recreateSwapChain`. An out-of-date acquire or present recreates it too.
- Ensure the backing surface is properly queried for `minImageCount`, `currentExtent`, and supported format/color space before recreating the swapchain.
- Avoid the "backing surface never resized" failure mode by synchronizing surface dimensions with the native window size on each frame boundary.
- For swapchain fundamentals, consult [vulkan-tutorial.com](https://vulkan-tutorial.com/).

## 4. Shader Source

Shader source, UI and 3D, is owned by ASL in `:awake:asset:shader-pack`. Do not hand-write Vulkan
GLSL or SPIR-V for a pack shader. Change the matching ASL definition: `VulkanShaderResolver`
translates its WGSL to SPIR-V with naga at runtime, so there is nothing to regenerate. Check that it
compiles with `packShaderPair("<name>")` in `awake/backend/vulkan`'s desktop tests and that it draws
with `./gradlew :awake:engine:render:parity:desktopTest`. ASL emits WGSL; naga is the sole
WGSL-to-SPIR-V translation step, so Vulkan-specific shader math is an
explicit exception that must be documented at the definition site.

## 5. Pass Merging, Inline Offscreen UI, Instancing, and `Renderer` Hygiene

- **Direct-present 1× Scene + UI single-pass invariant**: Unscaled single-sample frames without
  swapchain post-passes or UI image passes merge Scene and UI into one
  `createScenePresentRenderPass` render pass using lazily built scene-compatible pipelines in
  `UiRenderPipeline` (`VulkanUnscaledSceneUiMergeTest`). When main-pass `SceneDepth` reuse is
  enabled to skip a duplicate `SceneDepth` pre-pass, gate the opaque/post-opaque split strictly on
  an active post-opaque `SceneDepth` consumer executing in that frame: normal 1× unscaled Scene + UI
  frames with no active `SceneDepth` reader must stay at **`1` render pass**
  (`RenderScaleParityTest` and `VulkanUnscaledSceneUiMergeTest` are the regression guards).
- **Inline offscreen UI recording without `vkWaitForFence` stalls**: Queue offscreen UI passes
  (`drawUiToTexture`, blur chains, `compositeUiTargets`) through `RendererOffscreenUiQueue.kt` to
  record inline at the start of the frame command buffer with image barriers, per-size/per-mode
  UBO caches, and deferred transient-target retirement. Keep
  `synchronousOffscreenCommandSubmits == 0L` on steady frames (reserve synchronous flushes for
  explicit `readPixels` readback), locked by `VulkanInlineOffscreenUiTest`.
- **Zero per-frame descriptor and staging allocations**: Reuse pass-scoped lazy cascade uniform
  slots and writers (`DepthPrePassFeature`, `DepthOnlyPipeline.writeCascade`), bind pre-resolved
  depth pipelines, use indexed `matchesLastWritten` checks on `Material` and `FrameUniformBuffers`,
  and stage UI directly from coalesced runs (`VulkanBackendHotPathTest`).
- **Textured skinned instancing**: Keep `VertexFormat.PositionNormalColorUvSkin` routed through
  color, discard-free `solidOpaque`, `PackShaderSets.SkinnedInstancedTexturedSimpleLit`, and
  opaque/masked caster-depth pipelines (`PackShaderSets.SkinnedInstancedTextured`,
  `SkinnedInstanceBuffer`, `@group(3)` joint-palette and per-instance tint storage buffers),
  verified by `SkinnedInstancedTexturedSpirvTest` and `TexturedSkinnedInstancingParityTest`.
- **Detekt LargeClass hygiene on `Renderer.kt`**:
  `awake/backend/vulkan/src/commonMain/kotlin/com/awakekt/awake/vulkan/renderer/Renderer.kt` sits
  near Detekt's class-size ceiling. Never grow `class Renderer` with split-pass state, depth-reuse
  logic, or pass-recording helpers — extract cohesive state holders and `internal fun Renderer.*`
  extension helpers into sibling files under
  `awake/backend/vulkan/src/commonMain/kotlin/com/awakekt/awake/vulkan/renderer/` (matching
  `RendererCommandRecording.kt`, `RendererOffscreenUiQueue.kt`, `RendererDraw3D.kt`,
  `RendererDrawUi.kt`, `RendererMaskTarget.kt`) instead of suppressing LargeClass.

## 6. Verification & Regression Gate

- **Synchronization validation and a real surface**: `desktopSyncValidationTest` runs the layer's
  synchronization checks headlessly, and `desktopWindowedTest` presents through a window with frames
  in flight. A change to present, to a render pass dependency or to a resource's lifetime runs both.
- **Pass-count, inline-UI, and hot-path regression gates**: Run `RenderScaleParityTest`,
  `VulkanUnscaledSceneUiMergeTest`, `VulkanInlineOffscreenUiTest`, `VulkanBackendHotPathTest`,
  `RendererSceneDepthResidencyTest`, and `TexturedSkinnedInstancingParityTest` when touching pass
  merging, offscreen UI, `SceneDepth` reuse, descriptors, or skinned instancing.
- **Android Vulkan is the primary regression gate**: Android device testing catches alignment, memory qualification, and synchronization bugs that desktop drivers may silently tolerate.
- **Headless Pixel Baselines**: When touching shader pipelines or draw submissions, run headless pixel-baseline tests (`PixelBaseline.kt`) to verify frame output determinism.
- **Frame-Timing Harness**: When modifying command buffer recording or state transitions, check frame timing with `RendererHeadlessFrameTimingTest`. It records spans with `FrameSpans` and prints them with `formatTimingBaseline`, both in `awake:engine:render:testing`. It is diagnostic only: it asserts no time limit.

## 7. Backend boundary guard

`verifyBackendLayering` (in
`build-logic/src/main/kotlin/com.awakekt.awake.plugin.backend-layering.gradle.kts`) bans
`RenderDrawCommand`, `SceneLight`, `Lens`, and `EnvironmentUniforms` imports from every
`awake:backend:vulkan` source file. The ledger is intentionally empty. Scene lowering happens
in `render:passes`; Vulkan receives resolved `GpuPassInput` packets and hardware handles.

Any new scene import is a build failure and must be moved above the HAL rather than added to an
exemption.

See `docs/reference/render-hardware-interface.md` § HAL vs Render Graph for the full
vocabulary boundary and `awake-render-pipeline/SKILL.md` §0.5 for the two-layer model.
