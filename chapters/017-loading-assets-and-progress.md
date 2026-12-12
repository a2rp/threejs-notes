# Chapter 017: Loading Assets and Progress

## Goals

Load files asynchronously, show useful progress and error states, share a `LoadingManager` across loaders, and understand the difference between a request finishing and an asset being ready to display.

## Asset loading is asynchronous

Images, models, audio, and other files arrive after a network request. Your page should not block while waiting. Three.js loaders provide callback APIs and promise-based `loadAsync()` methods. Promises work naturally with `async`/`await` and `try`/`catch`.

```js
const textureLoader = new THREE.TextureLoader();

try {
  const texture = await textureLoader.loadAsync('/textures/stone.jpg');
  material.map = texture;
  material.needsUpdate = true;
} catch (error) {
  showError('The texture could not be loaded. Check the file path and try again.');
  console.error(error);
}
```

The example assumes it runs inside an `async` function. A loading failure should produce a visible, understandable state. A blank page with only a console stack trace is difficult for a learner or end user to recover from.

## Track several assets with LoadingManager

Create one `LoadingManager` and pass it to loaders that belong to the same loading task. Its callbacks report when items start, progress, finish, or fail.

```js
const progress = document.querySelector('#load-progress');
const status = document.querySelector('#load-status');

const manager = new THREE.LoadingManager();
manager.onStart = (url, loaded, total) => {
  status.textContent = `Loading ${loaded + 1} of ${total}`;
};
manager.onProgress = (url, loaded, total) => {
  const percent = total > 0 ? Math.round((loaded / total) * 100) : 0;
  progress.value = percent;
  status.textContent = `Loaded ${loaded} of ${total} files`;
};
manager.onLoad = () => {
  status.textContent = 'All requested assets are ready.';
};
manager.onError = (url) => {
  status.textContent = `Could not load an asset: ${url}`;
};

const textureLoader = new THREE.TextureLoader(manager);
const modelLoader = new GLTFLoader(manager);
```

In a real interface, avoid exposing sensitive filesystem paths or query tokens in error messages. Use a user-friendly message and keep diagnostic details in a controlled developer log.

## Build a coordinated loading task

```js
async function loadSceneAssets() {
  const textureLoader = new THREE.TextureLoader(manager);
  const gltfLoader = new GLTFLoader(manager);

  const [colorMap, gltf] = await Promise.all([
    textureLoader.loadAsync('/textures/floor-color.jpg'),
    gltfLoader.loadAsync('/models/room.glb'),
  ]);

  colorMap.colorSpace = THREE.SRGBColorSpace;
  floorMaterial.map = colorMap;
  scene.add(gltf.scene);
  return gltf;
}
```

`Promise.all` is convenient when every asset is required for the scene. If one request rejects, the promise rejects even though another request may still be completing. For optional assets, load them separately and provide a fallback. A loading manager's callbacks count loader items; they do not necessarily represent the percentage of bytes downloaded, so describe the progress accurately.

## Configure a path prefix

`LoadingManager` can rewrite URLs or define a path prefix. This is useful for hosting assets under a configured base path. Keep the mapping explicit and do not use untrusted user input as an asset URL.

```js
manager.setURLModifier((url) => {
  if (url.startsWith('/models/')) return `/static${url}`;
  return url;
});
```

For production deployments under a subdirectory, verify the generated asset URLs in the deployed environment. A path that works at `/` may fail under `/my-app/`.

## Progress is not the same as readiness

An asset request completing does not guarantee the scene looks correct. A model may contain no expected mesh, a texture may have wrong color-space metadata, or a shader may fail on a particular device. After loading, validate the data you need and handle missing pieces.

```js
const gltf = await gltfLoader.loadAsync('/models/product.glb');
if (!gltf.scene) {
  throw new Error('The model file did not contain a scene.');
}
scene.add(gltf.scene);
```

Show a loading state, a success state, and a failure state. Provide a retry where it makes sense. Keep the previous usable scene visible while a replacement loads if that improves the experience.

## Common problems

- **404:** check the exact filename, capitalization, and public asset directory.
- **CORS error:** the asset server must permit the browser origin; use a proper host configuration rather than disabling browser security.
- **Progress stays at zero:** ensure the correct manager was passed to each loader and that requests actually started.
- **Progress reaches 100% but no model appears:** inspect the loaded scene graph and material, then check the camera framing.
- **A texture appears gray or incorrect:** check color-space assignment and the material map property.
- **Only works in development:** test production asset base paths and network requests after building.

## Exercises

1. What does `loadAsync()` return?
2. What does a `LoadingManager` count in `onProgress`?
3. Why can `Promise.all` be a poor choice for optional assets?
4. Does 100% loader progress guarantee that the model will be visible?

### Answers

1. A promise that resolves with the loaded asset or rejects if loading fails.
2. Loader items that have completed compared with the total items known to the manager, not necessarily byte-level progress.
3. One rejected request rejects the combined promise, even if other optional assets are still loading or could have succeeded independently.
4. No. The model may be outside the camera view, have unexpected structure, or encounter rendering/material issues.

## Challenge: loading panel with recovery

Load a model and one texture in parallel. Show a progress bar and status text. If the model is required but the texture is optional, use a neutral fallback material when the texture fails and keep the model available.

### Example solution outline

Use one manager for the task and two loaders. Await the required model in a `try` block. Load the optional texture with its own `try`/`catch`; on failure leave the fallback color in place and explain that the optional texture is unavailable. Update a semantic `<progress>` element and status text from manager callbacks. Keep technical errors out of the user-facing message.

## Key takeaways

- Asset loading is asynchronous; handle success, failure, and retry states.
- A shared LoadingManager coordinates loader-item progress.
- Loader progress counts files, not necessarily downloaded bytes or visual readiness.
- Validate loaded structure and test asset paths in production.

## References

- [Three.js API: LoadingManager](https://threejs.org/docs/#api/en/loaders/LoadingManager)
- [Three.js API: Loader.loadAsync](https://threejs.org/docs/#api/en/loaders/Loader.loadAsync)
- [Three.js API: TextureLoader](https://threejs.org/docs/#api/en/loaders/TextureLoader)
- [Three.js Manual: Loading a .glTF file](https://threejs.org/manual/pages/load-gltf.html)
