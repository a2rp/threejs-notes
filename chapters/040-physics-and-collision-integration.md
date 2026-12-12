# Chapter 040: Physics and Collision Integration

## What you will learn

Three.js draws 3D scenes; it does not provide a full rigid-body physics simulation. To make objects fall, collide, roll, or obey forces, pair Three.js with a physics library such as Rapier, Cannon, or another engine. The physics world calculates motion, and Three.js displays a visual representation of that motion.

By the end, you will be able to:

- distinguish a visual mesh from its physics body and collider;
- choose simple collision shapes rather than colliding every rendered triangle;
- synchronize a fixed-step physics simulation with a variable-rate render loop;
- map physics transforms to Three.js objects;
- understand collision events, interpolation, and cleanup responsibilities.

## 1. Keep rendering and physics responsibilities separate

The visual scene graph contains meshes, materials, lights, and cameras. A physics engine owns rigid bodies, colliders, joints, forces, and contact information. These objects have related positions, but they are not the same object.

| Three.js | Physics engine |
| --- | --- |
| `Mesh` displays geometry and material | Rigid body stores position, orientation, velocity, and body type |
| `BufferGeometry` describes visible triangles | Collider describes a collision volume |
| Scene graph organizes visual objects | Physics world advances simulation and detects contacts |

One visible object can be represented by one physics body with one or more simple colliders. A detailed model might use thousands of triangles for appearance but a box, capsule, or convex hull for collision. Simpler colliders are usually faster and easier to tune.

Three common body roles:

- **Dynamic:** affected by forces, gravity, and contacts.
- **Fixed/static:** does not move, such as a floor or wall.
- **Kinematic:** moved by application code while interacting with dynamic bodies according to the physics engine's rules.

Exact names and APIs vary by physics library. Read the chosen engine's current documentation and keep its version compatible with the examples you use.

## 2. Create matching visual and physics objects

The following is a conceptual Rapier-style setup. Rapier's JavaScript API is separate from Three.js and must be installed and initialized according to its official setup guide.

```js
// Conceptual setup; import and initialize your selected physics engine first.
const world = createPhysicsWorld({ gravity: { x: 0, y: -9.81, z: 0 } });

const floorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(20, 0.2, 20),
  new THREE.MeshStandardMaterial({ color: "#6b7280" }),
);
floorMesh.position.y = -0.1;
scene.add(floorMesh);

const floorBody = world.createFixedBody({ position: [0, -0.1, 0] });
world.createBoxCollider(floorBody, [10, 0.1, 10]);

const boxMesh = new THREE.Mesh(
  new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshStandardMaterial({ color: "#e98b3a" }),
);
boxMesh.position.y = 3;
scene.add(boxMesh);

const boxBody = world.createDynamicBody({ position: [0, 3, 0] });
world.createBoxCollider(boxBody, [0.5, 0.5, 0.5]);
```

Those `createPhysicsWorld` helpers describe the mapping and are not literal Three.js methods. Replace them with the API of your selected physics package. In many engines a box collider takes half-extents, so a one-unit-wide box uses `0.5` in each direction. Confirm units and shape conventions in the package documentation.

Keep the coordinate system and scale consistent. If you choose one Three.js unit to represent one meter, build the model and physics world around that convention. Extremely tiny or huge values can cause numerical problems depending on the physics engine.

## 3. Advance physics with a fixed timestep

Rendering frames arrive at varying intervals. Physics solvers are generally more stable when advanced in fixed-sized steps. An accumulator lets the render loop perform zero, one, or several physics updates before drawing:

