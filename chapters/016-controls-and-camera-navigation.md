# Chapter 016: Controls and Camera Navigation

## Goals

Add interactive orbit controls to a camera, configure useful limits, understand damping and control updates, and clean up event listeners when the view is removed.

## Add an official addon

Three.js ships optional addons alongside the core package. Addons are imported from the `three/addons/` namespace in current npm-based setups. Keep the addon and core package versions aligned.

```js
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(0, 1, 0);
controls.update();
```

`OrbitControls` lets a user orbit around a target, zoom, and pan. It attaches input listeners to the DOM element passed to it. Use the renderer's canvas so the controls act on the 3D view rather than on unrelated page elements.

## Configure a useful view

Enable damping for smoother stopping and limit the camera so users do not lose the subject:

```js
controls.enableDamping = true;
controls.dampingFactor = 0.06;
controls.enablePan = true;
controls.minDistance = 2;
controls.maxDistance = 12;
controls.minPolarAngle = 0.15;
controls.maxPolarAngle = Math.PI * 0.48;
```

`controls.target` is the point the camera orbits. The polar angle is measured down from the positive Y axis. A maximum just under `Math.PI / 2` keeps the camera above a ground plane. Choose limits that match the purpose of the scene; a product viewer may benefit from less panning than a level editor.

## Update controls with animation

When damping or auto-rotation is enabled, call `controls.update()` during the render loop:

```js
function animate() {
  controls.update();
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

If your scene also has time-based movement, use the update signature documented by your installed Three.js version and pass an appropriate delta where supported. For a static scene, you can render on control changes instead of running a permanent animation loop:

```js
controls.addEventListener('change', () => {
  renderer.render(scene, camera);
});
```

Do not register both patterns unnecessarily. A continuous loop is convenient for animation; event-driven rendering is more efficient when the scene is otherwise still.

## Set a starting camera and target

The camera's initial position and controls target must agree. If the camera is at the origin and the target is also at the origin, the view may be poorly framed. Move the camera back, then aim the target at the important part of the model.

```js
camera.position.set(4, 3, 6);
controls.target.set(0, 1, 0);
controls.update();
```

Changing `controls.target` at runtime should be followed by `controls.update()`. For a model whose center is not known ahead of time, compute a bounding box and derive its center, then set the target deliberately.

## Input mappings and accessibility

OrbitControls supports pointer, wheel, and touch interactions. Its mouse button and touch mappings can be customized. Do not assume every visitor has a mouse: provide clear instructions, ensure buttons are keyboard-accessible, and offer an alternate way to reset or frame the view.

```js
resetButton.addEventListener('click', () => {
  camera.position.set(4, 3, 6);
  controls.target.set(0, 1, 0);
  controls.update();
});
```

The canvas itself is not a replacement for HTML controls. Use semantic buttons for reset, zoom, or camera-mode actions so users can reach them with keyboard and assistive technology.

## Dispose controls

The control object installs listeners. When the viewer is permanently removed, dispose it:

```js
controls.dispose();
renderer.setAnimationLoop(null);
```

If the view is recreated, create one new controls instance and avoid leaving old listeners attached. A memory leak can appear as duplicated movement or multiple updates after navigating away and back.

## Common problems

- **Camera jumps when controls are created:** set the target and camera position before calling `update()`.
- **Damping appears frozen:** call `controls.update()` repeatedly while damping is active.
- **User can orbit under the floor:** set a sensible `maxPolarAngle`.
- **Page scrolls while dragging the canvas:** review the canvas layout and touch-action behavior; do not block page scrolling across the entire page without a design reason.
- **Controls continue after the viewer closes:** call `dispose()` and stop the render loop.

## Exercises

1. What point does `controls.target` represent?
2. Why does damping need repeated calls to `controls.update()`?
3. Which property can keep the camera above a ground plane?
4. What method removes the control's event listeners?

### Answers

1. The point around which the camera orbits and toward which it is oriented.
2. Damping gradually applies remaining motion over multiple frames, so it needs updates to settle.
3. Limit `controls.maxPolarAngle` to a value below `Math.PI / 2` for a Y-up scene.
4. `controls.dispose()`.

## Challenge: build a product viewer

Create an orbitable product viewer with damping, bounded zoom, a reset button, and a target at the product's center. Test mouse drag, trackpad/wheel, touch gestures, keyboard access to the reset button, and leaving/re-entering the page.

### Example solution outline

Import `OrbitControls`, attach it to the renderer canvas, choose a camera position and target, enable damping, and set distance and polar limits. Render continuously while damping or model animation is active; otherwise redraw on the controls' change event. The reset button should restore both camera position and target. Dispose controls on teardown.

## Key takeaways

- OrbitControls is an optional addon imported separately from the core package.
- Camera position and target together define the initial orbit view.
- Damping needs updates; static views can render in response to change events.
- Dispose controls and provide HTML alternatives for important actions.

## References

- [Three.js Manual: Installation and addons](https://threejs.org/manual/pages/installation.html)
- [Three.js API: OrbitControls](https://threejs.org/docs/pages/OrbitControls.html)
- [Three.js examples: controls](https://threejs.org/examples/#misc_controls_orbit)
