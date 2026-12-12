# Chapter 008: Built-in Geometries and Meshes

## Goals

Use built-in shapes to prototype a scene, understand the relationship between geometry and mesh, choose sensible segment counts, and reuse geometry when several objects share the same shape.

## Geometry describes shape data

A `BufferGeometry` stores vertex attributes such as positions, normals, and texture coordinates. Three.js includes many ready-made geometry classes so you can build common shapes without writing vertex arrays yourself. Geometry does not decide where an object sits in the scene; the mesh's transform does that.

```js
const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshStandardMaterial({ color: 0x42a5f5 });
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);
```

A mesh combines geometry and one or more materials. It also has position, rotation, and scale because it is an `Object3D`. Use mesh transforms for placement and reuse the geometry for repeated copies.

## Common primitive geometries

Three.js offers shapes such as boxes, spheres, planes, circles, cylinders, cones, toruses, rings, and polyhedra. Constructor parameters usually specify dimensions and segmentation.

```js
const box = new THREE.BoxGeometry(2, 1, 1);
const sphere = new THREE.SphereGeometry(0.7, 32, 16);
const floor = new THREE.PlaneGeometry(10, 10);
const cylinder = new THREE.CylinderGeometry(0.5, 0.5, 2, 24);
const torus = new THREE.TorusGeometry(1, 0.2, 12, 48);
```

For a sphere, the width and height segment counts control how many divisions approximate its curved surface. More segments make a smoother silhouette but add vertices and triangles. Start with a reasonable count, inspect the result at the final screen size, and increase it only if the faceting is visible.

## Place and reuse shapes

For repeated objects with the same shape, create a geometry once and share it:

```js
const geometry = new THREE.SphereGeometry(0.25, 16, 12);
const material = new THREE.MeshStandardMaterial({ color: 0xffaa33 });

for (let index = 0; index < 5; index += 1) {
  const ball = new THREE.Mesh(geometry, material);
  ball.position.x = index * 0.7 - 1.4;
  scene.add(ball);
}
```

The five mesh objects can have different transforms while sharing the same geometry and material. This reduces duplicate CPU-side objects and may reduce GPU resource use. For very large repeated populations, `InstancedMesh` can reduce draw calls further; see Chapter 033.

Do not mutate shared geometry if you expect only one mesh to change. Either create separate geometry, clone the geometry, or change the individual mesh transform.

## Transform or rebuild?

If you want a box to look wider, scaling its mesh is simple:

```js
boxMesh.scale.x = 2;
```

If you need the geometry itself to have exact dimensions for later calculations or export, create it with those dimensions or modify its vertices deliberately. Mesh scale affects child coordinate frames and can produce non-uniform scaling in parent hierarchies.

For a floor plane, rotate the default plane so it lies horizontally in a Y-up scene:

```js
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(20, 20),
  new THREE.MeshStandardMaterial({ color: 0x777777 }),
);
floor.rotation.x = -Math.PI / 2;
floor.position.y = -1;
scene.add(floor);
```

The default plane lies in its local XY plane. Rotating it around X puts it in the XZ ground plane.

## Inspect and dispose

Geometry has useful information such as its attributes, index, and bounding data. Inspect these in browser devtools when learning. If a geometry is permanently discarded and no mesh uses it, call `geometry.dispose()` to release GPU buffers. Do not dispose shared geometry while other meshes still need it.

```js
scene.remove(oldMesh);
oldMesh.geometry.dispose(); // only if this geometry is no longer shared
```

Material and texture disposal are separate operations. A geometry does not own or automatically dispose the material attached to a mesh.

## Exercises

1. Which object should you move if you want one sphere to shift but keep its shape data shared?
2. What is the trade-off when you increase the segment counts of a sphere?
3. Why might a floor plane need a rotation?
4. When is it safe to dispose of a shared geometry?

### Answers

1. Move that sphere's `Mesh` transform, for example `ball.position.x += 1`.
2. The sphere looks smoother, but the geometry has more vertices and triangles to process.
3. `PlaneGeometry` starts in its local XY plane; rotate it around X to place it in the ground's XZ plane.
4. Only after no mesh or other code needs the geometry. If another mesh still uses it, disposing it can break that mesh's rendering.

## Challenge: make a small solar-system model

Create a sphere for a sun and three differently sized planet spheres. Share geometry only where dimensions match. Put each planet in an `Object3D` pivot group, offset it from the origin, and rotate the group to make it orbit. Use materials with different colors.

### Example solution outline

Create a central sun mesh. For each planet, create a pivot group, add the planet mesh as its child, set the child's local X position to its orbit radius, add the pivot to the scene, then animate the pivot's Y rotation. Reuse a geometry only for planets that have the same radius.

## Key takeaways

- Built-in geometries are convenient starting shapes, and their segment counts affect smoothness and cost.
- A mesh supplies a transform while geometry stores shape data.
- Multiple meshes can share geometry and materials.
- Dispose a geometry only when it is truly no longer used.

## References

- [Three.js API: BufferGeometry](https://threejs.org/docs/#api/en/core/BufferGeometry)
- [Three.js API: BoxGeometry](https://threejs.org/docs/#api/en/geometries/BoxGeometry)
- [Three.js API: SphereGeometry](https://threejs.org/docs/#api/en/geometries/SphereGeometry)
- [Three.js API: Mesh](https://threejs.org/docs/#api/en/objects/Mesh)
