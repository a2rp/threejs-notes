# Chapter 025: Mouse, Touch, and Keyboard Interaction

## Goals

Handle pointer and keyboard input using browser events, distinguish click from drag, make a canvas focusable, and design an interaction that works with mouse, touch, and assistive technology.

## Use Pointer Events for pointing devices

Pointer Events provide a shared event model for mouse, pen, and touch. Prefer them over separate mouse and touch handlers when the interaction is the same across devices.

```js
const canvas = renderer.domElement;

canvas.addEventListener('pointerdown', (event) => {
  canvas.setPointerCapture(event.pointerId);
  startDrag(event.clientX, event.clientY);
});

canvas.addEventListener('pointermove', (event) => {
  if (event.buttons !== 0) updateDrag(event.clientX, event.clientY);
});

canvas.addEventListener('pointerup', (event) => {
  finishDrag(event.clientX, event.clientY);
  canvas.releasePointerCapture(event.pointerId);
});

canvas.addEventListener('pointercancel', cancelDrag);
```

Pointer capture keeps move and up events coming to the canvas after a drag moves outside it. Handle `pointercancel` because the browser may interrupt an interaction. Use the pointer ID if your application supports multiple simultaneous contacts.

## Separate clicks from drags

If a scene supports camera orbit and object selection, a pointer-down and pointer-up pair should not always count as a click. Track the starting position and only select if the pointer moved less than a small threshold.

```js
let start = null;

canvas.addEventListener('pointerdown', (event) => {
  start = { x: event.clientX, y: event.clientY };
});

canvas.addEventListener('pointerup', (event) => {
  if (!start) return;
  const distance = Math.hypot(event.clientX - start.x, event.clientY - start.y);
  if (distance < 6) selectAt(event);
  start = null;
});

canvas.addEventListener('pointercancel', () => { start = null; });
```

The exact threshold should account for touch precision and the controls used. If OrbitControls owns dragging, use its start/end events or define separate UI regions so selection and camera motion do not compete.

## Touch-action and page scrolling

The browser may interpret touch gestures as page scrolling or zooming. Apply `touch-action` only to the interactive canvas when the 3D view intentionally owns those gestures:

```css
.scene-canvas {
  touch-action: none;
}
```

This prevents default touch gestures in that region. Do not apply it to the whole page without a strong reason; users should still be able to scroll surrounding content. When using OrbitControls, test its touch behavior together with the page layout.

## Make the canvas keyboard-accessible

A canvas is not automatically a useful keyboard control surface. Add a tab stop and an accessible name, then handle keys only while it has focus or while an explicit mode is active.

```html
<canvas id="scene" tabindex="0" aria-label="3D product viewer"></canvas>
<button id="reset-view" type="button">Reset view</button>
```

```js
canvas.addEventListener('keydown', (event) => {
  if (event.key === 'ArrowLeft') {
    event.preventDefault();
    product.rotation.y -= 0.1;
  }
  if (event.key === 'ArrowRight') {
    event.preventDefault();
    product.rotation.y += 0.1;
  }
  draw();
});
```

Avoid capturing common keys globally when a text input or button has focus. Use semantic HTML buttons for actions such as reset, zoom, and select. Provide visible focus styling so keyboard users know where input will go.

## Prevent stale and duplicate handlers

If a component mounts more than once, attach listeners once and remove them during cleanup. Anonymous functions are difficult to remove later; keep named callback references.

```js
function onPointerMove(event) {
  updatePointer(event);
}

canvas.addEventListener('pointermove', onPointerMove);

function disposeInteraction() {
  canvas.removeEventListener('pointermove', onPointerMove);
}
```

Duplicate handlers can make a scene rotate too quickly or trigger an action several times after navigating away and back.

## Provide equivalent controls

Do not make a 3D gesture the only way to reach an important action or fact. Give users HTML controls and text descriptions for meaningful objects. If the scene is decorative, consider hiding it from assistive technology; if it conveys information, provide a textual alternative.

## Exercises

1. Which event helps capture a drag that leaves the canvas?
2. Why should a pointer-cancel handler reset drag state?
3. Why might a touch drag be mistaken for a click?
4. What makes a canvas reachable with the keyboard?

### Answers

1. `setPointerCapture(pointerId)` after pointer down.
2. The browser may interrupt the gesture, and stale state could make a later gesture behave incorrectly.
3. A drag begins with pointer down and ends with pointer up; without measuring movement, the application may treat it as a click.
4. Give it a `tabindex` such as `0`, an accessible name, and meaningful keyboard behavior; also provide visible focus indication.

## Challenge: multi-input object selector

Create a scene where users can select a product part with a pointer, rotate it with arrow keys when the canvas is focused, and reset it with an HTML button. Ensure a drag does not count as a selection and the page remains scrollable outside the canvas.

### Example solution outline

Use pointer-down/up coordinates and a small movement threshold before raycasting. Add a `keydown` listener on the focusable canvas and handle only documented keys. Add a reset `<button>` with a click handler. Apply `touch-action: none` only to the canvas if its gesture requires it, and remove event listeners during teardown.

## Key takeaways

- Pointer Events cover mouse, touch, and pen with one event model.
- Pointer capture and pointer-cancel handling make drags robust.
- Measure movement to distinguish a click from a drag.
- Use focusable canvas behavior plus semantic HTML controls and alternatives.

## References

- [MDN: Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
- [MDN: setPointerCapture](https://developer.mozilla.org/en-US/docs/Web/API/Element/setPointerCapture)
- [MDN: touch-action](https://developer.mozilla.org/en-US/docs/Web/CSS/touch-action)
- [Three.js API: OrbitControls](https://threejs.org/docs/pages/OrbitControls.html)
