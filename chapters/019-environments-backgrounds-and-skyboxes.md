# Chapter 019: Environments, Backgrounds, and Skyboxes

## Goals

Distinguish a scene background from an environment light, use an image or skybox behind a scene, and understand why reflective materials need something to reflect.

## Background and environment have different jobs

`scene.background` is what the camera sees behind the objects. It can be a solid color or an environment-style texture. `scene.environment` supplies image-based lighting to supported physical materials when a material does not define its own environment map. Setting one does not automatically mean you set the other.

This difference matters for a metal object. A skybox visible behind it does not necessarily provide useful reflections unless the scene environment is assigned too. Conversely, a material can receive environment lighting while the background is a plain color.

```js
scene.background = new THREE.Color(0x202733);
scene.environment = environmentTexture;
```

`MeshStandardMaterial` and `MeshPhysicalMaterial` often look more convincing with an environment map because smooth surfaces reflect their surroundings. The environment contributes illumination and reflection, but it does not replace every direct light in the scene.

## Solid-color and flat image backgrounds

A solid color is the simplest background:

```js
scene.background = new THREE.Color('#18212b');
```

A flat image texture can be used as a backdrop:

```js
const background = await new THREE.TextureLoader().loadAsync('/images/studio-backdrop.jpg');
background.colorSpace = THREE.SRGBColorSpace;
scene.background = background;
```

A flat image is view-independent: it does not behave like a 3D environment around the camera. It can also stretch to fit the view, so crop or size it intentionally. Use a skybox or equirectangular environment when the background should surround the viewer.

## Load a cube map

A cube map uses six images representing the positive and negative directions along the X, Y, and Z axes. All six images should come from a compatible set and follow the expected face order.

```js
const cubeLoader = new THREE.CubeTextureLoader();
const cubeTexture = await cubeLoader.loadAsync([
  '/environment/px.jpg',
  '/environment/nx.jpg',
  '/environment/py.jpg',
  '/environment/ny.jpg',
  '/environment/pz.jpg',
  '/environment/nz.jpg',
]);

cubeTexture.colorSpace = THREE.SRGBColorSpace;
scene.background = cubeTexture;
scene.environment = cubeTexture;
```

The image naming convention here is illustrative; check the source asset's face order. If faces appear mirrored, swapped, or rotated, verify the set and mapping before changing the model.

## Equirectangular environment maps

An equirectangular image stores a full 360-degree environment in a wide rectangular image. HDR files can preserve a larger range of brightness than ordinary display images, which helps reflective materials. Use the loader and color-space settings appropriate to the file format.

```js
import { RGBELoader } from 'three/addons/loaders/RGBELoader.js';

const hdr = await new RGBELoader().loadAsync('/environment/studio.hdr');
hdr.mapping = THREE.EquirectangularReflectionMapping;
scene.environment = hdr;
scene.background = hdr;
scene.backgroundBlurriness = 0.15;
```

Three.js can prepare environment data for material reflections internally. For custom preprocessing or a special pipeline, `PMREMGenerator` is available, but beginners should start with the official loader examples and current renderer guidance. A color texture and an HDR light-data texture do not use the same color-space interpretation; Chapter 011 covers that distinction.

## Background controls

For environment-style backgrounds, `Scene` exposes properties such as background intensity, rotation, and blurriness in current releases. These affect the visible background, not every part of the scene's lighting setup.

```js
scene.backgroundRotation.y = Math.PI / 4;
scene.backgroundIntensity = 0.8;
scene.backgroundBlurriness = 0.1;
```

Check the API version before using newer properties. If the background and reflections need different rotations or intensity, use separate textures or material environment settings as appropriate.

## Skyboxes and sky domes

A skybox usually means a cube map surrounding the camera. A sky dome or sphere can instead use a large inward-facing mesh with a sky texture or shader. These are useful when you need a custom atmospheric background or want the sky to participate in a specific rendering effect.

For a physically motivated analytic sky, Three.js provides an optional `Sky` addon. It is an advanced setup with atmospheric parameters and should be tested with the renderer and project version you use.

## Performance and ownership

Large environment images use memory and may require preprocessing. Use an appropriately sized source, avoid loading many unused environments, and dispose an old texture only after neither `scene.background`, `scene.environment`, nor a material references it. If multiple materials share one environment, do not dispose it while they are active.

## Exercises

1. Which property controls what is seen behind scene objects?
2. Which property supplies an environment to supported physical materials?
3. Does assigning a solid background color automatically create reflections on a metallic object?
4. What shape of image is an equirectangular environment usually stored in?

### Answers

1. `scene.background`.
2. `scene.environment`.
3. No. A flat background color is not an environment map and does not provide reflected surroundings.
4. A wide rectangular 360-degree panorama.

## Challenge: create a simple studio preview

Load an environment map and use it both as the background and for reflections on a metallic sphere. Add a control that switches the background to a solid color while keeping the environment assigned. Explain what changes in the image and what does not.

### Example solution outline

Store the loaded environment texture in a variable. Set `scene.environment` once and keep it while toggling `scene.background` between the texture and a `THREE.Color`. Compare the sphere's reflections in both modes: its environment reflection should remain, while the background behind it changes. Test memory cleanup before replacing or disposing the environment.

## Key takeaways

- Background controls what the camera sees behind objects; environment maps contribute reflections and illumination.
- Cube maps and equirectangular maps surround the camera; a flat image does not.
- Reflective PBR materials need useful surroundings to show convincing reflections.
- Environment images have memory, color-space, and licensing requirements.

## References

- [Three.js Manual: Backgrounds and Skyboxes](https://threejs.org/manual/pages/backgrounds.html)
- [Three.js API: Scene](https://threejs.org/docs/pages/Scene.html)
- [Three.js API: RGBELoader](https://threejs.org/docs/pages/RGBELoader.html)
- [Three.js API: Sky addon](https://threejs.org/docs/pages/Sky.html)
