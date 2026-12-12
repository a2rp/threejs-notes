# Chapter 006: Cameras: Perspective and Orthographic

## Goals

Choose a camera for a scene, understand the important projection settings, and aim a camera at a target. You will also learn why changing a camera's dimensions requires refreshing its projection matrix.

## A camera defines the view

A camera does not create objects; it defines which part of the scene the renderer projects onto the canvas. Anything outside the camera's view or clipping range is not drawn. A camera has a position and orientation like other `Object3D` instances, plus projection settings that control how 3D space maps to a 2D image.

Three.js commonly uses two camera types:

- **Perspective camera:** distant objects appear smaller. Use it for a natural-looking scene, walkthrough, or product view.
- **Orthographic camera:** apparent object size does not shrink with distance. Use it for diagrams, CAD-like views, and some isometric games.

## PerspectiveCamera

The perspective camera constructor takes a vertical field of view in degrees, the view's aspect ratio, and near/far clipping distances.

```js
const aspect = canvas.clientWidth / canvas.clientHeight;
const camera = new THREE.PerspectiveCamera(50, aspect, 0.1, 100);
camera.position.set(3, 2, 5);
camera.lookAt(0, 0, 0);
```

The **field of view** controls how wide the view feels. A small FOV looks zoomed in; a very large FOV distorts the edges. The **aspect ratio** is width divided by height. If it does not match the displayed canvas, the scene appears stretched. **Near** and **far** define the visible depth interval. Objects before `near` or after `far` are clipped.

Keep the near plane greater than zero and use the smallest practical range. A huge gap between near and far can reduce depth-buffer precision and make surfaces flicker or overlap incorrectly.

## OrthographicCamera

An orthographic camera specifies the left, right, top, and bottom boundaries of the view, plus near and far clipping distances. Those values describe the visible region in world units, not pixels.

```js
const viewHeight = 8;
const aspect = canvas.clientWidth / canvas.clientHeight;
const viewWidth = viewHeight * aspect;

const camera = new THREE.OrthographicCamera(
  -viewWidth / 2,
   viewWidth / 2,
   viewHeight / 2,
  -viewHeight / 2,
  0.1,
  100,
);
camera.position.set(5, 5, 5);
camera.lookAt(0, 0, 0);
```

Here the vertical span is eight units. The horizontal span is calculated from the canvas aspect ratio so the scene is not distorted. If you resize the canvas, recalculate the left/right values and update the camera projection.

## Aim the camera

By default, a camera at the origin points down its local negative Z direction. Move it away from the object or position it at an angle. `lookAt` aims the camera toward a world-space point:

```js
camera.position.set(4, 3, 6);
camera.lookAt(target.position);
```

For a moving target, call `lookAt` after updating the target's world position. If the camera is parented under a transformed object, understand the parent coordinate frame; camera orientation can otherwise appear surprising. `OrbitControls` provides a user-friendly way to orbit around a target and is covered in Chapter 016.

## Switching between cameras

You can create more than one camera and pass the active one to the renderer. The scene stays the same; only the view changes.

```js
const perspective = new THREE.PerspectiveCamera(50, aspect, 0.1, 100);
const orthographic = new THREE.OrthographicCamera(-4, 4, 3, -3, 0.1, 100);

let activeCamera = perspective;

function render() {
  renderer.render(scene, activeCamera);
}

function showOrthographicView() {
  activeCamera = orthographic;
  render();
}
```

Both cameras need useful positions and orientations. When toggling, preserve or explicitly set each camera's target so the user does not feel teleported to an unrelated view.

## Camera helpers for debugging

Three.js provides helpers that visualize a camera's frustum. A helper is useful for understanding clipping and camera placement in a complicated scene.

```js
const helper = new THREE.CameraHelper(camera);
scene.add(helper);
```

Remove or disable debug helpers in the final experience if they are not part of the design.

## Exercises

1. Which camera makes distant objects look smaller?
2. What aspect value should a camera use for a 1200 by 800 canvas?
3. Why can an extremely small near plane and enormous far plane cause problems?
4. After changing a perspective camera's FOV or aspect, what should your code do?

### Answers

1. `PerspectiveCamera`.
2. `1200 / 800`, which is `1.5`.
3. It wastes depth-buffer precision across a very large range and can cause depth artifacts. The near value should also remain greater than zero.
4. Call `camera.updateProjectionMatrix()` so Three.js rebuilds the projection from the changed settings.

## Challenge: add a projection toggle

Create both camera types for your scene and add a button that switches the active camera. Keep the subject centered in both views. Resize the browser and check whether either camera distorts the scene.

### Example solution outline

Store both cameras and a `let activeCamera`. In the button handler, swap the reference and call the render function. On resize, update the perspective camera's `aspect`; update the orthographic camera's left/right bounds from its chosen view height and new aspect. Call `updateProjectionMatrix()` on both.

## Key takeaways

- Perspective projection feels natural for most 3D scenes; orthographic projection preserves apparent size.
- Aspect must match the canvas shape.
- Near/far clipping defines the visible depth range; keep it practical.
- After changing projection settings, call `updateProjectionMatrix()`.

## References

- [Three.js API: PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera)
- [Three.js API: OrthographicCamera](https://threejs.org/docs/#api/en/cameras/OrthographicCamera)
- [Three.js API: CameraHelper](https://threejs.org/docs/#api/en/helpers/CameraHelper)
