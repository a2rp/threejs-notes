# Chapter 022: Lines, Points, and Particles

## Goals

Draw simple lines and point clouds, create a particle field with a position buffer, understand point-size limits, and choose line or particle tools that match the desired visual style.

## Draw a line from points

Three.js has separate objects for line strips, independent line segments, and point clouds. Geometry supplies positions; a matching material controls color and appearance.

```js
const points = [
  new THREE.Vector3(-2, 0, 0),
  new THREE.Vector3(-1, 1, 0),
  new THREE.Vector3(0, 0, 0),
  new THREE.Vector3(1, 1, 0),
  new THREE.Vector3(2, 0, 0),
];

const geometry = new THREE.BufferGeometry().setFromPoints(points);
const material = new THREE.LineBasicMaterial({ color: 0xff8844 });
const curveLine = new THREE.Line(geometry, material);
scene.add(curveLine);
```

`Line` connects consecutive vertices as one path. `LineLoop` connects the final point back to the first. `LineSegments` treats each pair of positions as an independent segment. These are useful for grids, outlines, paths, and simple diagrams.

## Line thickness

The standard WebGL line pipeline does not reliably support arbitrary wide line widths across browsers and devices. `LineBasicMaterial.linewidth` may be ignored or limited. If you need consistently thick lines, use the official wide-line addons such as `Line2`, `LineGeometry`, and `LineMaterial`, and check their required resolution settings and examples.

For a solid path with volume, a tube geometry following a curve can be more appropriate than a line. It uses triangles and a material, so it can interact with lighting and cast shadows when configured.

## Create a point cloud

`Points` renders a geometry's vertices as screen-facing point sprites. Generate positions in a typed array and add them as a `position` attribute:

```js
const count = 500;
const positions = new Float32Array(count * 3);

for (let index = 0; index < count; index += 1) {
  const offset = index * 3;
  positions[offset] = (Math.random() - 0.5) * 10;
  positions[offset + 1] = (Math.random() - 0.5) * 6;
  positions[offset + 2] = (Math.random() - 0.5) * 10;
}

const geometry = new THREE.BufferGeometry();
geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

const material = new THREE.PointsMaterial({
  color: 0xffffff,
  size: 0.06,
  sizeAttenuation: true,
});

const stars = new THREE.Points(geometry, material);
scene.add(stars);
```

`sizeAttenuation` controls whether perspective affects the apparent size. A large point size can hide the individual points and cover significant screen area. Hardware may impose a maximum point size, so test on actual devices.

## Per-point color and alpha

You can attach a `color` attribute to each point and enable `vertexColors` on the material. The color array has three components per vertex. A texture or alpha map can shape sprites, but blending and depth sorting can introduce artifacts.

```js
const colors = new Float32Array(count * 3);
for (let index = 0; index < count; index += 1) {
  const color = new THREE.Color().setHSL(index / count, 0.8, 0.6);
  color.toArray(colors, index * 3);
}
geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
material.vertexColors = true;
```

If point data changes often, update the existing position array and set its attribute's `needsUpdate` flag. Replacing the whole geometry on each frame is usually unnecessary.

## Animate points

You can animate a whole point cloud by transforming its `Points` object. For per-point movement, update selected positions in the buffer and render the new data. Large clouds may need careful update ranges and profiling.

```js
stars.rotation.y += 0.1 * deltaSeconds;
```

This rotates the complete cloud as one object. It is simple and cheap compared with changing every vertex individually.

## When to use other techniques

- Use `Points` for many small, simple markers or particles.
- Use sprites or instanced meshes when particles need varied shapes, orientation, or richer material behavior.
- Use a mesh for a large marker that must have a stable 3D shape.
- Use a curve or tube when the path itself needs smooth geometry.
- Use a wide-line addon when screen-consistent line width is important.

Avoid creating one separate mesh for every tiny particle if a point cloud or instanced mesh can represent them together.

## Exercises

1. Which object connects consecutive points into a path?
2. Why might `linewidth` not produce a visibly thick line?
3. How many numeric position values are needed for 200 points?
4. Which attribute must be marked for update after changing a position array on the CPU?

### Answers

1. `THREE.Line`.
2. Standard WebGL line widths are limited or ignored on many browser/device combinations.
3. `200 * 3 = 600` numbers.
4. Set `geometry.getAttribute('position').needsUpdate = true` after changing its underlying array.

## Challenge: build a moving star field

Create a field of at least 500 points with different positions and colors. Animate the entire cloud slowly, then add a button that changes the point size. Test whether the chosen size behaves consistently on two different display sizes.

### Example solution outline

Allocate one position array and one color array, fill them once, attach both attributes, and create a single `Points` object. Rotate that object in the animation loop using delta time. Update `PointsMaterial.size` from a button or slider and render. Keep a modest point count and size, then profile before increasing either.

## Key takeaways

- Lines, line segments, and point clouds use dedicated renderable object types.
- `Points` can render many tiny markers using one geometry and material.
- Standard line thickness is limited; wide-line addons or tube geometry may be needed.
- Reuse buffers and profile before increasing particle count or size.

## References

- [Three.js API: Line](https://threejs.org/docs/#api/en/objects/Line)
- [Three.js API: Points](https://threejs.org/docs/#api/en/objects/Points)
- [Three.js API: PointsMaterial](https://threejs.org/docs/#api/en/materials/PointsMaterial)
- [Three.js examples: wide lines](https://threejs.org/examples/#webgl_lines_fat)
