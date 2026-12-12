# Chapter 027: Rendering on Demand and Multiple Scenes

## Goals

Avoid a permanent animation loop for static views, schedule one render after changes, and understand how one renderer can draw several camera views into different canvas regions.

## Continuous rendering is not always needed

Games and animated art need frames continuously. A product catalog, diagram, or editor may be static until the user changes a setting. Rendering constantly when nothing changes wastes CPU and GPU work, especially on laptops and phones.

In a render-on-demand design, events request a frame. A small scheduler coalesces many requests into one animation-frame callback:

```js
let renderPending = false;

function requestRender() {
  if (renderPending) return;
  renderPending = true;

  requestAnimationFrame(() => {
    renderPending = false;
    renderer.render(scene, camera);
  });
}

requestRender(); // initial picture
```

Call `requestRender()` after a camera move, object change, resize, texture load, or UI setting change. The guard prevents multiple synchronous events from scheduling a long queue of redundant frames.

## Connect controls and resize events

Orbit controls emit a `change` event when the camera changes. A resize should update the renderer and projection, then request a frame.

```js
controls.addEventListener('change', requestRender);

const observer = new ResizeObserver(() => {
  resizeRenderer();
  requestRender();
});
observer.observe(viewer);
```

If `controls.enableDamping` is enabled, the camera continues moving after input stops. A single render on the event may show only the first part of that motion. Either render continuously while damping settles or disable damping for a strictly event-driven scene. Animated objects likewise require repeated frames.

## Render after asynchronous changes

After loading a texture or model, update the scene and request a render. Otherwise the asset may arrive after the last frame and remain invisible until another event occurs.

```js
const model = await loader.loadAsync('/models/item.glb');
scene.add(model.scene);
requestRender();
```

Keep the render scheduler in one place so event handlers do not call `renderer.render` with inconsistent state.

## One renderer, multiple viewports

You can use one WebGL renderer and one canvas for several scene views. Enable scissor testing, then set a viewport and scissor rectangle for each region before rendering that view's camera. The scissor limits drawing so one view does not overwrite another.

Conceptually, for each visible panel:

1. Measure the panel rectangle relative to the canvas.
2. Set the camera aspect ratio for that panel and update its projection.
3. Convert the panel rectangle into the renderer's drawing coordinates.
4. Set both `renderer.setViewport(...)` and `renderer.setScissor(...)`.
5. Render the scene with that panel's camera.

```js
renderer.setScissorTest(true);

for (const view of views) {
  const rect = getViewRectInCanvasPixels(view.element, canvas);
  if (rect.width <= 0 || rect.height <= 0) continue;

  view.camera.aspect = rect.width / rect.height;
  view.camera.updateProjectionMatrix();
  renderer.setViewport(rect.x, rect.y, rect.width, rect.height);
  renderer.setScissor(rect.x, rect.y, rect.width, rect.height);
  renderer.render(scene, view.camera);
}

renderer.setScissorTest(false);
```

`getViewRectInCanvasPixels` is intentionally a placeholder: converting DOM rectangles to WebGL viewport coordinates must account for the canvas rectangle, device-pixel ratio, and the renderer's coordinate origin. The Three.js multiple-scenes manual example demonstrates the complete calculation. Test scrolling, resizing, and high-density displays before relying on a custom implementation.

Using multiple canvases may be simpler when views have independent lifecycles, but each WebGL context has resource costs and browser limits. A single canvas with scissor regions can share resources while adding layout and coordinate complexity.

## Avoid rendering hidden or zero-size views

If a panel is hidden, its dimensions may be zero. Skip it, and avoid dividing by zero when computing camera aspect. When a hidden view becomes visible, resize it and request a frame.

```js
if (width > 0 && height > 0) {
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
  requestRender();
}
```

## Cleanup and lifecycle

Disconnect observers and remove event listeners when the view is disposed. A pending animation-frame callback can also run after a component is removed; keep a disposed flag or cancel the frame when appropriate.

```js
let disposed = false;
let frameId = 0;

function requestRender() {
  if (disposed || frameId) return;
  frameId = requestAnimationFrame(() => {
    frameId = 0;
    if (!disposed) renderer.render(scene, camera);
  });
}

function disposeView() {
  disposed = true;
  cancelAnimationFrame(frameId);
  observer.disconnect();
  controls.removeEventListener('change', requestRender);
  controls.dispose();
}
```

## Exercises

1. What does the `renderPending` flag prevent?
2. Why does render-on-demand need an explicit request after a model loads?
3. What does scissor testing protect when drawing multiple views?
4. Why might a damped control still need more than one frame after the user stops dragging?

### Answers

1. It prevents several events in one frame from scheduling redundant render callbacks.
2. The previous frame may have been rendered before the asset arrived, and no new event may otherwise trigger another frame.
3. It restricts drawing to the current view's rectangle so that view does not overwrite other canvas regions.
4. Damping keeps moving the camera gradually after input ends, so additional updates and renders are needed until motion settles.

## Challenge: build a two-view inspector

Create a page with a perspective view and a top-down view of the same scene. Use one canvas and one renderer with scissor rectangles. Update each camera aspect from its panel, skip hidden panels, and render again when a control or resize changes the view.

### Example solution outline

Create two camera objects and two DOM panels positioned over one canvas. Measure each panel relative to the canvas, convert its rectangle to renderer coordinates, set viewport and scissor, then render the shared scene with the associated camera. Use the official multiple-scenes example as a reference for coordinate conversion and request a new render after each camera or layout change.

## Key takeaways

- Static scenes can render in response to changes rather than continuously.
- Coalesce render requests and request frames after asynchronous assets arrive.
- Damping and animation require repeated updates until movement ends.
- Multiple views can share one canvas via viewport and scissor regions, but coordinate conversion must be tested carefully.

## References

- [Three.js Manual: Rendering on Demand](https://threejs.org/manual/pages/rendering-on-demand.html)
- [Three.js Manual: Multiple Scenes](https://threejs.org/manual/pages/multiple-scenes.html)
- [Three.js API: WebGLRenderer.setScissor](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setScissor)
- [Three.js API: WebGLRenderer.setViewport](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setViewport)
