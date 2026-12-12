# Chapter 037: Color Grading, Tone Mapping, and Output

## What you will learn

A color that looks correct in a CSS swatch may look different when used in a lit 3D scene. The reason is that image colors, lighting calculations, high-dynamic-range values, tone mapping, and display output have different jobs. This chapter gives you a practical pipeline and a way to debug color mismatches.

By the end, you will be able to:

- explain the difference between sRGB display values and linear-light calculations;
- set a renderer's output color space and optional tone mapping;
- mark color textures differently from numeric data textures;
- keep tone mapping consistent in a post-processing pipeline;
- compare color changes methodically rather than compensating with random material values.

## 1. Why color has more than one representation

An image file or a CSS hexadecimal value is usually encoded for display using sRGB. Rendering calculations such as lighting and blending should generally happen in linear-light space. Linear values make arithmetic correspond more closely to physical light: adding twice as much light should produce twice the numeric light intensity.

The sRGB transfer curve stores dark values more efficiently for human display. Because it is nonlinear, the displayed number `0.5` is not the same as half the physical light intensity. Three.js color management converts common color inputs into its linear working space and converts rendered output for the display. Avoid manually applying a “gamma correction” on top without understanding the pipeline; duplicate conversions can make the result wrong.

Typical examples:

- Hex colors and CSS color strings represent display-style colors.
- Albedo/base-color images are color textures.
- Roughness, metalness, normal, and mask maps contain numeric data, not display colors.
- The final canvas should be encoded for the display output color space.

## 2. Set renderer output intentionally

For a standard WebGL renderer, the default output color space is sRGB. You can set it explicitly so the intent is visible in your setup:

```js
renderer.outputColorSpace = THREE.SRGBColorSpace;
```

Tone mapping compresses high dynamic range into the limited range a display can show. It can make bright areas roll off more gracefully, but it changes the appearance of the whole image. Choose one tone-mapping approach for the project and tune lighting and material values with it enabled.

```js
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1;

// Adjust exposure gradually and compare screenshots.
renderer.toneMappingExposure = 1.1;
```

Tone mapping is not a generic brightness slider. Raising exposure affects highlights and shadows together; a material's albedo and lighting still determine the result. Start from a known render configuration and avoid using unusually bright material colors to compensate for a broken color-space setup.

If you use post-processing, the pipeline must include an output conversion step. The composer renders intermediate passes and the final output pass converts the result to the configured output color space and applies the renderer's output treatment. Without the appropriate output step, colors may appear washed out or too dark compared with direct rendering.

```js
import { EffectComposer } from "three/addons/postprocessing/EffectComposer.js";
import { RenderPass } from "three/addons/postprocessing/RenderPass.js";
import { OutputPass } from "three/addons/postprocessing/OutputPass.js";

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
// Add effects before the final output pass.
composer.addPass(new OutputPass());

function render() {
  composer.render();
}
```

Post-processing APIs can differ between renderer workflows and library versions. This example is for the Three.js WebGL post-processing addons. Follow the current official guide if using a different renderer or pipeline.

## 3. Mark color textures and data textures correctly

Set `colorSpace` on color images so the loader and renderer interpret their pixels correctly:

```js
const colorTexture = await new THREE.TextureLoader().loadAsync("/textures/albedo.jpg");
colorTexture.colorSpace = THREE.SRGBColorSpace;

const roughnessTexture = await new THREE.TextureLoader().loadAsync("/textures/roughness.jpg");
// Leave numeric data textures in their data/linear interpretation.

const material = new THREE.MeshStandardMaterial({
  map: colorTexture,
  roughnessMap: roughnessTexture,
  roughness: 1,
});
```

This distinction matters because color values need the sRGB-to-linear interpretation, while values in a roughness map describe a parameter such as surface roughness. Applying an sRGB conversion to data changes the numbers and can make the surface behave incorrectly. Common color maps include base color and emissive color. Common data maps include normal, roughness, metalness, ambient occlusion, and many masks.

