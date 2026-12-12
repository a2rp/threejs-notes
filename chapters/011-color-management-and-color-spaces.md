# Chapter 011: Color Management and Color Spaces

## Goals

Understand why a color number is not always a direct measure of light, use the right color-space annotation for image textures, and diagnose why a color may look washed out or too dark.

## A color value has an interpretation

The number `0.5` in a red channel is not enough information to describe how bright a light is. It needs a color-space interpretation: a definition of primaries, white point, and transfer function. Two common spaces in Three.js workflows are sRGB and Linear-sRGB. They use the same primaries but encode values differently.

sRGB is useful for colors stored for display and in common color images. Linear-sRGB represents light intensity in a way that is appropriate for lighting and rendering calculations. Lighting calculations should generally happen in linear space, then the final output is converted for display.

This distinction is why hand-written gamma corrections often make results worse. Three.js has a color-management system that handles common conversions when inputs and textures are labeled correctly.

## Colors in code

With modern Three.js, color management is enabled by default. Hex and CSS-style colors provided to `THREE.Color`, materials, and lights are interpreted as sRGB inputs and converted into the working Linear-sRGB representation.

```js
const color = new THREE.Color('#ff8040');
const material = new THREE.MeshStandardMaterial({ color: 0xff8040 });
```

Use readable CSS hex strings while authoring, or numeric hex values if that is how your project is organized. Avoid converting colors manually unless you have a specific pipeline requirement and understand which space each value uses.

## Color textures and data textures

An image used as a visible color—such as a base-color or emissive map—is normally stored in sRGB. Tell Three.js that it contains color information:

```js
const texture = await new THREE.TextureLoader().loadAsync('/textures/wood-color.jpg');
texture.colorSpace = THREE.SRGBColorSpace;

const material = new THREE.MeshStandardMaterial({ map: texture });
```

Other image maps describe data rather than display color. Examples include normal, roughness, metalness, and ambient-occlusion maps. They should not be interpreted as sRGB colors. Leave such maps in the appropriate non-color space (commonly the default `NoColorSpace`) unless the asset format or pipeline specifies another interpretation.

```js
const normalMap = await new THREE.TextureLoader().loadAsync('/textures/wood-normal.jpg');
const roughnessMap = await new THREE.TextureLoader().loadAsync('/textures/wood-roughness.jpg');

const material = new THREE.MeshStandardMaterial({
  map: texture,             // color image: sRGB
  normalMap,                // vector data: not sRGB color
  roughnessMap,             // scalar data: not sRGB color
});
```

Wrongly labeling a data map as sRGB changes its numeric values and can produce incorrect lighting. Forgetting to label a color image can also make the rendered appearance wrong. The texture map's role determines the color-space annotation.

## Renderer output

The renderer converts its output to the display color space. `WebGLRenderer.outputColorSpace` defaults to `THREE.SRGBColorSpace` in current Three.js workflows. Set it deliberately only when you have a particular output pipeline; do not apply a second gamma conversion in a custom shader or CSS as a guess.

```js
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.outputColorSpace = THREE.SRGBColorSpace;
```

The explicit assignment can help make intent clear, but the default already uses sRGB output. In a render-target workflow, intermediate targets may need different treatment from the final display output. Chapter 029 introduces render targets, and Chapter 037 covers tone mapping and output together.

## A practical troubleshooting checklist

If colors look wrong:

1. Check whether the image is color data or numeric data.
2. Set `texture.colorSpace = THREE.SRGBColorSpace` for color textures such as base color.
3. Leave normal/roughness/metalness data maps out of sRGB color conversion.
4. Check renderer output settings and ensure a shader is not applying an extra manual conversion.
5. Compare the same asset in the source viewer and a minimal Three.js scene.
6. Confirm the texture itself is authored in the color space you expect.

Do not adjust material brightness to compensate for an incorrectly labeled texture; that hides the real problem and affects other lighting conditions.

## Exercises

1. In which space should lighting calculations generally happen: sRGB or Linear-sRGB?
2. Which color-space annotation should a base-color JPEG usually receive?
3. Should a normal map usually be treated as an sRGB color image?
4. Why is manually adding a gamma correction risky?

### Answers

1. Linear-sRGB, because it represents light intensity in a way suitable for rendering calculations.
2. `THREE.SRGBColorSpace`.
3. No. It stores vector-like data rather than a display color, so interpreting it as sRGB changes the data values.
4. Three.js already manages conversions in its rendering pipeline; a manual extra conversion can convert the result twice and produce incorrect appearance.

## Challenge: audit a material's maps

Create a material using a base-color image, a normal map, and a roughness map. Write a small comment beside each texture explaining whether it is color or data and what color-space handling it needs. Compare the result with a deliberately incorrect version where the normal map is marked sRGB, then restore the correct setting.

### Example answer

```js
const colorMap = await load('/textures/paint-basecolor.jpg');
colorMap.colorSpace = THREE.SRGBColorSpace; // encoded display color

const normalMap = await load('/textures/paint-normal.jpg');
// Keep the normal data out of sRGB conversion.

const roughnessMap = await load('/textures/paint-roughness.jpg');
// Keep scalar roughness data out of sRGB conversion.
```

The visual difference can be subtle in one scene, so also reason from the asset semantics and verify the authoring pipeline.

## Key takeaways

- sRGB and Linear-sRGB encode color differently; rendering calculations generally use linear values.
- Annotate color textures such as base-color maps as `THREE.SRGBColorSpace`.
- Normal, roughness, and metalness maps are data, not display-color images.
- Avoid guesswork with manual gamma corrections; inspect the complete color pipeline.

## References

- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
- [Three.js API: Texture.colorSpace](https://threejs.org/docs/#api/en/textures/Texture.colorSpace)
- [Three.js API: WebGLRenderer.outputColorSpace](https://threejs.org/docs/#api/en/renderers/WebGLRenderer.outputColorSpace)
