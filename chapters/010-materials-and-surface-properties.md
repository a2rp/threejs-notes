# Chapter 010: Materials and Surface Properties

## Goals

Choose a material based on the look you need, understand how color and light interact, configure transparency carefully, and reuse material instances without accidental shared changes.

## Geometry versus material

Geometry describes a surface's points and connections. A material describes how the renderer should draw that surface: its base color, response to light, texture maps, side visibility, and other properties. A `Mesh` combines the two.

```js
const geometry = new THREE.SphereGeometry(0.8, 32, 24);
const material = new THREE.MeshStandardMaterial({
  color: 0x3b82f6,
  roughness: 0.55,
  metalness: 0.1,
});
const ball = new THREE.Mesh(geometry, material);
scene.add(ball);
```

This material reacts to lights, so a dark scene with no suitable light can make the sphere appear black. Materials are not paints that emit light by default; they describe how incoming light interacts with a surface.

## Choose the right material

- `MeshBasicMaterial` displays a color or map without lighting. Use it for unlit labels, simple diagrams, or debugging.
- `MeshStandardMaterial` uses a physically based metallic/roughness model and is a good general-purpose choice for lit objects.
- `MeshPhysicalMaterial` extends the standard model with additional surface effects such as clearcoat, sheen, transmission, and thickness. Use these only when the effect needs them; some options cost more to render.
- `LineBasicMaterial` is for line objects, while `PointsMaterial` is for point sprites.

Start simple. A more complex material cannot compensate for poor lighting, inappropriate textures, or an unclear art direction.

## Roughness and metalness

For `MeshStandardMaterial`, `roughness` ranges from 0 (smooth, sharp highlights) to 1 (rough, broad/diffuse highlights). `metalness` ranges from 0 (non-metal) to 1 (metal). Most everyday materials are non-metallic; a metal should reflect its environment and can look dull without something to reflect.

```js
const plastic = new THREE.MeshStandardMaterial({
  color: 0xe04f5f,
  roughness: 0.35,
  metalness: 0,
});

const brushedMetal = new THREE.MeshStandardMaterial({
  color: 0x8b939d,
  roughness: 0.6,
  metalness: 0.85,
});
```

The exact appearance also depends on lights, environment maps, exposure, and color management. Tune these properties in context rather than judging them against a blank scene.

## Material options and maps

Materials can use maps for color, roughness, metalness, normal detail, and more. Each map has its own meaning and color-space expectations, covered in Chapter 013. A base color can be provided as a hex number or a `THREE.Color`.

```js
const material = new THREE.MeshStandardMaterial({
  color: new THREE.Color('#6dbb75'),
  roughness: 0.8,
  metalness: 0,
  flatShading: false,
});
```

Changing a property on a material updates every mesh sharing that material. Share a material when objects should look the same; clone it when one object needs independent settings.

```js
const highlightMaterial = baseMaterial.clone();
highlightMaterial.color.set('#ffcc33');
```

## Transparency and side settings

For simple opacity, set `transparent: true` and an opacity between 0 and 1. Transparent surfaces can sort imperfectly, and overlapping transparent layers are difficult to render correctly in every arrangement. Prefer opaque materials when possible.

```js
const glassLike = new THREE.MeshBasicMaterial({
  color: 0x66ccff,
  transparent: true,
  opacity: 0.35,
  depthWrite: false,
});
```

This is only a simple translucent appearance, not physically accurate glass. `depthWrite: false` can help with some layered effects, but it may create other ordering artifacts; do not set it as a universal fix. For double-sided thin surfaces, use `side: THREE.DoubleSide`. For a closed solid model, front-side rendering is usually appropriate.

## Material lifecycle

Materials may hold references to textures and GPU programs. When a material is permanently discarded and no object uses it, call `material.dispose()`. Disposing a material does not automatically dispose every texture referenced by it; textures have their own lifecycle. Chapter 034 covers safe cleanup and shared resources.

## Exercises

1. Which material should you choose when a color must remain visible without any lights?
2. What does higher roughness generally do to highlights?
3. Why can a metal material look dark in an empty scene?
4. If two meshes share one material and you change its color, which meshes change?

### Answers

1. `MeshBasicMaterial`.
2. It makes highlights broader and less sharp, producing a rougher appearance.
3. Metals depend strongly on reflected light and surroundings; without an environment or appropriate lighting, there may be little to reflect.
4. Both meshes change because they reference the same material instance.

## Challenge: material study board

Create a row of spheres using the same geometry but separate `MeshStandardMaterial` instances. Vary roughness from smooth to rough and metalness from non-metal to metal. Light them consistently and add an environment or large soft light so the differences are visible.

### Example solution outline

Build five materials with roughness values such as `0.15`, `0.35`, `0.55`, `0.75`, and `0.95`. Give one subset metalness near zero and another near one. Create one mesh per sphere, set its X position, add it to the scene, and keep a shared geometry. Label the values with HTML or 3D text so viewers can compare them.

## Key takeaways

- Materials control surface appearance; light-reactive materials need an appropriate scene.
- Standard material is a useful default for many lit objects; Basic ignores lights.
- Roughness and metalness interact with lighting and the environment.
- Shared materials share changes, and transparent rendering needs deliberate testing.

## References

- [Three.js Manual: Materials](https://threejs.org/manual/pages/materials.html)
- [Three.js API: MeshStandardMaterial](https://threejs.org/docs/#api/en/materials/MeshStandardMaterial)
- [Three.js API: MeshPhysicalMaterial](https://threejs.org/docs/#api/en/materials/MeshPhysicalMaterial)
- [Three.js API: Material](https://threejs.org/docs/#api/en/materials/Material)
