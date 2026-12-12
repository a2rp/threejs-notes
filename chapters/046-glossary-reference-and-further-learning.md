# Chapter 046: Glossary, Reference, and Further Learning

This final chapter is a quick lookup guide for the course and a study plan for what to learn next. The glossary gives short definitions, not full replacements for the chapters. Use the linked chapters and official documentation when you need complete explanations or version-specific API details.

## Core Three.js terms

| Term | Beginner-friendly meaning |
| --- | --- |
| **Scene** | A container that organizes objects, lights, and other scene content. |
| **Renderer** | The object that turns a scene and camera into pixels on a canvas. |
| **Camera** | The view into the 3D world. A perspective camera makes far objects look smaller. |
| **Perspective projection** | A camera projection that imitates the way human vision and ordinary cameras show depth. |
| **Orthographic projection** | A projection where size does not shrink with distance; useful for diagrams and some product views. |
| **Object3D** | A base type for objects with transforms and parent/child relationships. |
| **Group** | An Object3D used to organize other objects under a shared transform. |
| **Mesh** | A visible surface made from geometry and a material. |
| **Geometry** | Vertex data that describes a shape, such as positions, normals, UV coordinates, and indices. |
| **Material** | The surface settings used to shade a mesh. |
| **Texture** | Image or data sampled by a material, commonly for color, roughness, or surface detail. |
| **UV coordinates** | Coordinates that map points on a 3D surface to positions in a 2D texture. |
| **Normal** | A direction perpendicular to a surface, used in lighting calculations. |
| **Transform** | Position, rotation, and scale applied to an object. |
| **Local space** | Coordinates relative to an object's parent. |
| **World space** | Coordinates after parent transforms are applied. |
| **Frustum** | The volume of space visible to a camera. Objects outside it can often be skipped. |
| **Draw call** | A command submitted to the GPU to render geometry with associated state. |
| **Instancing** | Drawing many copies of one geometry/material efficiently with per-instance transforms or attributes. |
| **Shadow map** | A texture-based method used to approximate which surfaces are blocked from a light. |
| **Environment map** | An image used to represent surroundings, reflections, or ambient illumination. |
| **Tone mapping** | A transformation that maps high-dynamic-range values into a displayable range. |
| **Color space** | A defined meaning for numerical color values, including primaries and transfer functions. |
| **sRGB** | A common nonlinear color encoding used for display images and web colors. |
| **Linear-sRGB** | A working representation where RGB values correspond linearly to light intensity. |
| **Gamma** | Often used informally for a nonlinear brightness encoding; prefer naming the exact color-space conversion. |

## Interaction and animation terms

| Term | Beginner-friendly meaning |
| --- | --- |
| **Raycaster** | A tool that projects a ray through the scene to find intersected objects. |
| **Pointer event** | A browser event for mouse, touch, or pen input. |
| **Orbit controls** | Controls that orbit a camera around a target and often support zoom and pan. |
| **Animation loop** | Repeated frame work that updates state and renders the scene. |
| **Delta time** | Elapsed time since the previous frame, usually used to make motion frame-rate independent. |
| **Animation clip** | A collection of tracks that animate properties over time. |
| **Animation mixer** | A player that manages one or more animation actions on an object hierarchy. |
| **Skeletal animation** | Vertex motion driven by a hierarchy of bones and skin weights. |
| **Morph target** | An alternate vertex shape blended into the base shape by a weight. |
| **Physics body** | A physics-engine object that stores motion and body behavior. |
| **Collider** | A simplified shape used by a physics engine to detect contact. |
| **Fixed timestep** | A constant simulation interval used to advance physics predictably. |

## Files, resources, and platform terms

| Term | Beginner-friendly meaning |
| --- | --- |
| **glTF / GLB** | A 3D asset format designed for transmitting and rendering models; GLB is its binary container form. |
| **Loader** | A utility that fetches and parses an asset into Three.js objects. |
| **Addon** | A separately imported Three.js utility, such as controls, loaders, or post-processing passes. |
| **GPU resource** | Graphics memory or state used by the renderer for items such as textures and geometry buffers. |
| **Dispose** | Explicitly release GPU-related resources that the application owns and no longer needs. |
| **Worker** | A separate JavaScript execution context without ordinary DOM access. |
| **OffscreenCanvas** | A canvas surface that can be used away from the DOM, including in supported worker workflows. |
| **WebGL** | A browser API for GPU-accelerated graphics; Three.js's WebGL renderer builds on it. |
| **WebXR** | Browser APIs for immersive AR/VR sessions and tracked input on compatible devices. |
| **CORS** | Browser rules that control whether a page may read resources from another origin. |
| **Context loss** | A browser event in which the WebGL graphics context becomes unavailable, sometimes temporarily. |
| **Visual regression** | A test that compares a new screenshot with an approved baseline to catch visible changes. |

## Quick reference patterns

### A basic render setup

```js
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(50, 1, 0.1, 100);
camera.position.z = 5;

const renderer = new THREE.WebGLRenderer({ antialias: true });
container.appendChild(renderer.domElement);
renderer.render(scene, camera);
```

