# Chapter 034: Performance, Profiling, and Disposal

## What you will learn

In this chapter, you will learn to find the real source of a slow Three.js scene, make targeted improvements, and release GPU resources when a scene is no longer needed. The key habit is simple: measure first, change one thing, and measure again. A technique that helps one scene may make another scene slower or harder to maintain.

By the end, you should be able to:

- distinguish a frame-rate symptom from its CPU, GPU, or loading cause;
- use browser tools and `renderer.info` as clues rather than treating them as perfect measurements;
- reduce avoidable work through reuse, instancing, simpler materials, and sensible pixel ratios;
- dispose geometry, materials, textures, render targets, controls, and listeners according to ownership;
- avoid common memory leaks when a scene or model is replaced.

## 1. Understand what “slow” means

A real-time scene usually tries to produce a new frame about 60 times per second. That gives the application roughly 16.7 milliseconds for all work in a frame. At 30 frames per second, the budget is about 33.3 milliseconds. The browser must also run JavaScript, respond to input, lay out the page, and draw other content, so the whole budget is not yours.

Two broad limits are useful to recognize:

- **CPU-bound:** JavaScript, scene traversal, animation updates, event handling, or draw-call submission takes too long.
- **GPU-bound:** the graphics processor takes too long to shade pixels, process geometry, blend transparent objects, or run post-processing.

Loading can be a third, separate problem. A large model might take a long time to download, decode, and upload even if its later frames render quickly. Do not try to fix a loading delay by reducing draw calls unless measurement shows draw calls are also a problem.

Average FPS can hide short pauses. A page that usually reaches 60 FPS but freezes for half a second while swapping models still feels unresponsive. Look for frame-time spikes, input delay, and slow startup as well as average frame rate.

## 2. Measure before changing the scene

Start with a repeatable test: use the same browser, device, window size, camera position, and interaction. In browser developer tools, record a Performance profile while the slow action happens. The profile can reveal long JavaScript tasks, frequent garbage collection, layout work, and time spent around rendering. GPU profiling varies by browser and hardware; use the available browser tools and test on the devices your audience actually has.

Three.js exposes a small set of renderer statistics:

```js
function reportRendererStats(renderer) {
  const { calls, triangles, points, lines } = renderer.info.render;
  const { geometries, textures } = renderer.info.memory;

  console.table({
    drawCalls: calls,
    triangles,
    points,
    lines,
    geometries,
    textures,
  });
}

reportRendererStats(renderer);
```

These counts help answer questions such as “Did my change reduce draw calls?” or “Are geometry and texture counts growing each time I reopen this view?” They are not exact GPU-byte totals, and they do not tell you directly how much time the GPU spent on a frame. Some render pipelines use multiple passes, so interpret the values in the context of how your renderer is configured. Compare before and after under the same conditions.

For a simple live frame-time display, record the time between animation frames:

```js
let previousTime;
let frameTimeMs = 0;

function animate(time) {
  if (previousTime !== undefined) {
    frameTimeMs = time - previousTime;
  }
  previousTime = time;

  // Update scene objects and render here.
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

This measures the interval between callbacks, not a clean GPU-only duration. A large value is a useful clue, not a diagnosis. If the callback is delayed, the cause might be JavaScript, browser scheduling, or a busy device. Avoid adding permanent logging to every production frame; frequent logging itself can affect performance.

## 3. Reduce repeated work

### Reuse geometry and materials

When many objects share shape and appearance, reuse those resources. Creating a new geometry and material for every identical object increases memory use and setup work.

```js
const geometry = new THREE.SphereGeometry(0.25, 16, 12);
const material = new THREE.MeshStandardMaterial({ color: "orange" });

for (let index = 0; index < 20; index += 1) {
  const sphere = new THREE.Mesh(geometry, material);
  sphere.position.x = index * 0.7;
  scene.add(sphere);
}
```

Each mesh is still a separate object and generally a separate draw call. For many copies of the same geometry and material, `InstancedMesh` can reduce draw-call overhead; Chapter 033 covers that pattern. Sharing is safe only while all users can share the same appearance and lifecycle. If one object needs a unique material change, clone the material deliberately.

### Match detail to the scene

Use fewer segments for small or distant shapes. Use simpler materials and fewer expensive effects where the camera cannot reveal the difference. Consider level of detail for models that appear at a wide range of distances, and avoid updating objects that have not changed. Frustum culling can skip objects outside the camera view, but do not disable it without a measured reason.

### Control pixel cost

High-resolution displays can ask the renderer to shade many more pixels. Cap the device pixel ratio when appropriate, then test the visual result:

```js
const maxPixelRatio = 1.5;
renderer.setPixelRatio(Math.min(window.devicePixelRatio, maxPixelRatio));
renderer.setSize(container.clientWidth, container.clientHeight);
```

This can help GPU-bound scenes, particularly on dense screens. It does not reduce JavaScript work or polygon count, and it makes edges less crisp than full device resolution. Choose a cap based on testing, not by assuming one value is right for every device.

Texture dimensions and shader complexity also matter. Use appropriately sized images, avoid loading several large maps when a smaller map is sufficient, and check whether transparency or post-processing is essential. Texture file size on the network is not the same as decoded memory use: a compressed image is expanded for rendering.

## 4. Dispose of resources you own

JavaScript garbage collection cannot infer when a GPU resource should be released. Removing an object from a scene is not the same as disposing of its geometry, material, or texture. When a resource is permanently no longer used, call its `dispose()` method.

```js
scene.remove(mesh);
mesh.geometry.dispose();
mesh.material.map?.dispose(); // only if this code owns the texture
mesh.material.dispose();
```

Ownership matters. A texture may be shared by several materials, and a material may be shared by several meshes. Disposing a shared resource while another object still uses it can make that object stop rendering correctly. Conversely, never disposing resources that are repeatedly created can cause resource counts and memory use to grow over time.

For a small scene where this code owns every listed resource, keep references together and clean them up explicitly:

```js
const owned = {
  geometry: new THREE.BoxGeometry(1, 1, 1),
  texture: new THREE.TextureLoader().load("/textures/wood.jpg"),
  material: null,
  mesh: null,
};

