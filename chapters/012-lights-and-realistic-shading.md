# Chapter 012: Lights and Realistic Shading

## Goals

Use lights with a light-reactive material, understand what the common light types represent, add visual helpers while debugging, and build a simple lighting setup without flooding the scene with lights.

## Materials need light

`MeshStandardMaterial` and `MeshPhysicalMaterial` respond to scene lighting. A material can look nearly black if little light reaches it. `MeshBasicMaterial` ignores lights, which is why it is useful for the first scene but does not show light and shadow.

Start with a sphere and a floor, then add one directional light:

```js
const sphere = new THREE.Mesh(
  new THREE.SphereGeometry(0.8, 32, 24),
  new THREE.MeshStandardMaterial({ color: 0x4f8cff, roughness: 0.5 }),
);
scene.add(sphere);

const keyLight = new THREE.DirectionalLight(0xffffff, 2);
keyLight.position.set(4, 6, 3);
scene.add(keyLight);
```

The light's position describes the direction its parallel rays travel from. A `DirectionalLight` is a useful approximation of sunlight or a distant light source. The scene's overall exposure, material properties, and renderer output also affect how bright the result looks.

## Common light types

- **AmbientLight:** applies a uniform contribution without a direction. It cannot create directional shading or cast shadows. Use a small amount only when the design needs dark areas lifted.
- **HemisphereLight:** blends a sky color and a ground color based on surface direction. It can suggest outdoor fill light.
- **DirectionalLight:** emits parallel rays from a direction, useful for sunlight or a distant key light.
- **PointLight:** emits light from a position in all directions, like a bulb. A finite `distance` limits its influence; zero means no distance cutoff.
- **SpotLight:** emits a cone of light from a position toward a target, useful for a lamp or stage beam.
- **RectAreaLight:** represents a rectangular emitter for broad, soft-looking illumination. It has material and renderer requirements; check the current API and examples before using it.

More lights are not always better. Every light can add work, and simplistic ambient fill may flatten the scene. Try a key light, a subtle fill, and an environment reflection before adding many point lights.

## Add fill light carefully

A hemisphere light can soften a single strong directional light. It uses a sky color and a ground color:

```js
const fill = new THREE.HemisphereLight(
  0xddeeff, // sky color
  0x554433, // ground color
  0.8,      // intensity
);
scene.add(fill);
```

The key/fill balance should preserve a readable light direction. If the fill is too strong, the object may look flat. If it is too weak, important areas may become nearly black. Tune values while viewing the actual scene.

## SpotLight and target

A spotlight points toward a target object, which is at the origin by default. Set its position and angle to shape the beam. `angle` is measured in radians. `penumbra` softens the edge of the cone.

```js
const spot = new THREE.SpotLight(0xffffff, 40);
spot.position.set(2, 5, 3);
spot.angle = Math.PI / 6;
spot.penumbra = 0.25;
scene.add(spot);

spot.target.position.set(0, 0, 0);
scene.add(spot.target);
```

If you move the target, add it to the scene so its world transform is updated. For a simple static scene, leaving the target at the origin is enough.

## Helpers make light direction visible

Light helpers draw wireframe guides that help you understand the light's position, direction, and target. They are for debugging, not lighting themselves.

```js
const helper = new THREE.DirectionalLightHelper(keyLight, 1);
scene.add(helper);

// After changing the light in a UI callback:
helper.update();
```

Other light types have their own helpers. Remove or hide helpers in the final scene unless they are intentionally part of the user experience.

## Shading and surface normals

Light-reactive shading depends on the direction of surface normals. A flat plane facing away from a directional light receives less direct contribution. A sphere has changing normals across its surface, which creates a gradient that makes the shape readable. Incorrect normals can make a model look faceted or oddly dark even when the light is positioned correctly.

Light setup and shadow casting are separate. A light can illuminate a surface without producing visible shadows. Chapter 020 covers shadow maps, which require enabling renderer, light, and object settings and have performance costs.

## A practical lighting workflow

1. Start with one light and a simple material.
2. Add a floor or neutral background to judge contrast.
3. Move or rotate the light and inspect the effect.
4. Add subtle fill only if shadowed areas need detail.
5. Add an environment map when reflective materials need surroundings.
6. Tune roughness and metalness after the lighting is useful.
7. Add shadow maps only where the visual result needs them.

Do not use material color alone to fix a lighting problem. Keep the material and lighting understandable as separate parts.

## Exercises

1. Which light type is a good simple approximation of sunlight?
2. Can `AmbientLight` create a directional shadow?
3. What does the target of a `SpotLight` control?
4. Why can a strong ambient fill make a scene look flat?

### Answers

1. `DirectionalLight`.
2. No. It has no direction and does not create directional shadows.
3. The direction the spotlight points its cone.
4. It reduces the contrast between lit and unlit areas, hiding shape and lighting direction.

## Challenge: light a small product scene

Make a product object with a `MeshStandardMaterial`. Use one key light and a weaker fill. Add a visible helper while tuning the key direction. Try several roughness values, then describe how the highlight changes.

### Example solution outline

Place a directional key light above and to one side of the product. Add a low-intensity hemisphere fill. Keep the material's metalness low unless the surface should behave like a metal. Use the helper to understand the direction, then remove it. Add shadows only if the product needs contact with a floor.

## Key takeaways

- Light-reactive materials need lights; Basic materials do not.
- Directional, point, spot, and hemisphere lights model different source shapes.
- Light helpers reveal position and direction but do not affect illumination.
- Begin with a simple lighting setup and add complexity only for a visible reason.

## References

- [Three.js Manual: Lights](https://threejs.org/manual/pages/lights.html)
- [Three.js API: DirectionalLight](https://threejs.org/docs/#api/en/lights/DirectionalLight)
- [Three.js API: SpotLight](https://threejs.org/docs/#api/en/lights/SpotLight)
- [Three.js API: HemisphereLight](https://threejs.org/docs/#api/en/lights/HemisphereLight)
