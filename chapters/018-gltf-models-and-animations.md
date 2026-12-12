# Chapter 018: glTF Models and Animations

## Goals

Load a glTF asset with the official addon, inspect its scene hierarchy and animations, place it in your own scene, and troubleshoot common model-import problems.

## Why glTF is a useful web format

glTF is designed to transmit 3D scenes and assets. It can describe meshes, materials, textures, cameras, nodes, and animations. A `.glb` file packages data into a binary file; a `.gltf` file is a JSON document that may reference separate binary and image files. Both are supported by `GLTFLoader`.

The model's scale, origin, material settings, and hierarchy are authored in a 3D tool. A technically valid model may still need adjustment in your application. Inspect it instead of assuming it is centered, correctly scaled, or named as expected.

## Import the loader addon

`GLTFLoader` is an addon, so import it explicitly. Store the model under Vite's `public/models` directory, then load it from the browser path.

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const loader = new GLTFLoader();

try {
  const gltf = await loader.loadAsync('/models/robot.glb');
  scene.add(gltf.scene);
  console.log('Loaded animation clips:', gltf.animations.length);
} catch (error) {
  showError('The 3D model could not be loaded.');
  console.error(error);
}
```

`loadAsync` returns a glTF result object. Its `scene` is the default scene to add to your Three.js scene. The result can also include other scenes, animation clips, cameras, and asset metadata. Do not add the `animations` array as though it were a scene object.

## Inspect the model hierarchy

Model node names are useful when you want to find a particular part. Traverse the loaded scene and print each object's type and name:

```js
gltf.scene.traverse((object) => {
  console.log(object.type, object.name || '(unnamed)');
});

const wheel = gltf.scene.getObjectByName('WheelFrontLeft');
if (wheel) wheel.rotation.x += 0.1;
```

Names depend on the source asset and exporter. Check that a lookup succeeded before using the result. For application code, cache important object references after loading rather than searching the entire tree on every frame.

## Position and scale the root

Treat the loaded root as one object. Put it in a wrapper group if you need a separate application-level transform while preserving the model's internal transforms:

```js
const modelRoot = new THREE.Group();
modelRoot.add(gltf.scene);
scene.add(modelRoot);

modelRoot.position.set(0, 0, -2);
modelRoot.scale.setScalar(0.5);
```

If the model is not visible, check its dimensions with a `Box3`, inspect the camera, and verify lighting. A model may be very small or very large relative to the camera clipping range. Avoid applying arbitrary scale factors until you know the model's actual bounds.

```js
const bounds = new THREE.Box3().setFromObject(gltf.scene);
const size = bounds.getSize(new THREE.Vector3());
const center = bounds.getCenter(new THREE.Vector3());
console.log({ size: size.toArray(), center: center.toArray() });
```

Centering a model changes its root placement. If animation tracks are authored relative to a particular root, apply framing through a parent wrapper instead of moving the animated root's internal nodes.

## Play embedded animations

Animation clips are stored in `gltf.animations`. Use an `AnimationMixer` for the loaded root, then update it each frame. Chapter 015 explains loop modes and cross-fades in more depth.

```js
const mixer = new THREE.AnimationMixer(gltf.scene);
const firstClip = gltf.animations[0];
if (firstClip) mixer.clipAction(firstClip).play();

function animate(deltaSeconds) {
  mixer.update(deltaSeconds);
  renderer.render(scene, camera);
}
```

Use `gltf.animations.find((clip) => clip.name === 'Walk')` when you need a named clip. Always handle the case where the clip is absent.

## Materials, textures, and optional extensions

glTF can carry PBR materials and textures. If an imported material looks different than expected, inspect the source model, lighting, environment, and output color pipeline before replacing all materials. If you do replace a material, check whether several meshes share the original material.

Some files use optional compression or texture extensions. These may require additional decoders or loader configuration, such as a Draco decoder or KTX2 support. Use the configuration documented for the exact format and Three.js version that produced the asset. Do not assume every `.glb` can be decoded with the default loader configuration.

## Asset rights and production use

Before publishing a model, verify the license, attribution requirements, and redistribution terms. A file being downloadable does not mean it is free for every use. Keep model files and decoder assets under an intentional hosting path, and test their network requests after production build and deployment.

## Common import problems

- **Nothing appears:** check the console and network panel, then inspect bounds and camera framing.
- **Model is black:** add appropriate lights and check material/environment assumptions.
- **Textures are missing:** inspect relative references in a `.gltf` file and check server paths/CORS.
- **Model is distorted:** preview it in a glTF viewer and compare the source export settings.
- **Animations do not play:** confirm `gltf.animations` is nonempty, create an `AnimationMixer`, and call `mixer.update(deltaSeconds)`.
- **A compressed model fails:** configure the decoder required by its compression extension.

## Exercises

1. What is the difference between `.glb` and `.gltf` packaging?
2. Which property of the loader result contains the default scene?
3. Where are animation clips stored?
4. Why should a model's license be checked before deploying it?

### Answers

1. `.glb` packages data in a binary container; `.gltf` is a JSON document that may reference separate binary and image files.
2. `gltf.scene`.
3. `gltf.animations`.
4. Download availability does not establish permission to redistribute or use the model; the license may require attribution or restrict use.

## Challenge: create a model viewer

Load a glTF model, display a loading state, frame the model using its measured bounds, and show a list of animation clip names. Add a Play button for one named clip and display a friendly error if the model or clip is unavailable.

### Example solution outline

Use `GLTFLoader.loadAsync` inside `try`/`catch`. Add the default scene to a wrapper group and calculate its `Box3`. Adjust the wrapper and camera using the measured center and size. Print the clip names from `gltf.animations`, find the selected clip safely, create or reuse an `AnimationMixer`, play the action, and update the mixer with delta time.

## Key takeaways

- Use the official `GLTFLoader` addon and add `gltf.scene` to your scene.
- Inspect bounds, node names, materials, and animation clips after loading.
- Use an `AnimationMixer` for embedded clips and update it every frame.
- Verify optional compression setup, asset paths, and usage rights.

## References

- [Three.js Manual: Loading a glTF file](https://threejs.org/manual/pages/load-gltf.html)
- [Three.js API: GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
- [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