The camera aspect and renderer size must be updated when the container changes size. In an app, initialize and dispose the renderer according to one clear owner.

### A frame loop with time-based motion

```js
let previous = performance.now();

function frame(now) {
  const deltaSeconds = (now - previous) / 1000;
  previous = now;
  object.rotation.y += deltaSeconds * 0.5;
  renderer.render(scene, camera);
  requestAnimationFrame(frame);
}

requestAnimationFrame(frame);
```

Use the renderer's `setAnimationLoop()` when the same renderer needs to support WebXR. Avoid starting more than one loop for the same viewer.

### Loading a glTF model

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
const gltf = await loader.loadAsync("/models/example.glb");
scene.add(gltf.scene);
console.log(gltf.animations.map((clip) => clip.name));
```

Handle loading errors, deploy referenced files, and keep license details for the asset. If the model contains animations, create an `AnimationMixer` and update it each frame.

### A practical troubleshooting order

1. **Blank canvas:** check canvas size, render call, camera, object transforms, materials, and console errors.
2. **Model missing:** inspect Network requests, URL casing, CORS, referenced files, and loader errors.
3. **Slow scene:** profile first; check frame timing, draw calls, texture size, pixel ratio, effects, and JavaScript work.
4. **Memory grows:** check repeated mounts, old model references, disposal, observers, listeners, and animation loops.
5. **Colors look wrong:** verify color-texture versus data-texture interpretation, output color space, tone mapping, and post-processing output.
6. **Input fails:** check event target, pointer coordinates, raycaster camera, object visibility, and keyboard/touch alternatives.

## How to keep learning

Use a progression that alternates reading and building:

1. Rebuild the foundational scene from Chapters 001–010 without copying line by line.
2. Make small experiments with transforms, materials, lights, and textures from Chapters 011–020.
3. Load your own licensed glTF model and inspect its hierarchy, materials, and clips.
4. Add pointer selection, animation, and a small interface with keyboard/touch controls.
5. Profile a representative scene and write down what measurement justified each optimization.
6. Build the capstone from Chapter 045, then make a second version using a framework only after the direct Three.js version is understandable.
7. Before using a new API, check the current official docs for the Three.js version installed in your project.

Keep a small notebook of questions and experiments. When something behaves unexpectedly, isolate it in a minimal scene. Change one variable at a time and record what changed. This is usually faster than copying a large example without understanding its assumptions.

## Final self-check

You are ready to move beyond these notes when you can explain, in your own words:

- how scene, camera, renderer, geometry, material, and texture work together;
- how local and world transforms relate;
- why a render loop uses delta time and when to use `setAnimationLoop()`;
- how an interaction ray becomes a selected object;
- which resources your viewer owns and when to dispose them;
- what your performance measurements do and do not tell you;
- how the page remains useful without the 3D canvas.

If one answer is unclear, revisit the linked chapter and rebuild a smaller example. The goal is not to memorize API names; it is to know how to investigate a scene and use the documentation confidently.

## Review exercises (with answers)

### 1. Which objects turn a scene into pixels?

**Answer:** The renderer draws the scene from the camera's viewpoint. Geometry and materials define how visible objects are shaped and shaded.

### 2. Is roughness a color texture?

**Answer:** No. A roughness map is numeric material data, while an albedo/base-color map is a color texture. Interpret each according to its purpose and the asset pipeline.

### 3. Why does a physics body need a collider?

**Answer:** The body stores motion and physical behavior; the collider gives the physics engine a shape for contact and collision detection. A visible Three.js mesh alone does not provide physics collisions.

### 4. What should happen when a viewer is permanently removed?

**Answer:** Stop its animation loop, disconnect observers, remove event listeners, dispose controls, and release the renderer and GPU resources it owns. Shared resources should only be disposed by their owner when no longer used.

### 5. Which asset server fixes a browser CORS rejection?

**Answer:** The server that hosts the requested asset must return appropriate CORS headers. The client cannot disable browser enforcement.

## Final challenge: explain and rebuild

Create a two-minute walkthrough of a small Three.js project. It should include a scene diagram, an explanation of one interaction, one performance measurement, a cleanup plan, a fallback for a failed canvas, and links to the official docs used. Then rebuild the scene from an empty project without copying the original source.

**Suggested answer / completion criteria:**

1. The diagram identifies scene, camera, renderer, and the main object hierarchy.
2. The interaction description traces user input to a ray or control and then to the changed scene state.
3. The measurement names what it measures and at least one limitation.
4. The cleanup plan names the viewer-owned loop, listeners, observers, controls, and GPU resources.
5. The fallback keeps important text and actions available when WebGL or a model fails.
6. The rebuild works from the notes and official API docs, with correct asset paths and no duplicate render loop.

## References

- [Three.js Manual](https://threejs.org/manual/)
- [Three.js API documentation](https://threejs.org/docs/)
- [Three.js examples](https://threejs.org/examples/)
- [Three.js repository and release history](https://github.com/mrdoob/three.js)
- [Khronos glTF learning resources](https://www.khronos.org/gltf/)
- [MDN Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
