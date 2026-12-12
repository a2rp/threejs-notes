# Chapter 038: Accessible and Responsive 3D Experiences

## What you will learn

A 3D canvas can be visually engaging, but a canvas alone does not provide a complete interface. Some people navigate with a keyboard or screen reader, some prefer less motion, and many use small screens or touch input. A strong experience combines the 3D scene with ordinary HTML controls, useful text, responsive sizing, and alternatives for important actions.

By the end, you will be able to:

- make the canvas resize without stretching the camera view;
- pair 3D interactions with labeled, keyboard-accessible HTML controls;
- respect reduced-motion preferences and offer pause controls;
- support touch and small screens without relying on hover;
- describe the important content or provide a non-3D alternative.

## 1. Treat 3D as part of a page, not the whole interface

A canvas exposes rendered pixels. A screen reader cannot infer that a glowing blue object means “selected,” and keyboard users cannot use a mouse-only drag gesture. Put important actions in HTML: buttons, sliders, lists, and status text. These elements already support focus, keyboard interaction, and accessibility APIs when used correctly.

For a product viewer, a useful structure might include:

```html
<section aria-labelledby="viewer-title">
  <h2 id="viewer-title">Explore the desk lamp</h2>
  <p id="viewer-help">Drag to rotate the lamp, or use the rotation buttons.</p>

  <div class="viewer" aria-describedby="viewer-help">
    <canvas class="viewer__canvas" aria-label="3D view of a desk lamp"></canvas>
  </div>

  <div class="viewer-controls" aria-label="Lamp controls">
    <button type="button" id="rotate-left">Rotate left</button>
    <button type="button" id="rotate-right">Rotate right</button>
    <button type="button" id="reset-view">Reset view</button>
    <button type="button" id="toggle-animation">Pause rotation</button>
  </div>
</section>
```

The canvas label describes the view, but it does not replace the HTML controls. If the 3D view communicates essential facts, provide those facts as text too. For example, include product dimensions, available colors, or a textual description of a diagram. Do not make an important decision depend only on recognizing a color or 3D shape.

## 2. Make the view responsive

Let CSS control the displayed size and use a `ResizeObserver` to update the renderer and camera when the container changes:

```css
.viewer {
  width: 100%;
  min-height: 18rem;
  aspect-ratio: 4 / 3;
  position: relative;
}

.viewer__canvas {
  display: block;
  width: 100%;
  height: 100%;
}

@media (max-width: 40rem) {
  .viewer { min-height: 14rem; }
  .viewer-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 0.5rem; }
}
```

```js
const observer = new ResizeObserver(([entry]) => {
  const { width, height } = entry.contentRect;
  if (width <= 0 || height <= 0) return;

  renderer.setSize(width, height, false);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
});

observer.observe(viewerElement);
```

Use a sensible pixel-ratio cap on high-density displays. A 3D view that looks sharp on a desktop monitor can be unnecessarily expensive on a phone. Resize only when dimensions change, and disconnect the observer when the viewer is removed. For a full-page canvas, also make sure the page layout does not introduce unwanted scrollbars or overlap controls.

## 3. Provide keyboard-accessible alternatives

If a mouse drag rotates an object, provide buttons or keyboard actions that accomplish the same task. Do not attach keyboard shortcuts to the whole page without considering conflicts with browser and assistive technology commands. A focused control is an understandable place for keyboard input.

```js
const rotationStep = 0.2;

document.querySelector("#rotate-left").addEventListener("click", () => {
  model.rotation.y -= rotationStep;
});

document.querySelector("#rotate-right").addEventListener("click", () => {
  model.rotation.y += rotationStep;
});

document.querySelector("#reset-view").addEventListener("click", () => {
  model.rotation.set(0, 0, 0);
  camera.position.set(0, 0, 5);
  controls.target.set(0, 0, 0);
  controls.update();
});
```

If using OrbitControls, preserve its pointer and touch support but keep visible instructions and conventional controls. Ensure buttons have descriptive names, visible focus styles, adequate hit areas, and logical tab order. Avoid making focus indicators disappear over the canvas background.

## 4. Respect reduced motion and let users pause

Continuous rotation can cause discomfort, distract from reading, or waste battery. Respect the operating-system reduced-motion preference and give users an explicit pause option for ongoing animation. A reduced-motion preference is not a substitute for a pause control.

```js
const motionPreference = window.matchMedia("(prefers-reduced-motion: reduce)");
let animationPaused = motionPreference.matches;
const pauseButton = document.querySelector("#toggle-animation");

function updatePauseButtonLabel() {
  pauseButton.textContent = animationPaused ? "Resume rotation" : "Pause rotation";
}

pauseButton.addEventListener("click", () => {
  setAnimationPaused(!animationPaused);
});
updatePauseButtonLabel();

function updateMotionPreference(event) {
  animationPaused = event.matches;
  updatePauseButtonLabel();
}

motionPreference.addEventListener("change", updateMotionPreference);

function animate() {
  if (!animationPaused) {
    model.rotation.y += 0.003;
  }
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

function setAnimationPaused(paused) {
  animationPaused = paused;
  updatePauseButtonLabel();
}
```

