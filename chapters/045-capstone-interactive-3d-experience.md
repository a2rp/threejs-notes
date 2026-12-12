# Chapter 045: Capstone — Interactive 3D Experience

## Project goal

Build a small, responsive product configurator for a desk lamp. The project combines scene setup, materials, lighting, camera controls, pointer selection, HTML controls, accessibility, resizing, performance, and cleanup. It uses primitive geometry so you can complete the project without first finding an external model.

The finished page should let a user:

- inspect the lamp in a 3D canvas;
- select a finish using labeled buttons;
- rotate the view using pointer input and HTML buttons;
- pause an optional slow rotation;
- reset the camera and object;
- receive useful loading/error/status text;
- use the page at a narrow width and with reduced motion enabled.

The project is not meant to be a production commerce system. It is a focused learning project that demonstrates how to connect a 3D scene to a usable web interface.

## 1. Plan the page and project structure

One workable structure is:

```text
src/
  main.js
  lamp-viewer.js
  styles.css
index.html
```

Install Three.js in a module-based project and run it through a development server. The root page can contain semantic controls and one viewer container:

```html
<main class="product-page">
  <section aria-labelledby="product-title">
    <h1 id="product-title">Adjustable desk lamp</h1>
    <p>Rotate the model or use the controls to explore the lamp.</p>

    <div id="viewer" class="viewer" aria-describedby="viewer-description">
      <canvas id="lamp-canvas" aria-label="3D view of an adjustable desk lamp"></canvas>
    </div>
    <p id="viewer-description">The lamp has a round base, an angled arm, and a cone-shaped shade.</p>
    <p id="viewer-status" role="status" aria-live="polite">Preparing preview…</p>

    <fieldset>
      <legend>Finish</legend>
      <button type="button" data-color="#bd7b45" aria-pressed="true">Copper</button>
      <button type="button" data-color="#d9dce2" aria-pressed="false">Silver</button>
      <button type="button" data-color="#20242b" aria-pressed="false">Graphite</button>
    </fieldset>

    <div class="viewer-controls" aria-label="View controls">
      <button type="button" id="rotate-left">Rotate left</button>
      <button type="button" id="rotate-right">Rotate right</button>
      <button type="button" id="reset-view">Reset view</button>
      <button type="button" id="toggle-spin">Start slow rotation</button>
    </div>
  </section>
</main>
```

Each action is a real button with a clear label. The 3D view is illustrative; the short description still communicates the product's main form.

## 2. Style the viewer responsively

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  font: 1rem/1.5 system-ui, sans-serif;
  color: #18202b;
  background: #f3f5f8;
}

.product-page { max-width: 70rem; margin: 0 auto; padding: 1.25rem; }
.viewer {
  width: 100%;
  min-height: 20rem;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 1rem;
  background: #dce7f0;
}
.viewer canvas { display: block; width: 100%; height: 100%; }
.viewer-controls, fieldset { display: flex; flex-wrap: wrap; gap: 0.65rem; margin: 1rem 0; }
button { min-height: 2.75rem; padding: 0.5rem 0.9rem; cursor: pointer; }
button:focus-visible { outline: 3px solid #165dcc; outline-offset: 2px; }

@media (max-width: 38rem) {
  .product-page { padding: 0.75rem; }
  .viewer { min-height: 15rem; }
  .viewer-controls button { flex: 1 1 40%; }
}
```

The wrapper owns the CSS size. The renderer's drawing buffer and camera projection will be updated from the wrapper dimensions in the next section.

## 3. Build the scene and lamp

Create one scene, camera, and renderer. Use a parent `Group` for the assembled lamp so you can rotate the entire object while keeping its parts positioned relative to one another.

```js
import * as THREE from "three";
import { OrbitControls } from "three/addons/controls/OrbitControls.js";

const canvas = document.querySelector("#lamp-canvas");
const container = document.querySelector("#viewer");
const status = document.querySelector("#viewer-status");

const scene = new THREE.Scene();
scene.background = new THREE.Color("#dce7f0");

const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 100);
camera.position.set(4, 3, 6);

const renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.5));
renderer.outputColorSpace = THREE.SRGBColorSpace;

scene.add(new THREE.HemisphereLight(0xffffff, 0x526070, 2));
const keyLight = new THREE.DirectionalLight(0xffffff, 3);
keyLight.position.set(3, 6, 4);
scene.add(keyLight);

const lamp = new THREE.Group();
scene.add(lamp);

const finish = new THREE.MeshStandardMaterial({ color: "#bd7b45", metalness: 0.55, roughness: 0.35 });
const dark = new THREE.MeshStandardMaterial({ color: "#303640", roughness: 0.65 });
const listeners = new AbortController();
const { signal } = listeners;

function addPart(geometry, material, position, parent = lamp) {
  const mesh = new THREE.Mesh(geometry, material);
  mesh.position.set(...position);
  parent.add(mesh);
  return mesh;
}

const base = addPart(new THREE.CylinderGeometry(1.1, 1.1, 0.22, 40), finish, [0, 0.11, 0]);
addPart(new THREE.CylinderGeometry(0.09, 0.13, 1.7, 20), finish, [0, 0.95, 0]);

const armPivot = new THREE.Group();
armPivot.position.set(0, 1.75, 0);
lamp.add(armPivot);

const arm = addPart(new THREE.CylinderGeometry(0.07, 0.07, 1.65, 16), finish, [0, 0.7, 0], armPivot);
arm.rotation.z = -0.45;

const shade = addPart(new THREE.ConeGeometry(0.65, 0.9, 32), finish, [0.42, 1.55, 0], armPivot);
shade.rotation.z = Math.PI;
addPart(new THREE.CircleGeometry(0.45, 32), dark, [0.42, 1.1, 0], armPivot);

const bulb = new THREE.PointLight(0xffdda0, 3, 5);
bulb.position.set(0.42, 1.1, 0);
armPivot.add(bulb);
```

The geometry is intentionally simple and the proportions are approximate. A realistic lamp may need additional details, better joints, and a more carefully tuned material. Keep geometry and materials reusable if you create several copies.

## 4. Add orbit, resize, and frame updates

`OrbitControls` provides pointer orbit and zoom. Limit zoom and keep a stable target so the camera cannot move far away from the product:

```js
const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1.1, 0);
controls.enableDamping = true;
controls.minDistance = 3;
controls.maxDistance = 10;
controls.maxPolarAngle = Math.PI * 0.48;
controls.update();

const resizeObserver = new ResizeObserver(([entry]) => {
  const { width, height } = entry.contentRect;
  if (width <= 0 || height <= 0) return;
  renderer.setSize(width, height, false);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
});
resizeObserver.observe(container);
```

Add buttons for rotation, reset, and optional slow spin. Respect reduced motion and use elapsed time so rotation speed is not tied to frame rate:

```js
const motionPreference = matchMedia("(prefers-reduced-motion: reduce)");
let spinning = !motionPreference.matches;
let previousTime = performance.now();
const spinButton = document.querySelector("#toggle-spin");

function updateSpinButton() {
  spinButton.textContent = spinning ? "Pause slow rotation" : "Start slow rotation";
}

spinButton.addEventListener("click", () => {
  spinning = !spinning;
  updateSpinButton();
}, { signal });

document.querySelector("#rotate-left").addEventListener("click", () => {
  lamp.rotation.y -= 0.2;
}, { signal });
document.querySelector("#rotate-right").addEventListener("click", () => {
  lamp.rotation.y += 0.2;
}, { signal });
document.querySelector("#reset-view").addEventListener("click", () => {
  lamp.rotation.set(0, 0, 0);
  camera.position.set(4, 3, 6);
  controls.target.set(0, 1.1, 0);
  controls.update();
  status.textContent = "View reset.";
}, { signal });

