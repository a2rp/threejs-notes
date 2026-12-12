# Chapter 007: WebGLRenderer, Canvas, and Resizing

## Goals

Understand the renderer's role, separate CSS size from drawing-buffer resolution, and keep the camera projection correct when the canvas changes size. You will also learn why a high device-pixel ratio can make a scene unexpectedly expensive.

## Renderer and canvas

`WebGLRenderer` manages the WebGL drawing context and renders a scene through a camera. By default, it creates a `<canvas>` element that you can place in the page. You can also pass an existing canvas, which is useful when your HTML layout already controls where the 3D view belongs.

```html
<main class="viewer">
  <canvas id="scene-canvas" aria-label="Interactive 3D scene"></canvas>
</main>
```

```js
const canvas = document.querySelector('#scene-canvas');
if (!(canvas instanceof HTMLCanvasElement)) {
  throw new Error('The scene canvas was not found.');
}

const renderer = new THREE.WebGLRenderer({
  canvas,
  antialias: true,
});
```

The browser's canvas has a CSS display size and an internal drawing-buffer size. CSS controls how many screen pixels the element occupies. The drawing buffer controls how many pixels the renderer calculates. These are related, but they are not the same value.

## CSS pixels and device pixels

If a canvas is 800 CSS pixels wide on a screen with `devicePixelRatio === 2`, a full-resolution drawing buffer could be 1600 pixels wide. This can look sharper, but it processes four times as many pixels as an 800-by-600 buffer. A large canvas at a high device-pixel ratio can use substantial GPU time and memory.

Give the canvas a clear layout size with CSS:

```css
.viewer {
  width: min(100%, 900px);
  height: min(70vh, 600px);
  margin-inline: auto;
}

.viewer canvas {
  display: block;
  width: 100%;
  height: 100%;
}
```

Then set the renderer's internal dimensions from the element's actual display size. The third `false` argument tells `setSize` not to overwrite the CSS size.

```js
function resizeRenderer() {
  const rect = canvas.getBoundingClientRect();
  const width = Math.floor(rect.width);
  const height = Math.floor(rect.height);

  if (width === 0 || height === 0) return;

  const pixelRatio = Math.min(window.devicePixelRatio || 1, 2);
  renderer.setPixelRatio(pixelRatio);
  renderer.setSize(width, height, false);

  camera.aspect = width / height;
  camera.updateProjectionMatrix();
}
```

Call `resizeRenderer()` after creating the renderer and camera, and whenever the viewer's size changes. A limit of 2 is a practical starting point, not a universal rule; profile on the devices your users have. For very large or GPU-heavy scenes, a lower cap may be appropriate.

## Observe the container, not only the window

The canvas can resize without the browser window resizing—for example, a sidebar opens or a responsive grid changes columns. `ResizeObserver` watches the viewer element directly.

```js
const resizeObserver = new ResizeObserver(resizeRenderer);
resizeObserver.observe(canvas.parentElement);
resizeRenderer();

window.addEventListener('pagehide', () => {
  resizeObserver.disconnect();
});
```

If your application removes the viewer before the page closes, disconnect the observer during that component's cleanup. Avoid installing duplicate observers after every UI update.

## Resize camera projections too

Changing the renderer dimensions alone does not update a perspective camera. Its aspect ratio is stored in the projection matrix. After the canvas dimensions change, assign `camera.aspect = width / height` and call `camera.updateProjectionMatrix()`.

For an orthographic camera, adjust the left and right bounds to preserve the desired vertical span:

```js
const viewHeight = 8;

function updateOrthographicCamera(width, height) {
  const aspect = width / height;
  camera.left = -(viewHeight * aspect) / 2;
  camera.right = (viewHeight * aspect) / 2;
  camera.top = viewHeight / 2;
  camera.bottom = -viewHeight / 2;
  camera.updateProjectionMatrix();
}
```

If you want a fixed horizontal span instead, compute top/bottom from the aspect ratio. Choose the rule that matches the layout rather than stretching the scene.

## Render only when needed

Some scenes animate continuously, so they redraw every frame. A static diagram may only need to redraw after a camera, object, or canvas change. In a render-on-demand design, call the render function after resizing. Chapter 027 explains this pattern in more detail.

```js
function draw() {
  renderer.render(scene, camera);
}

function handleResize() {
  resizeRenderer();
  draw();
}
```

## Common renderer pitfalls

- **Blurry output:** drawing buffer may be too small for the CSS size or device pixel ratio.
- **Slow rendering:** a very high pixel ratio multiplies pixel work; cap it and measure.
- **Stretched image:** update the camera projection when the container's aspect changes.
- **Canvas unexpectedly changes layout:** use `renderer.setSize(width, height, false)` and define the CSS size yourself.
- **Canvas is blank:** check WebGL support, console errors, scene setup, and nonzero canvas dimensions.
- **Setting `preserveDrawingBuffer: true` as a default:** this can cost performance; only enable it for a specific workflow that needs it, and prefer a deliberate screenshot approach when possible.

## Exercises

1. What is the difference between CSS canvas size and drawing-buffer size?
2. Why might you cap `devicePixelRatio` at 2?
3. What two camera operations should follow an aspect-ratio change for a perspective camera?
4. Why is `ResizeObserver` more reliable than listening only for `window.resize`?

### Answers

1. CSS size is the layout size in CSS pixels; drawing-buffer size is the number of pixels the renderer calculates internally.
2. Very high pixel ratios can multiply pixel work and memory use, making rendering slower without a worthwhile visible improvement on every device.
3. Assign the new `camera.aspect` and call `camera.updateProjectionMatrix()`.
4. A container can resize due to layout changes even when the browser window does not, and `ResizeObserver` detects that element-level change.

## Challenge: make a responsive viewer

Place the canvas inside a panel that changes width when a sidebar opens. Use `ResizeObserver` to update the renderer and camera. Test portrait and landscape browser sizes and verify that the object stays proportioned rather than stretched.

### Example solution outline

Read the canvas container's bounding rectangle, ignore zero-sized states, set the renderer size without changing CSS, update the camera aspect and projection matrix, then render. Use a capped pixel ratio and test performance at the maximum supported panel size.

## Key takeaways

- The renderer draws into a canvas, but CSS and drawing-buffer sizes are separate.
- Match the camera projection to the canvas aspect ratio after a resize.
- High pixel ratios improve sharpness at a cost; measure and cap them deliberately.
- Observe the canvas container when responsive layout changes can resize it.

## References

- [Three.js API: WebGLRenderer](https://threejs.org/docs/#api/en/renderers/WebGLRenderer)
- [Three.js Manual: Responsive Design](https://threejs.org/manual/pages/responsive.html)
- [MDN: ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)
