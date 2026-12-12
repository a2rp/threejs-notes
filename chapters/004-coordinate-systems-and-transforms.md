# Chapter 004: Coordinate Systems and Transforms

## Goals

Learn how position, rotation, and scale change an object's pose; understand the difference between local and world coordinates; and use vectors and transforms without guessing what each number means.

## The three axes

Three.js represents a point in 3D with three values: `x`, `y`, and `z`. In the usual Three.js convention, positive X points right, positive Y points up, and positive Z points toward you when viewing the origin from the front. A camera can be moved or rotated, so the final image depends on both the object's transform and the camera's transform.

```js
mesh.position.set(2, 1, -3);
```

This places the mesh two scene units to the right, one unit up, and three units in the negative Z direction relative to its parent. Those are not screen pixels. If the object is inside a group, its values are relative to that group.

## Position, rotation, and scale

Every `Object3D` (including a mesh, group, and camera) has a transform:

- **Position** moves it.
- **Rotation** turns it.
- **Scale** changes its size along local axes.

```js
mesh.position.set(1, 0, 0);
mesh.rotation.set(0, Math.PI / 4, 0); // 45 degrees around Y
mesh.scale.set(2, 1, 0.5);
```

Rotation properties are expressed in radians. A full turn is `2 * Math.PI`, a half-turn is `Math.PI`, and a quarter-turn is `Math.PI / 2`. A helper converts degrees when that is easier to read:

```js
const degreesToRadians = (degrees) => degrees * Math.PI / 180;
mesh.rotation.y = degreesToRadians(45);
```

Scale `1` means unchanged size, `2` means twice as large on that axis, and `0.5` means half as large. Negative scale flips an axis and can affect surface orientation; avoid it until you understand the consequences.

## Local coordinates and parent objects

Objects form a hierarchy. A child's transform is relative to its parent. A robot arm can be a child of a robot body; moving the body then carries the arm with it.

```js
const robot = new THREE.Group();
const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
const arm = new THREE.Mesh(armGeometry, armMaterial);

robot.add(body, arm);
arm.position.set(1, 0.5, 0); // relative to robot
scene.add(robot);

robot.position.x = 3; // both body and arm move with the group
```

The `arm.position.x` value is local. Its final world position combines the transforms of the arm and every parent above it. Use `arm.getWorldPosition(targetVector)` when you need the resulting world-space position. Reuse a target vector in a render loop to avoid creating unnecessary temporary objects.

## Transform order matters

Scaling and rotating are not interchangeable. If an object is scaled differently along its axes and then rotated, it may look different from rotating first and applying the scale in another coordinate frame. Three.js composes position, rotation, and scale into a matrix used for rendering.

```js
const worldPosition = new THREE.Vector3();
mesh.getWorldPosition(worldPosition);
console.log(worldPosition.toArray());
```

For ordinary scenes, update `position`, `rotation`, and `scale` directly. Use matrices only when you need precise control, custom transforms, or understand how parent transforms are composed. Setting `matrixAutoUpdate = false` transfers responsibility for updating the matrix to your code.

## Rotation choices

`mesh.rotation` uses Euler angles, which are easy to read for simple rotations. The order of Euler axes can affect the result, and repeated rotations can reach a configuration called gimbal lock. For most beginner scenes, use Euler angles. For smooth orientation interpolation or imported animation, quaternions are often more suitable.

```js
mesh.rotation.order = 'YXZ';
mesh.rotation.y = Math.PI / 2;
```

Do not change the rotation order just to fix an unexplained orientation. First inspect the object's parent, initial orientation, and the coordinate system expected by a loaded model.

## Rotate around a pivot

To rotate an object around a hinge, place it in a group and offset the child away from the group's origin. Rotate the parent group; the child then moves around the pivot.

```js
const hinge = new THREE.Group();
const door = new THREE.Mesh(doorGeometry, doorMaterial);
door.position.x = 0.5; // move door so its left edge is at the pivot
hinge.add(door);
scene.add(hinge);

hinge.rotation.y = Math.PI / 4;
```

This pattern is useful for doors, wheels, solar systems, and articulated characters.

## Exercises

1. What does `mesh.position.set(0, 2, 0)` do in the usual coordinate convention?
2. What is the radian value for 90 degrees?
3. If a child is at local X=1 and its parent moves to world X=4, what is the child's world X if there are no rotations or scales?
4. Why can a group be useful as a pivot?

### Answers

1. It moves the mesh two units upward relative to its parent.
2. `Math.PI / 2` radians.
3. X=5, because the parent contributes 4 units and the child contributes 1 local unit.
4. Rotating the group turns the child around the group's origin, which can act as a hinge or pivot.

## Challenge: build a hinged panel

Create a `Group`, add a box mesh as a door or panel, offset the mesh so one edge sits at the group's origin, and rotate the group when a button is clicked. Try a positive and negative Y rotation and describe the direction of motion.

### Example solution

```js
const pivot = new THREE.Group();
const panel = new THREE.Mesh(
  new THREE.BoxGeometry(1, 2, 0.1),
  new THREE.MeshStandardMaterial({ color: 0x7799bb }),
);
panel.position.x = 0.5;
pivot.add(panel);
scene.add(pivot);

button.addEventListener('click', () => {
  pivot.rotation.y = pivot.rotation.y === 0 ? Math.PI / 3 : 0;
});
```

The exact visible direction depends on the camera and coordinate orientation. Test it in the scene rather than assuming screen-left and world-positive-X are identical.

## Key takeaways

- Position, rotation, and scale form an object's transform.
- Rotations use radians, and scale is relative to the original size.
- Child transforms are local to their parent; world position includes all ancestors.
- Groups make useful pivots and let related objects move together.

## References

- [Three.js API: Object3D](https://threejs.org/docs/#api/en/core/Object3D)
- [Three.js API: Vector3](https://threejs.org/docs/#api/en/math/Vector3)
- [Three.js Manual: Scene Graph](https://threejs.org/manual/pages/scenegraph.html)