```js
const fixedStep = 1 / 60;
const maxFrameDelta = 0.1;
let accumulator = 0;
let previousTime = performance.now();

function animate(now) {
  const frameDelta = Math.min((now - previousTime) / 1000, maxFrameDelta);
  previousTime = now;
  accumulator += frameDelta;

  while (accumulator >= fixedStep) {
    physicsWorld.step(fixedStep);
    accumulator -= fixedStep;
  }

  copyBodyTransformToMesh(boxBody, boxMesh);
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

`physicsWorld.step` and `copyBodyTransformToMesh` are placeholders for your physics library's API. Some libraries configure a timestep on the world and take no argument; others expose a different stepping interface. Use the library's documented fixed-step pattern.

If the render loop slows down, the accumulator may request many physics updates at once. The example clamps a long frame delay; a production simulation may also cap the number of catch-up steps and decide whether to discard excess time. This trades perfect wall-clock synchronization for responsiveness. Document and test the behavior that fits your project.

## 4. Copy transforms and smooth between physics steps

After each fixed step, copy the body's translation and rotation to the matching mesh. Avoid applying gravity separately to the visual mesh: the physics engine already owns that motion.

```js
function copyBodyTransformToMesh(body, mesh) {
  const position = body.translation();
  const rotation = body.rotation();

  mesh.position.set(position.x, position.y, position.z);
  mesh.quaternion.set(rotation.x, rotation.y, rotation.z, rotation.w);
}
```

The exact getters and types depend on the physics library. The mesh's local scale can remain controlled by the visual scene, but avoid introducing parent transforms that make the physics world and rendered world disagree.

When rendering faster than the physics timestep, the visual object may appear to step between physics states. Many engines support interpolation or let you blend between the previous and current simulation transforms using `alpha = accumulator / fixedStep`. Interpolate positions linearly and rotations with quaternion spherical interpolation (`slerp`), not by independently averaging quaternion components. Use the engine's supported interpolation API if available.

## 5. Collision shapes, events, and picking

Collision detection answers whether physics colliders overlap or contact. `Raycaster` answers which visible geometry a screen-space ray intersects. They solve different problems. Use a physics ray query for gameplay rules that must agree with colliders; use Three.js raycasting for visual selection when that is the intended behavior.

Collision events can trigger sounds, scores, particles, or UI updates. Keep the event response lightweight and avoid creating many new geometries or materials for every contact. If you spawn a visual effect, give it a lifetime and dispose its owned resources when finished.

Choose collider shapes that fit the interaction:

- boxes for crates and rooms;
- spheres for balls;
- capsules for characters;
- convex shapes for simple irregular objects;
- triangle meshes for static detailed environments only when necessary.

Dynamic triangle-mesh colliders can be expensive or restricted by a library. A compound collider made from a few simple shapes is often a better gameplay approximation.

## 6. Character controllers and moving objects

A character is not just a falling rigid body. It needs input, a collision shape, movement constraints, slopes, steps, and ground detection. Many engines provide a character controller or scene-query utilities. Prefer those tested helpers over writing collision response from scratch.

For a moving platform or door, a kinematic body is often more appropriate than teleporting a dynamic body each frame. Kinematic motion must still use the physics engine's intended API so dynamic objects can respond to it. Teleporting a collider without updating the physics broad phase may also lead to stale collision results in some engines.

## 7. Cleanup and debugging

When an object is removed, remove its collider and body from the physics world using that engine's API. Also remove and dispose the Three.js mesh resources that your component owns. Keep IDs or handles that connect each visual object to its physics body, and remove those mappings at the same time.

Debugging a physics mismatch is easier when you can see the collision shapes. Many physics packages provide a debug renderer; alternatively, draw simple wireframe shapes from the collider dimensions. Compare body transforms, collider scale, origin/pivot, and unit conventions. Do not make the visible mesh double as the collider without checking its dimensions and origin.

## Exercises (with answers)

### 1. Which object should receive gravity?

Should you lower both the mesh and its rigid body in your animation function?

**Answer:** No. Apply gravity in the physics simulation and copy the resulting body transform to the mesh. Moving both independently causes the visual and collision states to diverge.

### 2. A static floor has thousands of triangles. What is a better first collider?

**Answer:** A simple fixed box or plane collider that matches the floor's dimensions. Reserve detailed mesh colliders for cases that need them and that the selected engine supports efficiently.

### 3. Why use a fixed timestep?

**Answer:** It makes the simulation more consistent across variable render frame rates and helps the solver behave predictably. The render loop can run zero or multiple physics steps per frame using an accumulator.

### 4. Does Three.js Raycaster detect physics contact?

**Answer:** No. It intersects rendered Three.js objects. Use the physics engine's collision queries for rules that must match physics colliders.

## Challenge: drop and reset boxes

Create a floor and a button that spawns boxes above it. Each box should have a visible mesh and a matching dynamic body/collider. Use a fixed timestep, synchronize transforms, and provide a reset button that removes all spawned bodies and their owned visual resources.

**Suggested solution checklist:**

1. Choose and install a physics library; read its JavaScript setup and timestep docs.
2. Use consistent units and simple floor/box colliders.
3. Store each mesh/body pair in a collection so they can be updated and removed together.
4. Step the physics world with a fixed-step accumulator and copy transforms after stepping.
5. On reset, remove physics objects through the library API, remove meshes, and dispose only owned geometry/material resources.
6. Add a debug visualization and compare collider positions with the visible boxes.

## Key takeaways

- Three.js renders; a separate physics engine simulates bodies, contacts, and forces.
- Keep physics bodies/colliders separate from visual meshes and map them explicitly.
- Use simple collider shapes and a consistent unit scale.
- Advance simulation at a fixed timestep and synchronize transforms after stepping.
- Use physics queries for gameplay contacts and Three.js raycasting for visual selection.

## References

- [Rapier JavaScript: Getting Started](https://rapier.rs/docs/user_guides/templates/getting_started_js/)
- [Rapier JavaScript: Rigid Bodies](https://rapier.rs/docs/user_guides/javascript/rigid_bodies/)
- [Rapier: Integration Parameters and Time Stepping](https://rapier.rs/docs/user_guides/javascript/integration_parameters/)
- [Three.js API: Raycaster](https://threejs.org/docs/pages/Raycaster.html)