In a larger application, consider stopping the animation loop when a scene is static and rendering only after a control changes. If motion is necessary to understand a feature, provide a clear control to stop or reduce it. Avoid sudden camera movements, flashing effects, and automatic zooms. Communicate state changes in text where appropriate rather than relying on a visual transition alone.

## 5. Design for touch and small screens

Hover is not a reliable interaction on touch screens. Make important controls available through tap and keyboard. Keep controls outside the canvas when possible, use large enough targets, and avoid gestures that conflict with normal page scrolling. If the canvas uses one-finger drag, explain the gesture and offer buttons or sliders as alternatives.

For a slider, use a native range input with a visible label and output value:

```html
<label for="zoom">Zoom</label>
<input id="zoom" type="range" min="3" max="8" value="5" step="0.1">
<output id="zoom-value" for="zoom">5</output>
```

```js
const zoomInput = document.querySelector("#zoom");
const zoomOutput = document.querySelector("#zoom-value");

zoomInput.addEventListener("input", () => {
  const distance = Number(zoomInput.value);
  camera.position.setLength(distance);
  zoomOutput.value = distance.toFixed(1);
});
```

Test mobile orientation changes, browser zoom, text resizing, and narrow component widths. Avoid assuming the canvas always fills the window; it may sit inside a card, dialog, or editor panel.

## 6. Communicate loading, errors, and state

The canvas should not be a blank mystery while a large model loads. Show a textual loading message and, where possible, progress. If loading fails, keep the rest of the page usable and explain what happened. For a user-triggered selection, update an `aria-live` status region sparingly:

```html
<p id="viewer-status" role="status" aria-live="polite">Loading 3D preview…</p>
```

```js
try {
  const gltf = await loader.loadAsync(modelUrl);
  scene.add(gltf.scene);
  status.textContent = "3D preview ready.";
} catch (error) {
  console.error(error);
  status.textContent = "The 3D preview could not load. Product details are listed below.";
}
```

Do not announce every animation frame or every tiny pointer movement to assistive technology. Announce meaningful state changes such as a model becoming available or a selected option changing.

## 7. Test the whole interaction

Accessibility is not a single attribute. Try the experience without a mouse, with browser zoom, with reduced motion enabled, and on a touch device. Check that the controls remain visible and that the same important information is available without interpreting the 3D image. Automated audits can catch some issues but do not replace manual testing.

## Exercises (with answers)

### 1. A scene rotates forever. What should you add?

**Answer:** Respect `prefers-reduced-motion`, provide a visible pause/resume control, and consider avoiding continuous motion when the scene is otherwise static.

### 2. A color swatch is shown only on a model. Is that enough?

**Answer:** No. Expose the selected color name or value in text and provide usable controls to change it.

### 3. The canvas stretches after a panel opens. What should you update?

**Answer:** Observe the canvas container, call `renderer.setSize` with its dimensions, update `camera.aspect`, and call `camera.updateProjectionMatrix()`.

### 4. Why is a hover-only tooltip a problem?

**Answer:** Keyboard and touch users may not trigger hover. Provide the information through a focusable control or visible text and make it available on tap/focus as appropriate.

## Challenge: accessible product viewer

Build a responsive 3D viewer for an object with two selectable finishes. Add labeled finish buttons, rotate-left/right buttons, a reset button, and a pause control. Include a text product description and a live loading/error status. Honor reduced-motion settings.

**Suggested solution checklist:**

1. Use semantic HTML for the heading, buttons, labels, status, and product description.
2. Give the canvas a concise accessible name and do not rely on it as the only source of product information.
3. Make the viewer resize from its container and cap the drawing pixel ratio.
4. Ensure every mouse action has a keyboard/touch alternative.
5. Start in a low-motion state when the preference requests it and allow manual pause/resume.
6. Test keyboard focus, narrow layout, browser zoom, touch, model load failure, and screen-reader announcements.

## Key takeaways

- A canvas provides pixels; HTML provides semantic controls and text.
- Important information and actions need alternatives to visual interpretation and pointer gestures.
- Resize the camera and renderer from the actual container size.
- Respect reduced-motion preferences and provide pause controls.
- Test keyboard, touch, zoom, and error states in addition to the visual scene.

## References

- [Three.js Manual: Responsive Design](https://threejs.org/manual/pages/responsive.html)
- [MDN: `prefers-reduced-motion`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
- [MDN: Canvas element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/canvas)
- [W3C WAI: Keyboard accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
