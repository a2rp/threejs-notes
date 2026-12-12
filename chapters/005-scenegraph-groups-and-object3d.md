# Chapter 005: Scene Graph, Groups, and Object3D

## Goals

Understand how Three.js organizes objects into a hierarchy, use groups to move related parts together, and find or update objects without turning application code into a pile of unrelated variables.

## A scene is a tree

Three.js objects are arranged in a scene graph: a tree of parent and child objects. `Scene` is usually the root. A mesh may be a child of a `Group`, which is a child of the scene. A child inherits the transform of each ancestor.

```text
Scene
└── Car Group
    ├── Body Mesh
    ├── Front Wheel Mesh
    └── Rear Wheel Mesh
```

Move or rotate the car group and all three meshes move together. The wheel's own position is still useful for placement relative to the car. This hierarchy is the same idea as a folder tree, except parents also affect child transforms.

## Group related objects

`THREE.Group` is an `Object3D` intended to collect children. It is useful for vehicles, characters, furniture, solar-system models, and any object assembled from multiple meshes.

```js
const car = new THREE.Group();
const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
const wheelA = new THREE.Mesh(wheelGeometry, wheelMaterial);
const wheelB = new THREE.Mesh(wheelGeometry, wheelMaterial);

wheelA.position.set(-1, -0.4, 0.7);
wheelB.position.set(1, -0.4, 0.7);
car.add(body, wheelA, wheelB);
scene.add(car);

car.position.set(2, 0, -1);
car.rotation.y = Math.PI / 6;
```

The wheel positions are in the car's local coordinate system. Avoid putting every mesh directly into the scene if those pieces conceptually belong together.

## The common Object3D interface

`Mesh`, `Group`, `Scene`, cameras, and many lights inherit from `Object3D`. That shared base provides properties and methods such as `position`, `rotation`, `scale`, `add`, `remove`, `traverse`, and `getWorldPosition`.

```js
const assembly = new THREE.Group();
assembly.name = 'displayAssembly';
assembly.add(mesh);
scene.add(assembly);

console.log(mesh.parent === assembly); // true
console.log(assembly.children.length); // 1
```

`add` reparents an object. An object can have one parent at a time. If you add it to a new parent, it is removed from its previous parent. If you need the same geometry in two places, create two meshes that share the geometry and material rather than trying to parent one mesh twice.

```js
scene.remove(assembly); // removes this branch from the rendered scene
assembly.clear();       // removes all direct children from the group
```

Removing an object does not automatically free its GPU resources. If geometry or textures are no longer needed, dispose of them when their ownership and reuse are clear; Chapter 034 covers this lifecycle.

## Traverse and find objects

For imported models, you may not have a JavaScript variable for every mesh. Give important objects names in the authoring tool or inspect the loaded hierarchy. `traverse` visits the object and its descendants.

```js
model.traverse((object) => {
  if (object.isMesh) {
    object.castShadow = true;
    object.receiveShadow = true;
  }
});
```

`getObjectByName` can find the first descendant with a matching name:

```js
const handle = model.getObjectByName('DoorHandle');
if (handle) handle.visible = false;
```

Names are convenient for small scenes, but repeated lookup by string can become fragile. For application logic, keep explicit references when creating objects, or build a typed map of important parts when loading a model. Names must be unique if your code expects a specific result.

## Local and world transforms in a hierarchy

The `position` of a child is not its final world position. A parent's rotation and scale affect it too. For example, if a group rotates, a child offset along local X may move around the group's origin. Use `getWorldPosition` when another system needs a world-space point.

```js
const worldPoint = new THREE.Vector3();
mesh.getWorldPosition(worldPoint);
console.log(worldPoint);
```

Three.js updates world matrices as part of normal rendering. If you change transforms and immediately query world values before a render, call `scene.updateMatrixWorld(true)` when appropriate. Do not force matrix updates on every object every frame without a reason; measure first.

## Scene graph design tips

- Use groups to express ownership and shared motion, not just to make the hierarchy deeper.
- Keep static parts together when it makes them easier to position or hide.
- Give meaningful names to objects that other code needs to locate.
- Avoid repeatedly searching the whole hierarchy inside an animation loop; cache references.
- Remember that materials and geometries may be shared by several meshes. Disposing a shared resource affects every mesh that uses it.

## Exercises

1. Can a mesh have two parents at the same time?
2. If a child is at local `(1, 0, 0)` and its parent rotates by 90 degrees around Y, will the child still be at the same world position?
3. What does `model.traverse(callback)` visit?
4. Why does `scene.remove(mesh)` not necessarily free all GPU memory?

### Answers

1. No. An `Object3D` has one parent. Adding it elsewhere reparents it.
2. No. The parent's rotation changes the direction of the child's local offset, so its world position changes.
3. It visits the object on which it is called and its descendants, allowing code to inspect or update the hierarchy.
4. Removing an object changes scene membership, but geometry, materials, and textures may still be referenced elsewhere and require explicit disposal when truly unused.

## Challenge: build a lamp assembly

Create a `Group` for a desk lamp, then add a base, a stem, and a shade as separate meshes. Position the children in the group's local space. Rotate the group and confirm every part moves together. Then add a nested group for the arm so you can bend the arm without moving the base.

### Example solution outline

Create `lamp`, `arm`, and three meshes. Add the base to `lamp`; add the stem and `arm` to `lamp`; add the shade to `arm`. Place the shade relative to the arm. Rotating `arm` changes the shade position while leaving the base still. Rotating `lamp` moves the complete assembly.

## Key takeaways

- A scene graph is a parent-child tree, and children inherit ancestor transforms.
- `Group` organizes parts that should move, rotate, or hide together.
- `Object3D` provides shared hierarchy and transform behavior.
- Reparenting, resource disposal, and local-versus-world coordinates are distinct operations.

## References

- [Three.js Manual: Scene Graph](https://threejs.org/manual/pages/scenegraph.html)
- [Three.js API: Object3D](https://threejs.org/docs/#api/en/core/Object3D)
- [Three.js API: Group](https://threejs.org/docs/#api/en/objects/Group)
