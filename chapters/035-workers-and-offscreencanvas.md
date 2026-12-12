# Chapter 035: Workers and OffscreenCanvas

## What you will learn

Web Workers run JavaScript away from the page's main thread. `OffscreenCanvas` can let a worker own a canvas and, in supported browsers, create a Three.js WebGL renderer for it. This can keep some scene work from competing directly with clicks, scrolling, and page updates.

Moving rendering to a worker adds setup, messaging, and lifecycle complexity. It does not make a slow GPU faster, and it does not automatically make a scene use less memory. Use it when profiling shows that main-thread work is harming responsiveness and the target browser/device set supports the required APIs.

By the end, you will understand:

- what belongs on the main thread and what can move to a worker;
- how to transfer a canvas and resize it from a `ResizeObserver`;
- how to send small messages and transferable data safely;
- what limitations and failure paths to plan for;
- how to stop and clean up a worker-backed viewer.

## 1. Main thread and worker responsibilities

The main thread owns the document: DOM elements, layout, ordinary UI events, and most accessibility interactions. A worker has no `window` or `document`, so it cannot query elements or attach DOM event listeners. The two contexts communicate with messages.

`OffscreenCanvas` is a canvas-like object that can be transferred to a worker. Once the HTML canvas has been transferred, the main thread must not try to create a rendering context from it. Set up the worker path before calling `getContext()` or constructing another renderer for that canvas.

A practical division is:

- **Main thread:** create the worker, transfer the canvas, observe the container size, handle buttons and accessible controls, and forward small state changes.
- **Worker:** import Three.js modules, create the renderer/scene/camera, update scene state, render frames, and respond to resize or state messages.

The HTML interface should remain usable even if the worker path is unsupported or fails. A simpler main-thread renderer is a reasonable fallback.

## 2. Check support and transfer the canvas

The exact support combination can vary by browser and device. Feature detection is safer than guessing from a browser name. In addition to the API existing, the browser must support creating the WebGL context from an `OffscreenCanvas` for this Three.js WebGL path.

```js
const canvas = document.querySelector("canvas");
const canUseWorkerCanvas =
  typeof Worker !== "undefined" &&
  typeof OffscreenCanvas !== "undefined" &&
  typeof canvas?.transferControlToOffscreen === "function";

if (!canUseWorkerCanvas) {
  // Start your regular main-thread Three.js viewer instead.
  startMainThreadViewer(canvas);
} else {
  startWorkerViewer(canvas);
}
```

With a module-aware bundler such as Vite, create a module worker using a URL relative to the current module. The exact worker URL setup can differ with your build tool; use that tool's documented worker pattern.

```js
function startWorkerViewer(canvas) {
  const worker = new Worker(
    new URL("./scene.worker.js", import.meta.url),
    { type: "module" },
  );

  const rect = canvas.getBoundingClientRect();
  const offscreen = canvas.transferControlToOffscreen();
  worker.postMessage(
    {
      type: "init",
      canvas: offscreen,
      width: rect.width,
      height: rect.height,
      pixelRatio: Math.min(window.devicePixelRatio || 1, 1.5),
    },
    [offscreen],
  );

  return worker;
}
```

The second argument to `postMessage` is the transfer list. Transferable objects such as `OffscreenCanvas` change ownership: the sender should no longer use the transferred object. Do not pass a Three.js `Scene`, `Mesh`, DOM element, or function as a message and expect it to work. Messages should contain cloneable data, such as numbers, strings, arrays, and plain objects. Some large binary data can be transferred efficiently using `ArrayBuffer`.

## 3. Create a renderer inside the worker

The worker receives the offscreen canvas and creates its own renderer. This example shows the structure; use the same Three.js version and module resolution as the rest of your project.

