# Chapter 026: HTML Overlays and 3D Alignment

## Goals

Place readable HTML labels near 3D objects, compare `CSS2DRenderer` with manual projection, compose the DOM and WebGL canvases, and keep overlay behavior responsive and accessible.

## Why mix HTML with 3D?

HTML is better for most labels, instructions, buttons, and menus because it is selectable, semantic, and accessible. A label can still appear to belong to a 3D object if its screen position follows a point in the scene. The 3D object remains rendered by WebGL; the label remains ordinary DOM.

Use a 3D mesh for text that should rotate as part of the model. Use HTML for interface content that should remain readable and interactive.

## CSS2DRenderer for screen-facing labels

Three.js provides `CSS2DRenderer` and `CSS2DObject` as addons. A CSS2D object follows a 3D position but remains a DOM element that faces the screen.

```js
import { CSS2DObject, CSS2DRenderer } from 'three/addons/renderers/CSS2DRenderer.js';

const labelElement = document.createElement('div');
labelElement.className = 'part-label';
labelElement.textContent = 'Camera';

const label = new CSS2DObject(labelElement);
label.position.set(0, 1, 0);
cameraMesh.add(label);

const labelRenderer = new CSS2DRenderer();
labelRenderer.setSize(viewer.clientWidth, viewer.clientHeight);
labelRenderer.domElement.className = 'labels-layer';
viewer.appendChild(labelRenderer.domElement);
```

The CSS2D renderer must render the same scene and camera after the WebGL renderer:

```js
function render() {
  renderer.render(scene, camera);
  labelRenderer.render(scene, camera);
}
```

Give the viewer `position: relative`, place the WebGL canvas and label layer in the same coordinate space, and size both renderers after a resize. CSS2D labels are translated to projected screen positions; they do not behave like 3D text with perspective scaling and rotation.

## Style the overlay

```css
.viewer {
  position: relative;
  width: 100%;
  height: 60vh;
}

.viewer canvas,
.viewer .labels-layer {
  position: absolute;
  inset: 0;
  display: block;
}

.part-label {
  padding: 0.25rem 0.5rem;
  border-radius: 0.25rem;
  color: white;
  background: rgb(0 0 0 / 70%);
  white-space: nowrap;
}

.labels-layer {
  pointer-events: none;
}
```

The `pointer-events: none` setting lets pointer gestures reach the WebGL canvas. If a label must contain a button, enable pointer events only for that element and design how it interacts with camera controls.

## Resize both renderers

When the viewer changes size, update the WebGL renderer, the CSS2D renderer, and the camera projection. Observe the container rather than only the browser window; Chapter 007 explains `ResizeObserver` in detail.

```js
function resizeViewer() {
  const width = viewer.clientWidth;
  const height = viewer.clientHeight;
  if (!width || !height) return;

  renderer.setSize(width, height, false);
  labelRenderer.setSize(width, height);
  camera.aspect = width / height;
  camera.updateProjectionMatrix();
}
```

If the overlay layer is offset from the canvas or has different dimensions, labels will drift away from their anchors. Keep their bounding boxes aligned.

## Manual projection for custom overlays

For a small number of labels or a custom HTML layout, project a world-space point into normalized device coordinates and convert that to pixels:

```js
const projected = new THREE.Vector3();

function positionLabel(object, element, rect) {
  object.getWorldPosition(projected);
  projected.project(camera);

  const visible = projected.z >= -1 && projected.z <= 1;
  element.hidden = !visible;
  if (!visible) return;

  const x = rect.left + (projected.x * 0.5 + 0.5) * rect.width;
  const y = rect.top + (-projected.y * 0.5 + 0.5) * rect.height;
  element.style.transform = `translate(${x}px, ${y}px)`;
}
```

This example assumes the overlay is positioned relative to the viewport. If it is positioned inside the viewer, subtract the viewer's `left` and `top` from the projected coordinates. The depth check only rejects points outside the clip range; it does not test whether another object occludes the label.

## Occlusion and interactions

CSS labels are not automatically hidden behind 3D objects. For a small number of labels, you can raycast from the camera to the label anchor and hide the label when another object blocks it. For many labels, this can become costly; use a simpler design, labels only while selected, or an appropriate depth-aware technique.

Keep essential information available in the DOM even if a label is hidden by the camera. Use real buttons and links for actions, with keyboard focus, visible focus styling, and meaningful accessible names.

## Cleanup

If you remove a label object, remove its associated DOM element and dispose of any additional renderer resources when the viewer is destroyed. Disconnect resize observers and remove listeners. A renderer layer left behind after navigation can cover the page or receive pointer events unexpectedly.

## Exercises

1. What stays screen-facing in `CSS2DRenderer`: the label or its anchor point?
2. Why should both the WebGL and CSS2D renderers use the same dimensions?
3. Does a CSS2D label automatically disappear behind a 3D mesh?
4. When might manual projection be preferable?

### Answers

1. The label stays screen-facing; its anchor follows a 3D point.
2. They must share the same coordinate space so projected positions line up with the rendered scene.
3. No. CSS labels do not automatically use the WebGL depth buffer for occlusion.
4. When only a few labels exist or the page needs custom DOM positioning instead of a second renderer.

## Challenge: annotate a product model

Add HTML labels to three named parts of a loaded model. Keep labels aligned while resizing and orbiting the camera. Hide labels when their anchors are outside the camera's view, and ensure a user can access each part through an HTML list as well.

### Example solution outline

Find each part in the loaded glTF hierarchy, create a `CSS2DObject` with a concise label, and attach it to that part. Render the label layer after WebGL. Use `ResizeObserver` to update both renderer sizes and camera aspect. Provide an HTML list with buttons that focus or select the same parts. Add occlusion only if testing shows it is needed.

## Key takeaways

- HTML labels can remain readable while following 3D positions.
- CSS2DRenderer is useful for anchored labels that should face the screen.
- Keep overlay and WebGL renderer dimensions aligned on every resize.
- Labels do not automatically respect 3D occlusion; provide accessible alternatives.

## References

- [Three.js Manual: Align HTML Elements to 3D](https://threejs.org/manual/pages/align-html-elements-to-3d.html)
- [Three.js API: CSS2DRenderer](https://threejs.org/docs/pages/CSS2DRenderer.html)
- [Three.js API: CSS2DObject](https://threejs.org/docs/pages/CSS2DObject.html)
- [Three.js Manual: Responsive Design](https://threejs.org/manual/pages/responsive.html)
