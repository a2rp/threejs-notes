# Chapter 021: Text and Fonts

## Goals

Choose between HTML and 3D text, load a font for `TextGeometry`, center and style extruded text, and understand the performance and accessibility trade-offs.

## Decide where text belongs

Most interface text should remain HTML. HTML is selectable, searchable, responsive, and available to screen readers. Use 3D text when the text itself is part of the modeled scene—such as a sign, title object, or label that must rotate with a product.

You can also position ordinary HTML over a 3D scene, which is often a good compromise for readable labels and accessible controls. Chapter 026 covers aligning HTML to 3D points.

## TextGeometry is an addon

`TextGeometry` and `FontLoader` are optional addons. Load a compatible JSON font file, then build geometry from the loaded font. Store font assets at a predictable URL and handle loading errors.

```js
import { FontLoader } from 'three/addons/loaders/FontLoader.js';
import { TextGeometry } from 'three/addons/geometries/TextGeometry.js';

const fontLoader = new FontLoader();
const font = await fontLoader.loadAsync('/fonts/helvetiker_regular.typeface.json');

const geometry = new TextGeometry('Hello 3D', {
  font,
  size: 0.6,
  depth: 0.12,
  curveSegments: 8,
  bevelEnabled: false,
});
geometry.computeBoundingBox();
geometry.center();

const textMesh = new THREE.Mesh(
  geometry,
  new THREE.MeshStandardMaterial({ color: 0xffcc55 }),
);
scene.add(textMesh);
```

Parameter names can evolve; check the installed release's `TextGeometry` documentation. Older examples may use a property named `height`; current docs use `depth` in many releases. Follow the version you installed rather than mixing examples.

## Center and position the text

Text is built from glyph outlines, so its origin may not match the visual center. `geometry.center()` computes a bounding box and translates the vertices so the geometry is centered around the origin. If the text needs a specific baseline or left alignment, use its bounding box and position it deliberately instead.

```js
geometry.computeBoundingBox();
const bounds = geometry.boundingBox;
const width = bounds.max.x - bounds.min.x;
textMesh.position.x = -width / 2;
```

This left-aligns the geometry relative to its width if the shape's minimum X is zero. For more complicated transforms, calculate the desired offset from both `min` and `max` values.

## Depth, curves, and bevels

Increasing `curveSegments` smooths curved glyph edges but creates more polygons. `depth` extrudes the text along its local Z direction. Bevels soften the sharp edge, but add geometry and can make small text harder to read.

Use a size that remains legible from the actual camera distance. Tiny beveled text may look attractive in the editor but shimmer or become unreadable on a phone. Use simple material and lighting settings until the shape is clear.

## Dynamic labels

If the text changes often, rebuilding extruded geometry repeatedly can be expensive. Consider HTML text, a canvas texture, or a small set of reusable text meshes. If you rebuild geometry, dispose the old geometry when it is no longer used.

```js
scene.remove(oldTextMesh);
oldTextMesh.geometry.dispose();
oldTextMesh.material.dispose();
```

Only dispose a material if it is not shared by another object. A text mesh's geometry and material have separate lifecycles.

## Accessibility and readability

3D text can be occluded, rotated away from the viewer, or rendered too small. Do not put essential instructions or controls only into 3D geometry. Provide a text alternative in the DOM, maintain contrast, and test zoom and responsive layouts.

Text labels embedded in a model should complement a semantic page structure. A screen-reader user should receive the same essential information and controls without needing to inspect the canvas visually.

## Exercises

1. Which should normally hold a form label: HTML or `TextGeometry`?
2. What does `geometry.center()` help with?
3. What is the trade-off when increasing `curveSegments`?
4. Why might frequently rebuilding 3D text be inefficient?

### Answers

1. HTML, because it is semantic, selectable, responsive, and accessible to assistive technology.
2. It translates the geometry so its bounding-box center is at the origin, making placement easier.
3. Curves become smoother, but the geometry gains more vertices and triangles.
4. New geometry consumes CPU/GPU resources and the old geometry remains allocated until it is disposed when no longer used.

## Challenge: create an accessible 3D title

Create a 3D title that rotates slowly beside a model. Add an equivalent HTML heading and make sure reduced-motion users can pause or disable the rotation. Keep the title readable at narrow viewport sizes.

### Example solution outline

Load the font once, construct the title geometry once, center it, and add it to the scene. Put a semantic `<h1>` in the page for the same content. Use a Play/Pause control and respect `prefers-reduced-motion` by starting with a static view when requested. Test the title and HTML heading on desktop and mobile layouts.

## Key takeaways

- Use HTML for most interface text and 3D text only when spatial appearance matters.
- `FontLoader` and `TextGeometry` are optional addons and require font assets.
- Geometry bounds help center and align text precisely.
- Keep essential content accessible outside the canvas and manage rebuilt geometry.

## References

- [Three.js API: TextGeometry](https://threejs.org/docs/pages/TextGeometry.html)
- [Three.js API: FontLoader](https://threejs.org/docs/pages/FontLoader.html)
- [Three.js Manual: Align HTML Elements to 3D](https://threejs.org/manual/pages/align-html-elements-to-3d.html)
- [MDN: ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)
