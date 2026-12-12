# Chapter 031: Shader Fundamentals and ShaderMaterial

## Goals

Understand what vertex and fragment shaders do, pass data through a uniform and a varying, create a small animated shader, and debug shader compilation errors.

## What is a shader?

A shader is a small program executed by the GPU. A vertex shader runs for vertices and helps place them on screen. A fragment shader runs for fragments produced from triangles and chooses their output color. The GPU interpolates values between vertices so the fragment shader can shade each visible pixel.

Three.js built-in materials contain shaders for common tasks. A custom shader gives more control, but it also makes you responsible for details such as coordinate spaces, color output, and performance.

## ShaderMaterial and GLSL

`ShaderMaterial` is a WebGLRenderer material that accepts GLSL shader source. Three.js provides common attributes and uniforms such as `position`, `uv`, `modelViewMatrix`, and `projectionMatrix` for this material.

```js
const material = new THREE.ShaderMaterial({
  uniforms: {
    uTime: { value: 0 },
    uTint: { value: new THREE.Color('#5aaaff') },
  },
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
    uniform vec3 uTint;
    varying vec2 vUv;

    void main() {
      float pulse = 0.5 + 0.5 * sin(uTime + vUv.x * 6.2831);
      vec3 color = uTint * (0.35 + 0.65 * pulse);
      gl_FragColor = vec4(color, 1.0);
    }
  `,
});
```

Attach the material to a geometry that provides UV coordinates, such as `PlaneGeometry`. The vertex shader writes a projected clip-space position. The `varying` value `vUv` is interpolated across the triangle and becomes available in the fragment shader.

## Uniforms, attributes, and varyings

- A **uniform** is a value supplied to a draw call and shared by shader invocations, such as elapsed time, tint, or a texture.
- An **attribute** is per-vertex data, such as position, UV, normal, or custom values.
- A **varying** is written by the vertex shader and interpolated for the fragment shader.

Update a uniform from JavaScript rather than rebuilding the material every frame:

```js
let elapsed = 0;

function animate(deltaSeconds) {
  elapsed += deltaSeconds;
  material.uniforms.uTime.value = elapsed;
  renderer.render(scene, camera);
}
```

Uniform updates are appropriate for values that change without changing shader structure. If you add or remove uniforms after the material has compiled, the material may need recompilation; avoid changing shader structure every frame.

## Coordinate spaces matter

Vertex `position` is local to the geometry. `modelViewMatrix` converts it through the object's transform and camera view; `projectionMatrix` maps it into clip space. A normal, point, or direction in another coordinate space must be transformed consistently before comparing or lighting it.

Shaders often fail visually even when they compile because one value is in local space and another is in world or view space. Name variables to show the space, and start with a small test such as coloring by UV or normal before adding complex math.

## ShaderMaterial versus RawShaderMaterial

`ShaderMaterial` receives declarations and helpers injected by Three.js. `RawShaderMaterial` gives you more direct control but requires you to declare built-ins and attributes yourself. Use `ShaderMaterial` for most learning and custom effects. Choose raw shaders only when you need that lower-level control.

These materials target `WebGLRenderer`. Three.js also offers a node-based shading language and a separate WebGPU renderer workflow; those examples are not interchangeable with GLSL `ShaderMaterial` code.

## Color output and tone mapping

Built-in materials participate in Three.js's color-management pipeline. A custom shader must be designed with the renderer's output color space and tone mapping in mind. Do not copy color-space shader chunks blindly; use the current official shader examples and verify whether the result is meant to be linear, display-ready, tone-mapped, or used as intermediate data.

This is especially important in a post-processing pipeline. The final display conversion should happen at the intended output stage, not once in every intermediate pass.

## Debug compilation and performance

Shader compiler errors appear in the browser console. Read the first reported error and inspect the actual source after any template processing. Common mistakes include missing semicolons, type mismatches, misspelled varying names, and using a UV attribute on geometry that does not provide one.

Keep shaders small while learning. Expensive loops, high-precision operations, texture samples, and complex branching can affect performance. Test on mobile GPUs, not only a desktop workstation. Avoid recreating `ShaderMaterial` every frame.

## Exercises

1. Which shader runs for each vertex?
2. Which variable category is appropriate for a global time value?
3. What does a varying do between the vertex and fragment shader?
4. Why might `vUv = uv` fail on a geometry without UV attributes?

### Answers

1. The vertex shader.
2. A uniform, such as `uTime`.
3. The GPU interpolates it across the primitive and makes it available to the fragment shader.
4. The geometry does not supply the `uv` attribute, so the shader has no meaningful per-vertex UV data to pass along.

## Challenge: write a UV gradient

Change the fragment shader so the left side of a plane is blue and the right side is orange. Add a time-based pulse to the brightness without changing the material instance each frame.

### Example solution outline

Use `mix(blue, orange, vUv.x)` to blend colors across the horizontal UV coordinate. Multiply the result by a value derived from `sin(uTime)`. Update `uTime` from the animation loop and keep it in a uniform. Confirm that the plane has UV coordinates and that the shader compiles before adding extra effects.

## Key takeaways

- Vertex shaders transform vertices; fragment shaders produce pixel colors.
- Uniforms share values, attributes vary by vertex, and varyings interpolate between shader stages.
- ShaderMaterial injects useful Three.js declarations; RawShaderMaterial is lower level.
- Coordinate spaces, color output, and GPU cost require deliberate attention.

## References

- [Three.js API: ShaderMaterial](https://threejs.org/docs/#api/en/materials/ShaderMaterial)
- [Three.js API: RawShaderMaterial](https://threejs.org/docs/#api/en/materials/RawShaderMaterial)
- [Three.js Manual: Shader basics](https://threejs.org/manual/pages/shadertoy.html)
- [Three.js Manual: Color Management](https://threejs.org/manual/pages/color-management.html)