owned.material = new THREE.MeshStandardMaterial({ map: owned.texture });
owned.mesh = new THREE.Mesh(owned.geometry, owned.material);
scene.add(owned.mesh);

function destroyOwnedBox() {
  scene.remove(owned.mesh);
  owned.geometry.dispose();
  owned.material.dispose();
  owned.texture.dispose();
}
```

The texture is disposed separately because disposing a material does not mean that every texture assigned to it is automatically disposed. If `owned.texture` is shared elsewhere, move its cleanup to the owner that knows when the final user is finished.

Other lifecycle work may include:

```js
function stopViewer() {
  cancelAnimationFrame(animationFrameId);
  resizeObserver.disconnect();
  controls.dispose();
  mixer.stopAllAction();

  // Dispose only geometries, materials, textures, and render targets
  // that this viewer owns and will not use again.
  renderer.dispose(); // only when the entire renderer is being retired
}
```

Also remove event listeners you registered, stop timers, and release post-processing render targets when their owning pipeline is destroyed. Do not dispose a renderer just because one model was removed if the renderer continues to serve the rest of the application.

For larger applications, keep an explicit resource registry or use a resource-tracking helper modeled on the official cleanup guide. The registry should track ownership, support shared resources, and make cleanup idempotent. A naive tracker that disposes every encountered object can break resources that are shared or still in use.

## 5. A practical investigation loop

When performance is poor, use a small loop:

1. Reproduce the problem on a known device and record the scene size, viewport, and interaction.
2. Capture a browser performance profile and check renderer counters.
3. Form one hypothesis, such as “the scene has too many separate draw calls” or “the large pixel ratio is expensive.”
4. Make one targeted change.
5. Repeat the same measurement and compare both performance and visual quality.
6. Keep the change only if it helps the real use case and does not create a correctness or maintenance problem.

Do not optimize solely for a counter. A lower triangle count may not help if the bottleneck is texture bandwidth or JavaScript. A lower draw-call count may not help if a scene has only a few calls but expensive full-screen effects.

## Exercises (with answers)

### 1. Which side is likely limiting the frame?

A scene contains many animated JavaScript objects. A Performance profile shows long tasks in the animation update, while the GPU is mostly idle. Is the first suspect CPU or GPU?

**Answer:** CPU. Start by checking update loops, allocations, and unnecessary object work. Confirm with another profile after making a targeted change.

### 2. Is removing enough?

You call `scene.remove(model)` and then load a new model every time a panel opens. Renderer geometry and texture counts keep increasing. What should you investigate?

**Answer:** The old model's owned geometry, materials, and textures may still have GPU resources. Remove the model, then dispose each resource that will never be reused. Check for shared resources before disposing them.

### 3. What does a draw-call count tell you?

`renderer.info.render.calls` drops from 400 to 80 after converting repeated copies to instances, but the page still stutters. Is the problem solved?

**Answer:** Not necessarily. The count shows fewer calls, but stuttering might come from GPU fill cost, loading, JavaScript work, or another bottleneck. Measure frame behavior and inspect the profile again.

### 4. Is disposing a material enough for its texture?

You call `material.dispose()` after removing a mesh. May you assume every texture used by that material was also disposed?

**Answer:** No. Keep texture ownership explicit and dispose the texture itself once no live material or other user needs it.

## Challenge: inspect and retire a replaceable model

Create a button that removes a model group and loads a replacement. Add a small diagnostics panel that samples `renderer.info.render.calls`, `triangles`, `renderer.info.memory.geometries`, and `textures`. Run the replacement action at least ten times.

**Suggested solution approach:** Store references to the loaded model's owned resources when it is created. On replacement, remove its root from the scene, stop any animation mixer actions for that model, dispose its owned geometries, materials, and textures, and clear the references. Do not dispose the shared renderer or resources owned by another part of the page. Observe whether resource counters stabilize after repeated replacements. A stable count is useful evidence, though it is not a guarantee of exact GPU memory usage.

## Key takeaways

- Profile representative interactions before optimizing.
- FPS and `renderer.info` values are clues; neither identifies every bottleneck on its own.
- Reuse compatible resources, reduce work visible to the user, and test pixel ratio choices.
- Removing an object does not automatically dispose its GPU resources.
- Dispose resources according to explicit ownership, especially when textures or materials are shared.
- Retire listeners, controls, animation loops, render targets, and renderer instances when their owning viewer ends.

## References

- [Three.js Manual: Cleanup](https://threejs.org/manual/pages/cleanup.html)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [Three.js API: BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html)
- [Three.js API: Material](https://threejs.org/docs/pages/Material.html)
