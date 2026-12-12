# Chapter 032: Procedural Effects and Custom Shaders

## Goals

Create a procedural pattern from UVs, animate vertex displacement with a uniform, choose enough geometry subdivisions for smooth deformation, and keep shader effects predictable and performant.

## What makes an effect procedural?

A procedural effect is calculated from inputs such as position, UV coordinates, time, or a user parameter instead of being read from a hand-painted image. A fragment shader can create stripes, gradients, and simple patterns. A vertex shader can move vertices to create waves or ripples.

Start with a simple, understandable formula. Noise functions and layered effects can be added later, but they make it harder to diagnose coordinate, aliasing, or performance problems.

## A UV-based animated pattern

This shader creates animated bands across a plane. It uses a uniform for time and a varying to carry UVs from the vertex shader to the fragment shader.

```js
const material = new THREE.ShaderMaterial({
  uniforms: { uTime: { value: 0 } },
  vertexShader: `
    varying vec2 vUv;
    void main() {
      vUv = uv;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
    }
  `,
  fragmentShader: `
    precision highp float;
    uniform float uTime;
    varying vec2 vUv;
    void main() {
      float band = 0.5 + 0.5 * sin((vUv.x + uTime * 0.08) * 25.0);
      vec3 darkColor = vec3(0.04, 0.10, 0.24);
      vec3 brightColor = vec3(0.2, 0.75, 1.0);
      vec3 color = mix(darkColor, brightColor, smoothstep(0.35, 0.65, band));
      gl_FragColor = vec4(color, 1.0);
    }
  `,
});
```

Attach it to a geometry that has UVs. Update `uTime` once per frame, as shown in Chapter 031. The values in `vec3` are shader values; verify the desired color space and output conversion for the renderer pipeline.

## Displace vertices for a wave

Vertex displacement changes the surface shape before rasterization. A plane must have enough subdivisions; otherwise only a few large triangles can move and the wave looks angular.

```js
const waterGeometry = new THREE.PlaneGeometry(5, 5, 80, 80);
const waterMaterial = new THREE.ShaderMaterial({
  uniforms: { uTime: { value: 0 } },
  vertexShader: `
    uniform float uTime;
    varying vec2 vUv;
    void main() {
      vUv = uv;
      vec3 displaced = position;
      float wave = sin(position.x * 2.5 + uTime * 1.4)
                 * cos(position.y * 2.0 + uTime) * 0.12;
      displaced.z += wave;
      gl_Position = projectionMatrix * modelViewMatrix * vec4(displaced, 1.0);
    }
  `,
  fragmentShader: `
    precision highp float;
    varying vec2 vUv;
    void main() {
      float highlight = 0.5 + 0.5 * sin(vUv.x * 18.0 + vUv.y * 12.0);
      vec3 color = mix(vec3(0.01, 0.12, 0.24), vec3(0.1, 0.65, 0.8), highlight);
      gl_FragColor = vec4(color, 1.0);
    }
  `,
});
const water = new THREE.Mesh(waterGeometry, waterMaterial);
scene.add(water);
```

This simple custom shader does not calculate light from surface normals. It is self-colored. If the material must respond to lights, compute or update normals correctly and use the appropriate shader chunks or built-in materials. Smooth displacement with built-in lighting needs the displaced surface's normals to match its new shape.

## Aliasing and spatial frequency

Very narrow stripes or rapidly changing patterns can be smaller than a screen pixel. They may flicker, shimmer, or form moiré patterns. Reduce the pattern frequency, use appropriate filtering or derivatives, or choose a resolution-independent design. Test at several canvas sizes and device-pixel ratios.

For vertex displacement, increase geometry subdivisions only until the shape looks smooth at the target view. More vertices cost memory and vertex processing. If the surface needs many thousands of vertices, consider whether a fragment-only effect, normal map, or different representation is enough.

## Use uniforms for controls

Expose effect parameters as uniforms rather than editing shader source. A slider can change wave amplitude or speed without rebuilding the shader program:

```js
// Declare this uniform when constructing the ShaderMaterial.
// Then update its value from an input event:
material.uniforms.uAmplitude.value = Number(slider.value);
```

For a parameter that should exist from the start, declare it in the `uniforms` object and reference it in the shader. Replacing the entire uniforms object after compilation can be error-prone; update `.value` on the existing uniform.

## Keep time and math stable

For long-running scenes, a time value can grow very large. Wrap repeating time periodically when the formula permits it, or calculate motion from a bounded phase. Ensure periodic functions use consistent units and keep amplitudes within the scene's scale.

Avoid unexplained magic constants. Name the speed, frequency, and amplitude in JavaScript and pass them as uniforms when users or the application need to tune them.

## Exercises

1. Which data is convenient for a 2D pattern repeated over a surface?
2. Why does a displaced plane need subdivisions?
3. What visual artifact can occur when stripe frequency is too high for the screen resolution?
4. Why should an animated parameter usually be updated as a uniform instead of rebuilding the material?

### Answers

1. UV coordinates, carried from the vertex shader to fragments as a varying.
2. The vertex shader can only move existing vertices; large triangles cannot represent a smooth wave.
3. Aliasing, flicker, shimmer, or moiré patterns.
4. Updating a uniform changes a value without recompiling the shader program.

## Challenge: create a controlled ripple surface

Create a subdivided plane with a radial ripple centered at a point. Add sliders for ripple amplitude and speed, update uniforms, and test the surface at different camera distances. Keep the effect stable and avoid a noisy high-frequency pattern.

### Example solution outline

In the vertex shader, calculate distance from each vertex to a uniform center, then displace along the plane's normal using a sine of distance and time. Pass amplitude, frequency, and speed as uniforms. In the UI, update the existing uniform values. Use enough subdivisions for the ripple to appear smooth and profile before increasing them further.

## Key takeaways

- Procedural effects calculate appearance from UVs, positions, time, and uniforms.
- Vertex displacement requires enough geometry and correct surface normals for lit materials.
- High-frequency patterns alias; test the final screen size and hardware.
- Keep shader parameters explicit and update uniforms instead of recompiling.

## References

- [Three.js API: ShaderMaterial](https://threejs.org/docs/#api/en/materials/ShaderMaterial)
- [Three.js Manual: Using Shadertoy shaders](https://threejs.org/manual/pages/shadertoy.html)
- [The Book of Shaders](https://thebookofshaders.com/)
- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