```js
// scene.worker.js
import * as THREE from "three";

let renderer;
let scene;
let camera;
let cube;
let animationId;

self.addEventListener("message", (event) => {
  const message = event.data;

  if (message.type === "init") {
    initialize(message.canvas, message.width, message.height, message.pixelRatio);
  }

  if (message.type === "resize" && renderer) {
    resize(message.width, message.height, message.pixelRatio);
  }

  if (message.type === "set-speed" && cube) {
    cube.userData.speed = message.speed;
  }

  if (message.type === "stop") {
    stopViewer();
  }
});

function initialize(canvas, width, height, pixelRatio = 1) {
  renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
  renderer.setPixelRatio(pixelRatio);
  renderer.setSize(width, height, false);

  scene = new THREE.Scene();
  scene.background = new THREE.Color("#172033");

  camera = new THREE.PerspectiveCamera(55, width / height, 0.1, 100);
  camera.position.z = 4;

  const light = new THREE.HemisphereLight(0xffffff, 0x334466, 2);
  scene.add(light);

  cube = new THREE.Mesh(
    new THREE.BoxGeometry(),
    new THREE.MeshStandardMaterial({ color: "#54a8ff" }),
  );
  cube.userData.speed = 0.7;
  scene.add(cube);

  renderFrame();
}

function resize(width, height, pixelRatio) {
  if (width <= 0 || height <= 0) return;

  renderer.setPixelRatio(pixelRatio);
  renderer.setSize(width, height, false);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
}

function renderFrame() {
  cube.rotation.y += 0.01 * cube.userData.speed;
  renderer.render(scene, camera);
  animationId = self.requestAnimationFrame(renderFrame);
}

function stopViewer() {
  if (animationId !== undefined) self.cancelAnimationFrame(animationId);
  scene?.traverse((object) => {
    if (!object.isMesh) return;
    object.geometry.dispose();
    const materials = Array.isArray(object.material)
      ? object.material
      : [object.material];
    for (const material of materials) material.dispose();
  });
  renderer?.dispose();
  self.close();
}
```

The example uses `self.requestAnimationFrame` in a worker environment that supports it. Feature support and behavior have changed over time, so check your supported browser matrix. If your target lacks worker animation frames, choose an appropriate fallback or keep rendering on the main thread. Do not assume that moving the loop to a worker eliminates GPU scheduling limits.

Some Three.js modules can use browser APIs that are unavailable in workers. Test the actual loaders, controls, post-processing, and addons used by your app. For example, DOM-based controls belong on the main thread; the worker can receive normalized pointer or camera commands instead.

## 4. Keep the canvas size synchronized

The worker does not automatically know the CSS size of its container. Observe the container on the main thread and send its dimensions. Use logical CSS pixels in the message and send a separately capped pixel ratio. The worker then sizes its drawing buffer using the renderer.

```js
function watchCanvasSize(container, worker) {
  const pixelRatioCap = 1.5;

  const observer = new ResizeObserver(([entry]) => {
    const { width, height } = entry.contentRect;
    if (width <= 0 || height <= 0) return;

    worker.postMessage({
      type: "resize",
      width,
      height,
      pixelRatio: Math.min(window.devicePixelRatio || 1, pixelRatioCap),
    });
  });

  observer.observe(container);
  return () => observer.disconnect();
}
```

The initialization example sends its initial dimensions before the worker's first render. Then start the observer so subsequent size changes are synchronized.

Avoid sending redundant resize messages if the dimensions have not changed. Handle a hidden container with zero width or height by postponing the resize until it becomes visible. The renderer and camera aspect should both be updated; changing only the canvas size can stretch the image.

## 5. Use messages for controls and data

The UI stays in the DOM and remains keyboard accessible. When the user changes a setting, send the smallest value needed:

```js
speedInput.addEventListener("input", () => {
  worker.postMessage({
    type: "set-speed",
    speed: Number(speedInput.value),
  });
});
```

Validate messages on both sides. A worker is another program boundary, even when it belongs to the same app. Do not trust arbitrary values: check types, ranges, and message names. Prefer a small protocol with explicit message types rather than passing large snapshots every frame.

For bulk data, send typed arrays with transferable buffers:

```js
const positions = new Float32Array([0, 0, 0, 1, 0, 0, 0, 1, 0]);
worker.postMessage(
  { type: "positions", buffer: positions.buffer },
  [positions.buffer],
);
```

