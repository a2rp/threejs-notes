# Chapter 024: Raycasting and Object Picking

## Goals

Convert a pointer position into a 3D ray, find objects intersected by that ray, use the nearest hit, and keep picking fast by limiting which objects are tested.

## What is raycasting?

A ray is a line that begins at an origin and points in a direction. A camera raycaster starts from the camera and passes through a screen position into the scene. Three.js can test that ray against supported objects and return intersections such as distance, point, face, UV, and object.

Raycasting can power selection, hover highlights, placement tools, and simple interaction. It does not replace a physics engine for complex continuous collision simulation.

## Convert screen coordinates to normalized device coordinates

`Raycaster.setFromCamera()` expects pointer coordinates in normalized device coordinates (NDC): X and Y between -1 and 1. The origin is the center of the canvas, and Y increases upward. Convert from browser client coordinates using the canvas's bounding rectangle.

```js
const pointer = new THREE.Vector2();
const raycaster = new THREE.Raycaster();

function updatePointer(event) {
  const rect = renderer.domElement.getBoundingClientRect();
  pointer.x = ((event.clientX - rect.left) / rect.width) * 2 - 1;
  pointer.y = -((event.clientY - rect.top) / rect.height) * 2 + 1;
}
```

Using `clientX` with the canvas rectangle keeps the conversion correct when the canvas is positioned inside a page, not just when it fills the window. Avoid dividing by zero when the canvas is hidden or has zero size.

## Find intersections

Pass the pointer and active camera to the raycaster, then test only the objects the user can select.

```js
const pickableObjects = [productGroup];

function pickAt(event) {
  updatePointer(event);
  raycaster.setFromCamera(pointer, camera);

  const hits = raycaster.intersectObjects(pickableObjects, true);
  if (hits.length === 0) return null;

  return hits[0]; // hits are ordered nearest to farthest
}

renderer.domElement.addEventListener('pointerdown', (event) => {
  const hit = pickAt(event);
  if (hit) console.log('Selected:', hit.object.name, hit.point);
});
```

The second argument `true` asks the raycaster to include descendants. The nearest intersection is first. A hit may be on a child mesh rather than the group you consider the selectable item. Map the hit object to a stable application-level selection, for example using `userData` or a parent reference.

## Hover feedback

For hover effects, update the pointer on `pointermove`, compare the new hit with the previous one, and only change materials when selection changes. Do not create a new material every pointer event. Keep the original material or use a highlight state that is safe for shared objects.

```js
let hovered = null;

renderer.domElement.addEventListener('pointermove', (event) => {
  const hit = pickAt(event);
  const next = hit?.object ?? null;
  if (next === hovered) return;

  if (hovered) hovered.material.emissive?.set(0x000000);
  hovered = next;
  if (hovered) hovered.material.emissive?.set(0x222222);
});
```

This demonstration assumes each selected mesh has a compatible material. A production system should handle arrays of materials and shared materials deliberately.

## Performance and precision

Testing every mesh in a large scene on every pointer event can be expensive. Keep a list of pickable objects instead of raycasting against the entire scene. For large, complex models, use layers, bounding volumes, simplified invisible hit meshes, or a spatial acceleration structure supported by your project.

Raycasting depends on up-to-date transforms and correct camera matrices. If you change transforms and immediately raycast before a render, update world matrices as needed. For lines and points, adjust raycaster thresholds in world units if the default hit region is too narrow.

```js
raycaster.params.Line.threshold = 0.1;
raycaster.params.Points.threshold = 0.15;
```

Thresholds affect line and point tests; they do not make ordinary mesh picking a screen-pixel hit test.

## Pointer behavior and touch

Use Pointer Events so mouse, pen, and touch share one event model. Separate click selection from hover if the application should work on touch devices. If orbit controls are active, a pointer gesture can mean either camera movement or selection; define how those actions are distinguished.

An accessible interface should provide another way to select important objects, such as an HTML list, buttons, or keyboard focus. A raycast-only interaction is unavailable to users who cannot operate the canvas precisely.

## Exercises

1. What range do NDC X and Y coordinates use?
2. Why subtract `rect.left` and `rect.top` before normalizing a pointer position?
3. Which intersection should you usually select first?
4. Why should a large scene use a pickable-object list?

### Answers

1. Each coordinate ranges from -1 to 1.
2. The pointer must be converted relative to the canvas, which may not start at the browser window's origin.
3. `hits[0]`, the nearest intersection returned by the raycaster.
4. Testing every scene object repeatedly can be expensive; a smaller selection set reduces unnecessary intersection work.

## Challenge: select and highlight a product part

Make several named meshes selectable. On pointer down, raycast against only those meshes, find the nearest hit, and highlight it. Add an HTML list of the same parts so a user can make the same selection without clicking the 3D canvas.

### Example solution outline

Store the meshes in a `pickableObjects` array and map their names to UI buttons. Convert pointer coordinates using the canvas rectangle. Raycast with recursive testing only if the list contains parent groups. On selection, update a stable `selectedId`, then let both the canvas and HTML controls render the same selected state. Restore the previous style before highlighting another object.

## Key takeaways

- Raycasting turns a camera-space pointer position into 3D intersection results.
- Convert pointer coordinates relative to the canvas into normalized device coordinates.
- Intersections are sorted nearest first; map child hits to application-level selections.
- Limit tested objects and provide a non-canvas selection path.

## References

- [Three.js API: Raycaster](https://threejs.org/docs/#api/en/core/Raycaster)
- [Three.js API: Raycaster intersection](https://threejs.org/docs/#api/en/core/Raycaster.intersectObjects)
- [MDN: Pointer events](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)
- [Three.js Manual: Picking](https://threejs.org/manual/pages/picking.html)
