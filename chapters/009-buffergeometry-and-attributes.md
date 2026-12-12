# Chapter 009: BufferGeometry and Attributes

## Goals

Learn how custom shapes are stored as vertex attributes, create a surface from a small position array, understand triangle indices and normals, and recognize how UV coordinates attach an image to geometry.

## A geometry is a set of attributes

`BufferGeometry` stores data in named attributes. The most common attribute is `position`: a sequence of 3D points. A GPU-friendly typed array stores the values compactly, and an attribute's `itemSize` tells Three.js how many numbers belong to one vertex.

For example, six numbers with `itemSize: 3` represent two 3D positions:

```js
const positions = new Float32Array([
  0, 0, 0,
  1, 0, 0,
]);
geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
```

Other common attributes include `normal` (surface direction used for lighting), `uv` (2D texture coordinates), and `color` (per-vertex color). The attribute arrays must agree on how many vertices they describe.

## Make a custom rectangle

Four positions can describe the corners of a rectangle. Two triangles form the surface. Indices tell the GPU which three vertices make each triangle:

```js
const geometry = new THREE.BufferGeometry();

const positions = new Float32Array([
  -1, -1, 0, // vertex 0: bottom-left
   1, -1, 0, // vertex 1: bottom-right
   1,  1, 0, // vertex 2: top-right
  -1,  1, 0, // vertex 3: top-left
]);

geometry.setAttribute(
  'position',
  new THREE.BufferAttribute(positions, 3),
);
geometry.setIndex([0, 1, 2, 0, 2, 3]);
geometry.computeVertexNormals();

const material = new THREE.MeshStandardMaterial({ color: 0x42a5f5 });
const panel = new THREE.Mesh(geometry, material);
scene.add(panel);
```

The first triangle uses vertices 0, 1, and 2; the second uses 0, 2, and 3. An indexed geometry reuses the same corner vertices rather than storing duplicates for each triangle.

## Triangle winding and visible sides

The order of the three indices is called winding. It determines which direction the front of the triangle faces. With the vertices above, the order is counter-clockwise when viewed from positive Z, so the front faces toward the camera at positive Z. Reversing the order makes the front face point the other way.

Three.js materials normally render front-facing triangles. If a surface vanishes from one side, check its winding and normals before setting `side: THREE.DoubleSide`. Double-sided drawing can be appropriate for thin sheets such as leaves, but it can also hide a geometry mistake and add rendering cost.

## Normals make lighting work

A normal is a direction perpendicular to a surface. Light-reactive materials use normals to calculate shading. The example calls `computeVertexNormals()` to derive normals from triangle faces. Shared vertices can cause adjacent faces to appear smoothly blended; for a hard-edged box, the geometry needs separate vertices at edges or flat shading so each face keeps its own normal.

If you edit the position array after it has been uploaded, set `positionAttribute.needsUpdate = true`. Recompute normals if the shape changed and update bounding information if code uses bounds for culling or collision checks.

```js
const positionAttribute = geometry.getAttribute('position');
positionAttribute.setZ(0, 0.25);
positionAttribute.needsUpdate = true;
geometry.computeVertexNormals();
geometry.computeBoundingSphere();
```

For frequent deformations, plan the buffer updates and profile them. Avoid rebuilding large arrays every frame when a small in-place update is sufficient.

## Add UV coordinates

UVs map an image onto a surface. They are 2D coordinates associated with each vertex. The common range is 0 to 1, but values can repeat or extend beyond that range depending on texture wrapping.

```js
const uvs = new Float32Array([
  0, 0,
  1, 0,
  1, 1,
  0, 1,
]);
geometry.setAttribute('uv', new THREE.BufferAttribute(uvs, 2));
```

The UV array has four pairs because there are four positions. A texture can now use these coordinates to color the rectangle. Texture filtering, color space, and wrapping are covered in Chapter 013.

## Indexed and non-indexed geometry

An indexed geometry stores a vertex once and refers to it multiple times. This is memory-efficient when triangles share vertices. A non-indexed geometry stores a separate vertex for every triangle corner. That can be useful when each face needs a different normal, UV, or color.

Use `geometry.toNonIndexed()` when you deliberately need distinct triangle vertices, but remember that it creates additional data. Choose based on how the surface should shade and map, not only on which representation looks shorter.

## Exercises

1. If a position attribute has 12 numbers and `itemSize` 3, how many vertices does it contain?
2. What do the indices `[0, 1, 2]` describe?
3. What is the purpose of a normal attribute?
4. If a rectangle has four vertices, how many UV pairs does a simple one-texture-per-corner mapping need?

### Answers

1. Four vertices, because each vertex uses three numbers.
2. One triangle made from vertices 0, 1, and 2.
3. It gives lighting calculations the surface direction at a vertex.
4. Four pairs, or eight numeric values, because each vertex has a 2D UV coordinate.

## Challenge: make a two-color flag

Create a rectangle from `BufferGeometry`, add a UV attribute, and apply a texture image. As a second approach, add a per-vertex color attribute with different colors on the left and right edges. Explain why the triangle interpolation creates blended colors between those edges.

### Example solution outline

Reuse the four rectangle positions and index array. Add four UV pairs covering `[0, 1]` in both directions, load a texture, and use a material with that map. For vertex colors, create four RGB triplets, set a `color` attribute with item size 3, and enable the material's `vertexColors` option. The GPU interpolates the vertex attributes across each triangle.

## Key takeaways

- `BufferGeometry` stores positions, normals, UVs, colors, and other per-vertex data.
- Indices define triangle connectivity and vertex winding determines the front side.
- Normals affect light-reactive shading; UVs map textures onto the surface.
- Update GPU attributes deliberately when custom geometry changes.

## References

- [Three.js API: BufferGeometry](https://threejs.org/docs/#api/en/core/BufferGeometry)
- [Three.js API: BufferAttribute](https://threejs.org/docs/#api/en/core/BufferAttribute)
- [Three.js Manual: Custom BufferGeometry](https://threejs.org/manual/pages/custom-buffergeometry.html)
