# Chapter 014: Animation Loop and Time

## Goals

Create a continuous render loop, make motion independent of frame rate, and decide when an animated scene should start or stop drawing.

## A frame is one picture

An animation is a sequence of rendered pictures. Each frame updates scene state (such as object positions), then renders the scene through a camera. A display may show around 60 frames per second, but frame rate varies with hardware, browser load, power mode, and scene complexity.

If you rotate an object by a fixed amount per frame, a faster computer rotates it faster. Instead, express motion per second and multiply by the elapsed time since the previous frame.

## Use the renderer animation loop

`renderer.setAnimationLoop(callback)` is the renderer's animation-loop API. It is the recommended choice when a project may use WebXR, and it can also drive ordinary desktop animation.

```js
let previousTime = performance.now();

function animate() {
  const now = performance.now();
  const deltaSeconds = Math.min((now - previousTime) / 1000, 0.05);
  previousTime = now;

  cube.rotation.y += 0.8 * deltaSeconds; // radians per second
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(animate);
```

The rotation speed is about `0.8` radians per second. Dividing milliseconds by 1000 converts them to seconds. The `Math.min` cap prevents an enormous jump if a tab was inactive and resumes after a long pause. The exact cap depends on your application.

To stop the loop, pass `null`:

```js
renderer.setAnimationLoop(null);
```

If you need to resume, reset `previousTime` before starting so the paused duration is not treated as an animation step.

## Why delta time matters

Compare these two updates:

```js
// Frame-dependent: faster frame rate means faster motion.
cube.position.x += 0.01;

// Time-based: about 2 world units per second.
cube.position.x += 2 * deltaSeconds;
```

The second expression approximates the same speed across different frame rates. For simple movement this is enough. Physics simulations often need a fixed time step and more careful handling; Chapter 040 covers that integration concern.

## Use elapsed time for repeating motion

Some animation is easier to describe from total elapsed time than by accumulating small changes. For example, a bobbing object can use a sine wave:

```js
let elapsed = 0;

function animate() {
  const now = performance.now();
  const delta = Math.min((now - previousTime) / 1000, 0.05);
  previousTime = now;
  elapsed += delta;

  marker.position.y = 1 + Math.sin(elapsed * 2) * 0.25;
  renderer.render(scene, camera);
}
```

The object moves smoothly around height 1, with a range of 0.25 units. The multiplier `2` controls how quickly the cycle repeats. For a repeating effect, wrapping elapsed time can keep the value small, although it is rarely necessary for ordinary session lengths.

## Render only when something changes

An animation loop is not required for a static model. If the camera and scene do not change, render one frame and render again only after a user interaction, resize, or data update. This can reduce CPU and GPU use, especially on mobile devices. Chapter 027 develops render-on-demand patterns.

```js
function draw() {
  renderer.render(scene, camera);
}

draw(); // initial frame
button.addEventListener('click', () => {
  cube.rotation.y += Math.PI / 4;
  draw();
});
```

Do not run a loop in a component that is removed without stopping or disposing its resources. Framework integration patterns should tie the loop lifecycle to the component lifecycle.

## Background tabs and motion preferences

Browsers may throttle or pause animation callbacks in background tabs. Use a delta cap or reset time when the page becomes visible again. For a full-page decorative animation, consider the user's reduced-motion preference and provide a static or less animated state. For an interactive 3D control, preserve necessary feedback while reducing nonessential movement.

```js
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (reduceMotion) {
  // Render a stable view or use a much slower, user-controlled animation.
}
```

## Exercises

1. Why does adding `0.01` radians on every frame make motion depend on frame rate?
2. If an object should travel 3 units per second and `deltaSeconds` is 0.02, how far does it move this frame?
3. What does the delta cap protect against?
4. When might a scene not need a continuous animation loop?

### Answers

1. A higher frame rate performs more updates each second, so it applies the fixed amount more times.
2. `3 * 0.02 = 0.06` units.
3. It limits a large time jump after a pause or background-tab delay.
4. When the scene is static and changes only after an event such as user input or resizing.

## Challenge: pause and resume motion

Add Play and Pause buttons for a rotating object. Pause the render loop without resetting the object's orientation. When resuming, avoid a jump caused by the time spent paused.

### Example solution

Keep `isRunning` and a `previousTime` variable. On resume, set `previousTime = performance.now()` before calling `renderer.setAnimationLoop(animate)`. On pause, call `renderer.setAnimationLoop(null)` and keep the current rotation. Ignore clicks that would start a duplicate loop.

## Key takeaways

- Update the scene and render it once per animation frame.
- Multiply per-second motion by delta time to reduce frame-rate dependence.
- Cap or reset large deltas after background pauses.
- Prefer render-on-demand for scenes that are otherwise static.

## References

- [Three.js API: WebGLRenderer.setAnimationLoop](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.setAnimationLoop)
- [Three.js Manual: Animation System](https://threejs.org/manual/pages/animation-system.html)
- [MDN: requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
- [MDN: prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion)
