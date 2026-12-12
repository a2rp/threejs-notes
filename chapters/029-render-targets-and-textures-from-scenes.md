# Chapter 029: Render Targets and Textures from Scenes

## Goals

Render a scene into a texture, use that texture in another material, restore the renderer's previous target safely, and understand the feedback-loop and memory costs of render targets.

## What is a render target?

A render target is an off-screen color texture (and often a depth buffer) that the renderer can draw into instead of the visible canvas. The resulting texture can be sampled by a material or used in another rendering pass.

Render targets are useful for mirrors, portals, minimaps, monitor screens, post-processing, and capturing a scene from another camera. They are not free screenshots: they require memory and additional rendering work.

## Create and render to a target

```js
const target = new THREE.WebGLRenderTarget(512, 512, {
  depthBuffer: true,
});

function renderCapture() {
  const previousTarget = renderer.getRenderTarget();

  try {
    renderer.setRenderTarget(target);
    renderer.clear();
    renderer.render(captureScene, captureCamera);
  } finally {
    renderer.setRenderTarget(previousTarget);
  }
}
```

The `try/finally` restores the target even if rendering throws. If the target is left active accidentally, the main scene may keep rendering off-screen and the visible canvas can appear blank.

## Use the target texture

The render target exposes a texture. Assign it to a material in the main scene:

```js
const monitorMaterial = new THREE.MeshBasicMaterial({ map: target.texture });
const monitor = new THREE.Mesh(new THREE.PlaneGeometry(2, 1.2), monitorMaterial);
scene.add(monitor);

function renderFrame() {
  renderCapture();
  renderer.render(scene, camera);
}
```

Render the capture before rendering the main scene so the monitor displays the current capture. A `MeshBasicMaterial` shows the captured color without adding scene lighting to the image. Use a different material only if you intentionally want the screen to respond to lights.

## Prevent recursive feedback

If the capture scene includes the monitor that displays the target texture, the target can end up showing itself recursively. For a simple mirror or monitor, hide the display surface during the capture and restore its prior state:

```js
function renderCapture() {
  const wasVisible = monitor.visible;
  const previousTarget = renderer.getRenderTarget();

  try {
    monitor.visible = false;
    renderer.setRenderTarget(target);
    renderer.clear();
    renderer.render(scene, captureCamera);
  } finally {
    renderer.setRenderTarget(previousTarget);
    monitor.visible = wasVisible;
  }
}
```

More advanced mirrors need a reflected camera and clipping plane. A portal may need to transform the camera into another coordinate frame. Those are specialized problems; start with a separate capture scene to learn the render-target lifecycle.

## Size and quality

Render targets are sized in pixels. Higher resolution may make a monitor or reflection sharper, but increases memory and render cost. If the target appears on a small screen region, a huge render target may be wasteful. Resize it when the view needs a different quality level, then update any camera aspect used for the capture.

```js
function resizeTarget(width, height) {
  target.setSize(width, height);
  captureCamera.aspect = width / height;
  captureCamera.updateProjectionMatrix();
}
```

Choose target dimensions deliberately. If using device pixel ratio, account for the render target's actual pixel dimensions, not only CSS size.

## Restore renderer state

The renderer has global state such as the active render target, viewport, scissor, clear color, and XR settings. A rendering pass should save and restore any state it changes. Keeping each pass small and explicit makes bugs easier to find.

Avoid sampling a texture while rendering into that same texture in a way that creates a feedback loop. Use ping-pong targets—one target for reading and another for writing—when an effect needs the previous frame as input.

## Cleanup

When a target is no longer used, call `target.dispose()`. Dispose of materials and geometry that belonged only to the target display separately. A render target can own multiple GPU attachments, so leaving old targets around after replacing them can consume substantial memory.

```js
target.dispose();
monitor.geometry.dispose();
monitor.material.dispose();
```

Only dispose shared resources after all users release them.

## Exercises

1. Where does a render target store its rendered color?
2. Why should code restore the previous render target in a `finally` block?
3. What can happen if the target texture is displayed inside the scene being captured?
4. What is one cost of increasing render-target resolution?

### Answers

1. In `target.texture`.
2. Otherwise later rendering may keep targeting the off-screen buffer, even if an error occurs.
3. It can create recursive feedback, where the monitor shows an image containing itself.
4. More memory and rendering work.

## Challenge: build a security-camera monitor

Render a second camera's view into a render target and display it on a plane in the main scene. Update the capture at a lower rate than the main camera, handle resize, and dispose of the target when the viewer closes.

### Example solution outline

Create a secondary camera and target, render that camera into the target before the main scene, then use `target.texture` as the monitor material's map. Keep the monitor hidden during capture if both views include it. Update the capture camera aspect and target dimensions when the panel size changes. Render the capture less often if profiling shows it is expensive, then call `target.dispose()` at teardown.

## Key takeaways

- Render targets capture a scene or pass into a texture that can be reused elsewhere.
- Save and restore renderer state around off-screen rendering.
- Avoid recursive feedback and same-texture read/write loops.
- Target resolution costs memory and render time; dispose unused targets.

## References

- [Three.js API: WebGLRenderTarget](https://threejs.org/docs/#api/en/renderers/WebGLRenderTarget)
- [Three.js API: WebGLRenderer.setRenderTarget](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setRenderTarget)
- [Three.js Manual: Render Targets](https://threejs.org/manual/pages/rendertargets.html)
