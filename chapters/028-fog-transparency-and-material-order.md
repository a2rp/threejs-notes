# Chapter 028: Fog, Transparency, and Material Order

## Goals

Add distance fog, choose between opaque, cutout, and translucent surfaces, and diagnose common depth-sorting artifacts without reaching first for `renderOrder` or `depthWrite` hacks.

## Add fog to a scene

Fog blends distant objects toward a background color. It can make a scene feel deeper and hide the far clipping boundary, but it does not change object geometry.

```js
scene.background = new THREE.Color(0xa8bfd3);
scene.fog = new THREE.Fog(0xa8bfd3, 8, 30);
```

`near` is the distance where the fog begins and `far` is where it reaches full strength. `FogExp2` uses a density value instead of near/far distances:

```js
scene.fog = new THREE.FogExp2(0xa8bfd3, 0.025);
```

Keep the fog and background colors compatible so the horizon blends smoothly. Fog support depends on material settings; check the material's `fog` property if an object is not affected.

## Opaque, cutout, and translucent surfaces

These are different rendering cases:

- **Opaque:** the default, most efficient, and easiest to sort correctly.
- **Cutout:** a pixel is either kept or discarded using alpha testing; useful for leaves or fences with sharp holes.
- **Translucent:** alpha blending lets background colors show through; useful for glass-like effects but more difficult to sort.

For soft transparency, set `transparent: true` and an opacity value:

```js
const translucent = new THREE.MeshStandardMaterial({
  color: 0x66bbff,
  transparent: true,
  opacity: 0.4,
});
```

This does not simulate physically accurate glass by itself. Realistic transmission involves additional material properties and careful lighting, and can be more expensive.

## Alpha test for hard edges

An alpha map or texture can have transparent pixels. For crisp cutout edges, use `alphaTest` so pixels below a threshold are discarded instead of blended:

```js
const leaves = new THREE.MeshStandardMaterial({
  map: leafColorMap,
  alphaMap: leafAlphaMap,
  alphaTest: 0.5,
  transparent: false,
  side: THREE.DoubleSide,
});
```

Whether the alpha comes from `map` or `alphaMap` depends on the asset and channel layout. Confirm how the texture was authored. For cutouts, avoid enabling full transparency unless the visual requires blended edges.

## Why transparent objects can look wrong

Transparent triangles are usually drawn after opaque objects and sorted approximately by depth. A complex mesh can contain overlapping transparent faces that cannot be sorted perfectly as one object. Intersecting transparent objects, large polygons, and camera movement can reveal sorting artifacts.

`depthWrite: false` is sometimes appropriate for particles or layered effects, but it changes how later objects compare against the depth buffer. It can cause objects behind a transparent surface to show through unexpectedly. `renderOrder` changes ordering but does not solve every geometric sorting problem.

Try these steps before a workaround:

1. Make the surface opaque if translucency is not essential.
2. Use alpha testing for sharp cutouts.
3. Split intersecting transparent surfaces into smaller objects if sorting is the issue.
4. Check face orientation, depth testing, and camera distance.
5. Change `depthWrite` or `renderOrder` only when you understand the intended ordering.

## Double-sided materials and fog

Setting `side: THREE.DoubleSide` makes both sides visible, which can help thin surfaces. For transparent double-sided materials, rendering may require additional passes depending on material settings and renderer behavior. It can cost more. Prefer correct geometry and normals for solid objects.

Fog can obscure distant objects but should not be used as a substitute for fixing clipping or loading. Check that the fog range fits the camera and world scale.

## Exercises

1. What are the two distance values used by `THREE.Fog`?
2. When is alpha testing usually preferable to alpha blending?
3. Why can overlapping transparent meshes appear in the wrong order?
4. What is one risk of `depthWrite: false`?

### Answers

1. The distance where fog starts (`near`) and where it reaches full strength (`far`).
2. For hard-edged holes or cutout surfaces such as leaves and fences.
3. Transparent surfaces are sorted approximately and intersecting geometry may not be ordered correctly at every pixel.
4. Later geometry may ignore depth information from the surface, allowing objects behind it to show through or appear incorrectly.

## Challenge: create a foggy forest clearing

Place several opaque tree trunks and a few leaf-card cutouts in a scene. Add a fog color that matches the background. Compare alpha testing with blended transparency while moving the camera and document which version sorts more reliably.

### Example solution outline

Start with opaque trunk materials and a `Fog` or `FogExp2` that matches the background. For leaves, use an alpha texture and `alphaTest` for sharp edges. Enable double-sided rendering only if the leaf geometry is a thin card that must be visible from both sides. Test the scene from multiple camera positions before deciding whether any transparent blending is necessary.

## Key takeaways

- Fog blends distant surfaces toward a color and should match the background.
- Opaque, cutout, and blended transparency have different rendering behavior.
- Transparent sorting is approximate; `depthWrite` and `renderOrder` are not universal fixes.
- Prefer alpha testing for crisp cutouts and keep geometry simple.

## References

- [Three.js API: Fog](https://threejs.org/docs/#api/en/scenes/Fog)
- [Three.js API: FogExp2](https://threejs.org/docs/#api/en/scenes/FogExp2)
- [Three.js Manual: Transparency](https://threejs.org/manual/pages/transparency.html)
- [Three.js API: Material](https://threejs.org/docs/#api/en/materials/Material)