let animationId;
function animate(now) {
  const delta = Math.min((now - previousTime) / 1000, 0.05);
  previousTime = now;
  if (spinning) lamp.rotation.y += delta * 0.18;
  controls.update();
  renderer.render(scene, camera);
  animationId = requestAnimationFrame(animate);
}

updateSpinButton();
status.textContent = "3D preview ready.";
animationId = requestAnimationFrame(animate);
```

The code continues to render while paused because controls may still change. A more advanced version can render on demand when no movement or animation is active.

## 5. Wire the finish controls

```js
document.querySelectorAll("[data-color]").forEach((button) => {
  button.addEventListener("click", () => {
    finish.color.set(button.dataset.color);
    document.querySelectorAll("[data-color]").forEach((option) => {
      option.setAttribute("aria-pressed", String(option === button));
    });
    status.textContent = `Selected ${button.textContent} finish.`;
  }, { signal });
});
```

For production UI, also expose which finish is selected—for example, set an `aria-pressed` state on the selected button or use a labeled radio group. The material change should not be communicated only by changing the pixels in the canvas.

## 6. Clean up the viewer

When the product component is removed, cancel the frame loop, disconnect the observer, dispose controls and owned resources, and remove the canvas if your component created it. Do not dispose shared resources owned by another view.

```js
function disposeViewer() {
  cancelAnimationFrame(animationId);
  listeners.abort();
  resizeObserver.disconnect();
  controls.dispose();

  lamp.traverse((object) => {
    if (!object.isMesh) return;
    object.geometry.dispose();
    // Several meshes share these materials. Dispose them once after traversal.
  });

  finish.dispose();
  dark.dispose();
  renderer.dispose();
}
```

In this example, `finish` and `dark` are disposed once because several meshes share them. If you add textures, keep explicit references and dispose each owned texture when no other user needs it. Make disposal idempotent if the framework could call it more than once.

## 7. Validate the result

Use this checklist before calling the capstone complete:

- All buttons work using keyboard, mouse, and touch.
- The canvas resizes without distorting the lamp.
- The selected finish is exposed in text or button state.
- Reduced motion starts with slow rotation paused; users can pause/resume at any time.
- The camera cannot zoom through the object or point at an empty region unexpectedly.
- The status region reports ready/failure without announcing every frame.
- Repeatedly mounting and removing the viewer does not create duplicate canvases or loops.
- The page remains useful if WebGL creation fails.

## Exercises (with answers)

### 1. Why is the lamp assembled under a `Group`?

**Answer:** The group provides one transform for the whole assembled lamp, so rotating the model does not require rotating each mesh independently.

### 2. Why should the finish button expose selection state?

**Answer:** A material color change is visual-only. Text and an accessible selected state communicate the choice to screen readers and users who cannot distinguish the colors.

### 3. Why does the camera need both `aspect` and `updateProjectionMatrix()`?

**Answer:** The camera aspect changes the projection calculation when the container resizes. Updating the projection matrix applies the new aspect to the rendered view.

### 4. Why dispose `finish` only once?

**Answer:** Several meshes share the same material. Resource cleanup follows ownership; disposing shared materials repeatedly or too early can break other users.

## Key takeaways

- Combine Three.js scene code with ordinary semantic HTML controls.
- Group related objects so their transforms are easy to manage.
- Resize the camera and renderer together and cap pixel ratio when appropriate.
- Use explicit state, accessible labels, and reduced-motion behavior.
- Give the viewer one clear owner for animation, observers, controls, and GPU resources.

## Optional extensions

1. Replace the primitives with a licensed glTF model and add a loading/error state.
2. Add a slider that adjusts the lamp arm or shade angle.
3. Add a raycaster so the user can click a part and read its name in the status area.
4. Add a saved configuration encoded in the URL query string.
5. Add a Playwright browser test for controls and a screenshot baseline with animation disabled.

## References

- [Three.js Manual: Responsive Design](https://threejs.org/manual/pages/responsive.html)
- [Three.js API: OrbitControls](https://threejs.org/docs/pages/OrbitControls.html)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