Modern Three.js loaders generally configure color spaces for standard formats such as glTF. If you load images manually or use custom assets, verify the texture's intended meaning and the loader behavior. Do not set every texture to sRGB just because it is an image.

## 4. Diagnose washed-out or dark colors

When a render does not match its source art, check these points in order:

1. **Is the texture a color map or data map?** Set its color-space interpretation accordingly.
2. **Is color management enabled and consistent?** Avoid manually converting a value that Three.js already converts.
3. **Is output conversion present?** Direct rendering and post-processing have different final steps.
4. **Is tone mapping enabled?** Compare with and without it only as a controlled test.
5. **Are exposure and lighting reasonable?** Lowering material brightness may hide a pipeline problem rather than fix it.
6. **Are screenshots being compared on the same display and browser?** Device display profiles and browser color handling can vary.

To isolate the source, temporarily use a `MeshBasicMaterial` with a known color to remove lighting from the test. Then restore the standard material and lighting. If the basic material is already wrong, inspect the input/output color path. If only the lit material differs, inspect lighting, exposure, roughness, and environment illumination.

## 5. Establish a consistent art pipeline

Choose a consistent set of conventions for the project:

- author color images in an expected display color space, usually sRGB;
- use appropriate linear/data interpretation for non-color maps;
- rely on the asset loader's documented defaults where appropriate and verify them;
- choose output color space and tone mapping during initial renderer setup;
- evaluate materials under representative lighting and the final post-processing pipeline;
- document any asset exceptions so the next person does not “correct” them twice.

Color grading is a creative choice applied after the technical color pipeline is correct. If you add a grading effect, compare it against the ungraded image and make sure UI colors or other non-3D content are not unintentionally altered by a full-screen pass.

## Exercises (with answers)

### 1. Which map should be marked sRGB?

You have an albedo texture and a roughness texture. Which one is a color map?

**Answer:** The albedo/base-color texture is color and is typically interpreted as sRGB. Roughness is numeric data and should not receive the color conversion.

### 2. Why is a post-processed scene too dark?

Direct rendering looks fine, but the EffectComposer output is unexpectedly dark. What should you check first?

**Answer:** Check that the post-processing pipeline has the final output conversion step, such as `OutputPass` for the WebGL addon pipeline, and verify the configured renderer output color space and tone mapping.

### 3. Does exposure replace lighting?

Can you use tone-mapping exposure as a substitute for setting up lights and materials?

**Answer:** No. Exposure changes the overall rendered image, but lighting, material response, and texture values still need to be configured correctly.

### 4. A normal map looks like a colorful image. Should it be sRGB?

**Answer:** Usually no. Its RGB channels encode surface direction data, so color transfer would alter the values. Treat it as data according to the asset format and Three.js documentation.

## Challenge: match a reference material

Create a lit object with a base-color map, roughness map, and environment or lights. Add a post-processing composer with an output pass. Compare the scene with a reference image and record your renderer output color space, tone mapping, exposure, and texture interpretations.

**Suggested solution approach:** First render a flat `MeshBasicMaterial` using the base-color map to check the color path without lighting. Then use a standard material and add lights. Configure the roughness map as data. Add the post-processing output step last and tune tone mapping/exposure only after the direct color interpretation is correct. Save a screenshot at each stage so you know which change affected the result.

## Key takeaways

- Lighting calculations happen in linear space; common image and UI colors are usually encoded as sRGB.
- Color textures and numeric data textures need different interpretation.
- Set renderer output color space and tone mapping deliberately.
- A post-processing pipeline needs a final output conversion step.
- Fix technical color interpretation before using exposure or grading to alter appearance.

## References

- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
- [Three.js API: Color](https://threejs.org/docs/pages/Color.html)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [Three.js Manual: Post Processing](https://threejs.org/manual/pages/post-processing.html)
