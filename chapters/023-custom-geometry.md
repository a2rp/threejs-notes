# Chapter 023: Custom Geometry

## Goals

Create a custom 2D outline, turn it into a flat or extruded mesh, build a tube along a 3D curve, and decide when to use a built-in geometry versus raw vertex buffers.

## Start with a curve or shape

Custom geometry does not always require writing every vertex by hand. Three.js can construct geometry from paths and profiles. Use `Shape` for a 2D outline, `ShapeGeometry` for a flat polygon, and `ExtrudeGeometry` to give the outline depth.

```js
const shape = new THREE.Shape();
shape.moveTo(-1, -0.7);
shape.lineTo(1, -0.7);
shape.lineTo(0.6, 0.7);
shape.lineTo(-0.6, 0.7);
shape.closePath();

const geometry = new THREE.ExtrudeGeometry(shape, {
  depth: 0.25,
  bevelEnabled: false,
  curveSegments: 8,
});

const badge = new THREE.Mesh(
  geometry,
  new THREE.MeshStandardMaterial({ color: 0xe59d3f }),
);
scene.add(badge);
```

The shape is defined in 2D and extruded along the geometry's depth direction. Add holes with `shape.holes` when the outline requires them. Check winding and shape conventions if a face is missing.

## Curves and tubes

`Curve` classes represent paths that can be sampled into points. `CatmullRomCurve3` passes through a set of 3D control points and is useful for a smooth route. `TubeGeometry` creates a surface around a curve.

```js
const path = new THREE.CatmullRomCurve3([
  new THREE.Vector3(-2, 0, 0),
  new THREE.Vector3(-1, 1, 0),
  new THREE.Vector3(1, 1, 0),
  new THREE.Vector3(2, 0, 0),
]);

const tubeGeometry = new THREE.TubeGeometry(path, 64, 0.08, 8, false);
const tube = new THREE.Mesh(
  tubeGeometry,
  new THREE.MeshStandardMaterial({ color: 0x55aaff }),
);
scene.add(tube);
```

The tube's segment count controls how many divisions follow the curve; the radial segment count controls the tube's cross-section. More segments improve smoothness but add triangles. If the curve changes frequently, rebuilding `TubeGeometry` each frame may be expensive; use a dynamic buffer or another representation and measure.

## Lathe a profile

`LatheGeometry` revolves a 2D profile around the Y axis. It is useful for vases, cups, columns, and simple turned objects.

```js
const profile = [
  new THREE.Vector2(0.3, -1),
  new THREE.Vector2(0.5, -0.7),
  new THREE.Vector2(0.65, 0),
  new THREE.Vector2(0.4, 0.8),
  new THREE.Vector2(0.3, 1),
];

const vaseGeometry = new THREE.LatheGeometry(profile, 32);
const vase = new THREE.Mesh(vaseGeometry, material);
scene.add(vase);
```

The profile's X values describe distance from the axis, and Y values describe height. The number of segments controls how smoothly the profile revolves.

## When to use BufferGeometry

Use raw `BufferGeometry` when the shape is procedural, data-driven, or not represented by an existing curve or primitive. Chapter 009 covered positions, indices, normals, and UVs. As you build custom surfaces, keep those attributes consistent:

- Every position must have three components.
- Every UV must have two components per vertex if the material uses UV mapping.
- Indices must refer to existing vertices and form complete triangles.
- Normals must match the intended smooth or flat appearance.
- Bounds should reflect changed geometry if culling or other systems use them.

For example, a terrain grid can calculate each vertex height from a height function. Adjacent grid cells should share vertices through an index buffer. Avoid generating a separate mesh per grid cell unless the application needs independent objects.

## Holes, bevels, and shape complexity

Extruded shapes can include holes and bevels, but complex self-intersecting outlines may triangulate badly. Keep outlines simple and valid. When an extrusion looks wrong, inspect the 2D path, its winding, and the generated faces before adjusting material settings.

Bevels add geometry around edges. They can soften a manufactured object but are not free. Start with bevels disabled, verify the shape, then add small bevels if they improve the final silhouette.

## Geometry updates and cleanup

Most helper geometries are generated once and then treated as static. If you replace a geometry, dispose of the old one when no other mesh uses it. If geometry must change continuously, update existing buffers when practical and set the relevant attributes' `needsUpdate` flag.

```js
const oldGeometry = mesh.geometry;
mesh.geometry = createUpdatedGeometry();
oldGeometry.dispose(); // only if it is no longer shared
```

## Exercises

1. Which geometry class turns a 2D outline into a solid with depth?
2. What does `TubeGeometry` follow?
3. In a lathe profile, what do the X and Y values represent?
4. Why should you inspect a custom shape's winding and outline if extrusion faces are missing?

### Answers

1. `ExtrudeGeometry`.
2. A 3D curve such as `CatmullRomCurve3`.
3. X is the radius from the revolution axis; Y is the profile's height.
4. Invalid or self-intersecting paths and incorrect winding can prevent expected triangulation; a material setting cannot repair the underlying outline.

## Challenge: design a custom road sign

Create a sign shape with a distinctive outline, extrude it slightly, and add a tube or simple mesh for its post. Put readable HTML or 3D text on the front. Make the sign geometry reusable for several instances.

### Example solution outline

Define a simple `Shape` using lines and curves, create an `ExtrudeGeometry` with a shallow depth and no bevel, and build one shared geometry. Create a separate mesh for each sign so each can have its own position and rotation. Use an HTML overlay for the message if selectable text and accessibility are more important than embedding it in the 3D mesh.

## Key takeaways

- Curves, shapes, extrusions, tubes, and lathes provide convenient custom geometry paths.
- Raw BufferGeometry is useful when the shape is generated from data or a formula.
- Segment counts, bevels, and repeated rebuilds have measurable geometry costs.
- Validate outlines and manage geometry disposal when replacing shapes.

## References

- [Three.js API: Shape](https://threejs.org/docs/#api/en/extras/core/Shape)
- [Three.js API: ExtrudeGeometry](https://threejs.org/docs/#api/en/geometries/ExtrudeGeometry)
- [Three.js API: TubeGeometry](https://threejs.org/docs/#api/en/geometries/TubeGeometry)
- [Three.js API: LatheGeometry](https://threejs.org/docs/#api/en/geometries/LatheGeometry)
