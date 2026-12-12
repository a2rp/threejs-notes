# Chapter 013: Textures, UVs, and Samplers

## Goals

Load an image as a texture, understand UV coordinates, set color-space and wrapping options correctly, and choose filtering settings for the size and style of the scene.

## What a texture does

A texture is image or data sampled by a material across a surface. A base-color texture can add a photograph or painted pattern. Other textures describe roughness, metalness, normals, opacity, or lighting data. A texture does not know where it belongs on a mesh until the geometry supplies texture coordinates called **UVs**.

UV coordinates are two numbers per vertex, often in the 0-to-1 range. `(0, 0)` usually refers to one corner of an image and `(1, 1)` to the opposite corner. The triangle's UV values are interpolated across its surface. Chapter 009 introduced UV attributes for custom geometry.

Built-in geometries such as `BoxGeometry` and `SphereGeometry` already provide UVs. A custom geometry without a UV attribute cannot map an ordinary image the way you expect.

## Load and apply a color texture

Put an image in Vite's `public/textures` directory. Files in that directory can be requested from a root-relative path. Loading is asynchronous, so wait for it before relying on the texture.

```js
const textureLoader = new THREE.TextureLoader();
const colorMap = await textureLoader.loadAsync('/textures/wood-color.jpg');
colorMap.colorSpace = THREE.SRGBColorSpace;

const material = new THREE.MeshStandardMaterial({
  map: colorMap,
  roughness: 0.75,
  metalness: 0,
});
```

The sRGB annotation tells Three.js that the image stores visible color values. Data maps such as normal and roughness textures have a different meaning and usually should not be tagged as sRGB color. Chapter 011 explains the color-space distinction.

In an asynchronous app, catch errors and show a useful message. A missing image path should not leave the user with a silent blank screen.

```js
try {
  const colorMap = await textureLoader.loadAsync('/textures/wood-color.jpg');
  colorMap.colorSpace = THREE.SRGBColorSpace;
  material.map = colorMap;
  material.needsUpdate = true;
} catch (error) {
  console.error('Could not load the wood texture.', error);
}
```

Changing material map configuration may require a material update so the renderer can rebuild the appropriate program. Check the current API when changing material features at runtime.

## Repeat and mirror a texture

By default, texture coordinates outside the 0-to-1 range are clamped. To tile an image, configure wrapping and set a repeat count:

```js
colorMap.wrapS = THREE.RepeatWrapping;
colorMap.wrapT = THREE.RepeatWrapping;
colorMap.repeat.set(4, 4);
```

Wrap options include repeat, mirrored repeat, and clamp-to-edge. Use mirrored repeat when a tiled pattern should alternate direction and avoid an obvious seam. Texture tiling changes how often the image repeats over the UV range; it does not add geometry detail.

## Filtering and distant surfaces

When a texture covers many screen pixels, neighboring texels are combined to avoid a blocky result. When a surface is far away, many texture texels may map to one screen pixel. Mipmaps store smaller prefiltered versions of the texture and reduce shimmering at a distance.

For a ground texture viewed at a grazing angle, anisotropic filtering can improve detail. It may cost more, so use a modest maximum supported by the renderer:

```js
const maxAnisotropy = renderer.capabilities.getMaxAnisotropy();
colorMap.anisotropy = Math.min(8, maxAnisotropy);
```

Do not set the maximum blindly on every texture. Use it on important surfaces where the improvement is visible, and profile lower-end devices.

## Texture maps work as a set

A PBR material can combine several maps. These images must use compatible UVs and follow the source asset's conventions:

```js
const baseColorMap = await textureLoader.loadAsync('/textures/stone-basecolor.jpg');
baseColorMap.colorSpace = THREE.SRGBColorSpace;

const normalMap = await textureLoader.loadAsync('/textures/stone-normal.jpg');
const roughnessMap = await textureLoader.loadAsync('/textures/stone-roughness.jpg');

const stone = new THREE.MeshStandardMaterial({
  map: baseColorMap,
  normalMap,
  roughnessMap,
  metalness: 0,
});
```

The base-color map supplies color. The normal map changes apparent surface direction without adding vertices. The roughness map varies the surface's highlight width. Incorrectly assigned channels or color space can make the result look wrong, so follow the asset's documentation.

## Image orientation and UV seams

Texture orientation can differ between file formats, geometry generators, and authoring tools. If an image appears upside down or mirrored, inspect the UVs and texture settings rather than changing random flags. Some loading pipelines such as glTF handle conventions for you; avoid overriding them without a reason.

Spheres and other wrapped surfaces have seams where UV coordinates jump from one edge of the image to the other. A seam may be visible if the two image edges do not match. Use a seamless texture or adjust the UV layout.

## Cleanup and reuse

Textures consume memory and often upload data to the GPU. Share a texture when several materials use the same image. When the texture is permanently unused, call `texture.dispose()`. Do not dispose a shared texture while another material still references it. Image bitmaps may also have their own cleanup considerations depending on how they were created.

## Exercises

1. What do UV coordinates control?
2. Which color-space setting should a base-color JPEG usually use?
3. What must be configured before `texture.repeat` can tile beyond the image edge?
4. Why can anisotropic filtering help a ground texture viewed from a low angle?

### Answers

1. They map positions on the geometry to locations in a texture image.
2. `THREE.SRGBColorSpace`.
3. Set the relevant `wrapS` and/or `wrapT` values to a repeat mode such as `THREE.RepeatWrapping`.
4. It preserves more detail when the texture is heavily compressed along one screen direction by the viewing angle.

## Challenge: textured floor

Load a color image and repeat it across a large floor. Add a roughness map if you have a matching asset. View it from a low camera angle and compare default filtering with a modest anisotropy value. Test both a fast desktop and a lower-powered device if possible.

### Example solution outline

Create a plane geometry, rotate it into the ground plane, load the color texture, annotate it as sRGB, set both wrap directions to repeat, and choose a repeat count that suits the floor scale. Apply the texture to a `MeshStandardMaterial`, add suitable lighting, and adjust anisotropy only after comparing the visible result.

## Key takeaways

- UVs map geometry points to texture coordinates.
- Color textures and data textures have different color-space requirements.
- Wrapping controls tiling; filtering and mipmaps affect quality at different scales.
- Reuse textures and dispose of them only when no longer referenced.

## References

- [Three.js Manual: Textures](https://threejs.org/manual/pages/textures.html)
- [Three.js API: Texture](https://threejs.org/docs/#api/en/textures/Texture)
- [Three.js API: TextureLoader](https://threejs.org/docs/#api/en/loaders/TextureLoader)
- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
