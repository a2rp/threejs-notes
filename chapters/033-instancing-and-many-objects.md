# Chapter 033: Instancing and Many Objects

## Goals

Reduce draw-call overhead for repeated geometry with `InstancedMesh`, give instances different transforms and colors, identify a clicked instance, and understand the limitations of instancing.

## Why many separate meshes can be slow

Every mesh may require CPU work to prepare a draw call. Thousands of small meshes with the same shape and material can spend more time on draw-call overhead than on the actual triangles. `InstancedMesh` draws many copies of one geometry and material together, with a separate transform for each copy.

Instancing is most useful when objects share geometry and material but differ in position, rotation, scale, or instance color. It does not reduce the number of triangles in the geometry, and it is not a universal solution for unrelated objects.

## Create and place instances

The constructor receives a geometry, material, and maximum instance count. Set each instance's matrix with `setMatrixAt`:

```js
const count = 1000;
const geometry = new THREE.BoxGeometry(0.2, 0.2, 0.2);
const material = new THREE.MeshStandardMaterial({ color: 0xffffff });
const boxes = new THREE.InstancedMesh(geometry, material, count);
const dummy = new THREE.Object3D();

for (let index = 0; index < count; index += 1) {
  dummy.position.set(
    (Math.random() - 0.5) * 20,
    (Math.random() - 0.5) * 8,
    (Math.random() - 0.5) * 20,
  );
  dummy.rotation.set(Math.random(), Math.random(), Math.random());
  const scale = 0.5 + Math.random() * 1.5;
  dummy.scale.setScalar(scale);
  dummy.updateMatrix();
  boxes.setMatrixAt(index, dummy.matrix);
}

boxes.instanceMatrix.needsUpdate = true;
scene.add(boxes);
```

The `dummy` object is a convenient transform calculator; it is not added to the scene. `setMatrixAt` copies its matrix into the instance buffer. Mark `instanceMatrix.needsUpdate` after changing instance matrices so the GPU receives the new data.

## Different colors per instance

`setColorAt` stores an instance color. Set `material` to a base color that will not unintentionally darken the instances, and mark the instance color data for update after editing it.

```js
for (let index = 0; index < count; index += 1) {
  const color = new THREE.Color().setHSL(index / count, 0.75, 0.55);
  boxes.setColorAt(index, color);
}

if (boxes.instanceColor) boxes.instanceColor.needsUpdate = true;
```

Instance color is combined with the material's base color. A black base material can make every instance appear black regardless of the tint. Color management still applies; choose colors and maps deliberately.

## Update instances over time

For animated instances, update only the transforms that changed, then mark the instance matrix for upload. If every instance moves every frame, the CPU may become a bottleneck even though draw calls are reduced. Measure the full update and render cost.

```js
for (let index = 0; index < count; index += 1) {
  dummy.position.y = baseHeights[index] + Math.sin(elapsed + index) * 0.2;
  dummy.updateMatrix();
  boxes.setMatrixAt(index, dummy.matrix);
}
boxes.instanceMatrix.needsUpdate = true;
```

For frequently updated buffers, set an appropriate usage hint before uploads when supported by your data workflow. Avoid rebuilding the entire `InstancedMesh` every frame.

## Raycast a particular instance

Raycasting against an `InstancedMesh` can return an `instanceId` in the intersection. Use that value to select the particular copy:

```js
const hit = raycaster.intersectObject(boxes)[0];
if (hit && hit.instanceId !== undefined) {
  console.log('Selected instance:', hit.instanceId);
}
```

Store per-instance application data in arrays indexed by the same ID. A single `InstancedMesh` has one geometry and material, so you cannot use ordinary object properties to store independent state for every instance.

## Bounds and limitations

Instancing uses aggregate bounds for visibility and raycasting. After changing instance transforms substantially, recompute the bounding volume when needed:

```js
boxes.computeBoundingSphere();
```

If the bounds are too small, the entire instanced object may disappear when the camera moves. Other trade-offs include one shared material setup, more complex per-instance data management, and potentially expensive CPU transform updates.

Use `InstancedMesh` for repeated things such as trees, bolts, particles with full geometry, or repeated city windows. Keep separate meshes for unique objects that need independent materials, behavior, or lifecycle.

## Cleanup

When the instanced mesh is removed permanently, dispose its instance-specific GPU resources if supported by the installed Three.js version, and dispose of shared geometry/material only when no other objects use them. Verify disposal APIs in the current documentation.

## Exercises

1. What must be shared by instances in one `InstancedMesh`?
2. What flag tells Three.js that updated instance matrices need uploading?
3. What property identifies which instance was hit by a raycaster?
4. Why can instancing still be slow when every instance moves every frame?

### Answers

1. The geometry and material are shared.
2. Set `instanceMatrix.needsUpdate = true` after changing matrices.
3. `intersection.instanceId`.
4. The CPU may still spend significant time computing and uploading thousands of transforms; instancing primarily reduces draw-call overhead.

## Challenge: build an instanced forest

Create several thousand low-poly trees using one or a few instanced meshes. Randomize their positions and colors, keep them inside defined terrain bounds, and make one tree selectable by raycasting. Compare frame time with a version that uses a separate mesh for every tree.

### Example solution outline

Build one trunk geometry/material instance and one foliage geometry/material instance, allocate the required count, and use a dummy `Object3D` to fill matrices. Assign a subtle range of instance colors. Keep tree metadata in an array. Raycast the instanced meshes, read `instanceId`, and show the matching metadata. Measure both versions with the same camera and device.

## Key takeaways

- Instancing draws repeated geometry/material copies with fewer draw calls.
- Each instance transform is stored in a matrix buffer; set `needsUpdate` after changes.
- `instanceId` connects raycast hits to per-instance application data.
- Instancing reduces draw-call overhead, not triangle count or all CPU work.

## References

- [Three.js API: InstancedMesh](https://threejs.org/docs/#api/en/objects/InstancedMesh)
- [Three.js API: InstancedBufferAttribute](https://threejs.org/docs/#api/en/core/InstancedBufferAttribute)
- [Three.js Manual: Optimizing lots of objects](https://threejs.org/manual/pages/optimize-lots-of-objects.html)