After transfer, the original typed array's buffer is detached in the sender. If the main thread still needs the data, copy it first or use a different data flow. Transfer only data whose ownership can move. `SharedArrayBuffer` is a different mechanism with extra security requirements; do not adopt it just to avoid designing a simple message protocol.

## 6. Errors, fallback, and cleanup

Workers can fail to load because of a bad URL, bundler configuration, syntax error, unsupported API, or runtime exception. Add error handling and a clear fallback path:

```js
worker.addEventListener("error", (event) => {
  console.error("3D worker failed:", event.message);
  worker.terminate();
  showViewerFallback();
});

worker.addEventListener("messageerror", () => {
  console.error("Could not deserialize a worker message.");
});
```

For an application component that unmounts, disconnect its `ResizeObserver`, remove UI listeners, and terminate the worker. A worker can also receive a stop message to dispose its scene first; if termination is immediate, it may not have time to finish asynchronous cleanup. Choose a deliberate shutdown policy.

```js
function destroyWorkerViewer(worker, stopObservingSize, onSpeedChange) {
  stopObservingSize();
  speedInput.removeEventListener("input", onSpeedChange);
  worker.postMessage({ type: "stop" });

  // If graceful shutdown acknowledgment is needed, wait for it before
  // calling terminate(). A timeout can prevent a stuck worker from lingering.
}
```

Do not create duplicate workers whenever a component rerenders. Create one worker per viewer lifecycle, keep its reference, and stop it when that viewer is destroyed. An `OffscreenCanvas` can only be transferred once; create a new HTML canvas for a fresh worker after the previous canvas has been retired.

## Exercises (with answers)

### 1. Where should the button click handler live?

You have a normal HTML button that changes the model color. Should the worker query the DOM for the button?

**Answer:** No. The main thread owns the DOM event handler. It should send a validated color value to the worker, which updates the Three.js material.

### 2. Why did transfer fail?

Your code creates a `WebGLRenderer` from the HTML canvas and then calls `transferControlToOffscreen()`. What is the likely issue?

**Answer:** The canvas already has a rendering context. Transfer it before creating a context or renderer, then create the renderer inside the worker.

### 3. What should be sent on resize?

Should the main thread send the entire DOM container to the worker?

**Answer:** No. Send simple values such as CSS width, CSS height, and a capped pixel ratio. The worker cannot use the main thread's DOM element.

### 4. Does a worker solve GPU overload?

The animation is janky and profiling shows the GPU is saturated by a full-screen shader. Will moving JavaScript to a worker necessarily fix it?

**Answer:** No. A worker can move CPU-side work off the main thread, but the same GPU still renders the same shader. Reduce GPU work or adjust resolution/effects, then measure again.

## Challenge: worker-ready responsive preview

Create a small viewer with an HTML range input for rotation speed. When worker rendering is supported, transfer the canvas and render a rotating object in the worker. Keep the slider and a text label on the main thread. Observe the canvas parent with `ResizeObserver`, send dimension messages, handle worker errors, and provide a main-thread fallback.

**Suggested solution checklist:**

1. Feature-detect `Worker`, `OffscreenCanvas`, and `transferControlToOffscreen` before transferring the canvas.
2. Create exactly one module worker for the viewer lifecycle.
3. Send `init`, `resize`, `set-speed`, and `stop` messages containing only cloneable values and the transferred canvas.
4. Update camera aspect and renderer size together, ignoring zero-sized containers.
5. Remove the observer and event listener and terminate or gracefully stop the worker when the viewer is removed.
6. Test the unsupported path and confirm the page controls still work.

## Key takeaways

- A worker can move supported JavaScript work off the main thread, but it cannot eliminate GPU bottlenecks.
- `OffscreenCanvas` transfer changes ownership; transfer it before creating a context.
- Workers communicate with messages and do not share ordinary DOM objects or Three.js scene instances.
- Keep accessible controls in the DOM and send small validated state messages.
- Resize the renderer and camera from observed container dimensions.
- Test feature support and clean up the worker, observers, and event listeners.

## References

- [Three.js example: OffscreenCanvas in a worker](https://threejs.org/examples/webgl_worker_offscreencanvas.html)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [MDN: OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas)
- [MDN: Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
