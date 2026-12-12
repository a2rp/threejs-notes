# Chapter 030: Post-Processing and EffectComposer

## Goals

Build an ordered post-processing chain for a WebGL renderer, understand what each pass receives, resize the composer, and balance visual effects against performance and color correctness.

## What post-processing does

Normally, Three.js renders the scene directly into the canvas. Post-processing first renders the scene into an off-screen buffer, then applies one or more image effects before displaying the final result. Examples include bloom, blur, color adjustment, glitch, and anti-aliasing.

Each pass consumes an image and may produce a new one. Pass order matters: a blur before bloom is not the same as a blur after bloom. Extra passes also use GPU time and render-target memory, so add an effect only when it improves the design.

## Create an EffectComposer

For the WebGL renderer, `EffectComposer` manages the pass chain. `RenderPass` usually comes first to render the scene, and `OutputPass` is normally last to apply output color-space conversion and tone mapping.

```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));

const bloom = new UnrealBloomPass(
  new THREE.Vector2(viewer.clientWidth, viewer.clientHeight),
  0.7,  // strength
  0.35, // radius
  0.9,  // threshold
);
composer.addPass(bloom);
composer.addPass(new OutputPass());
```

Use `composer.render()` in the animation loop instead of `renderer.render(scene, camera)`:

```js
function animate() {
  composer.render();
}

renderer.setAnimationLoop(animate);
```

The last enabled pass is automatically rendered to the screen. Keep `OutputPass` at the end unless a specialized pipeline intentionally handles output elsewhere. If the final conversion is missing or duplicated, colors can look wrong.

## Pass order and controls

Add passes in the order they should be applied. A typical chain might be:

```text
RenderPass -> BloomPass -> VignettePass -> OutputPass -> screen
```

That is only an example; exact pass classes and requirements vary. Follow each pass's documentation. A bloom effect needs bright areas to exceed its threshold. If everything glows, tune material emission, lights, threshold, and strength rather than adding more passes.

The composer holds render targets and pass resources. Dispose it and any pass-specific resources when the view is permanently removed. Do not create a new composer on every UI render.

## Resize the composer

The composer and its passes must match the drawing size of the canvas. Update them when the viewer resizes:

```js
function resize() {
  const width = viewer.clientWidth;
  const height = viewer.clientHeight;
  if (!width || !height) return;

  renderer.setSize(width, height, false);
  composer.setSize(width, height);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
}
```

Some passes have their own resolution settings. Resize those as documented too. Keep CSS dimensions, renderer pixel ratio, composer dimensions, and camera aspect in agreement.

## Quality, cost, and anti-aliasing

Post-processing can improve an image but adds one or more full-screen operations. High-resolution canvases and large blur kernels can be expensive. Start with one effect, profile the scene, and test on target devices. An anti-aliasing pass may be useful when multisampling is unavailable or unsuitable, but it also costs time.

Do not stack effects just because they are available. Bloom, film grain, blur, and distortion can reduce readability or accessibility when used excessively. Give users a way to reduce motion or disable decorative effects when appropriate.

## WebGL and WebGPU pipelines

The examples above use `EffectComposer` with `WebGLRenderer`. Current Three.js also has a separate post-processing workflow for `WebGPURenderer` using node-based rendering pipelines. Do not mix WebGL passes with a WebGPU pipeline without checking their compatibility. Choose the renderer and post-processing system deliberately for the project.

## Common problems

- **Canvas is blank:** call `composer.render()` rather than bypassing the composer, and check that the final pass is enabled.
- **Colors look wrong:** ensure the output pass and tone-mapping settings are not missing or applied twice.
- **Effects blur after resize:** resize the composer and any pass-specific resolution values.
- **Performance drops:** remove unnecessary passes, lower render resolution, or simplify expensive effects.
- **Bloom has no effect:** check threshold, brightness, tone mapping, and whether the scene has sufficiently bright regions.

## Exercises

1. Which pass usually renders the scene into the composer pipeline?
2. Which pass normally handles final output conversion?
3. What method should replace `renderer.render()` in the main loop when using EffectComposer?
4. Why should the composer be resized with the canvas?

### Answers

1. `RenderPass`.
2. `OutputPass`.
3. `composer.render()`.
4. Its render targets and effects need to match the displayed drawing dimensions; otherwise the result can blur, crop, or use incorrect aspect.

## Challenge: add one restrained effect

Add bloom to a scene with a small emissive object and a dark background. Tune the bloom threshold and strength so the bright object glows without washing out the rest of the scene. Add a UI toggle that disables bloom, and compare performance.

### Example solution outline

Build the composer once with `RenderPass`, `UnrealBloomPass`, and `OutputPass`. Give only the intended object an emissive material. Adjust bloom strength and threshold while viewing the complete scene. Toggle `bloom.enabled` from a semantic button and request a render. Measure frame time with bloom on and off on a target device.

## Key takeaways

- EffectComposer renders through an ordered sequence of passes and render targets.
- Use `RenderPass` first and `OutputPass` last for a typical WebGL pipeline.
- Resize the composer and its passes with the canvas.
- Post-processing has real GPU and memory costs; use effects with purpose.

## References

- [Three.js Manual: Post Processing](https://threejs.org/manual/pages/post-processing.html)
- [Three.js Manual: How to Use Post Processing](https://threejs.org/manual/pages/how-to-use-post-processing.html)
- [Three.js API: EffectComposer](https://threejs.org/docs/pages/EffectComposer.html)
- [Three.js API: OutputPass](https://threejs.org/docs/pages/OutputPass.html)
- [Three.js Manual: WebGPU Post-Processing](https://threejs.org/manual/pages/webgpu-postprocessing.html)
