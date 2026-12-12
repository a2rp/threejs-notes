# Chapter 041: Debugging, Context Loss, and Browser Support

## What you will learn

WebGL can fail for many reasons: a shader does not compile, an asset cannot load, the device runs out of GPU resources, or the browser loses the graphics context. A robust 3D page reports useful errors, keeps a non-WebGL path where practical, and tests on more than one device.

By the end, you will be able to:

- investigate a blank or broken scene systematically;
- read browser console, network, and shader errors;
- respond to WebGL context loss and restoration;
- check capabilities and provide a useful fallback;
- test on representative browsers and graphics hardware.

## 1. Start with a minimal reproduction

When the canvas is blank, resist changing five things at once. Reduce the scene to the smallest known-good case: create a renderer, scene, camera, a basic material object, and one render call. Then add lighting, textures, loaders, post-processing, and custom shaders one part at a time.

Check these common causes:

1. **Canvas size:** Is its CSS width and height greater than zero?
2. **Camera:** Is the object inside the camera's view and clipping range?
3. **Transforms:** Is the object far away, scaled to zero, or facing away due to an unexpected transform?
4. **Lighting/material:** Does a standard material have usable lighting? Test with a basic material to isolate it.
5. **Loading:** Did the file request succeed? Check URL paths, CORS, and network errors.
6. **Shader:** Is there a compile or link error in the browser console?
7. **Rendering loop:** Is the renderer actually called after the scene changes?

Make the canvas background temporarily bright and use a wireframe or basic material during diagnosis. Log object positions and verify that expected objects are in the scene. A minimal reproduction helps separate Three.js behavior from application code and asset problems.

## 2. Use browser developer tools

The console provides JavaScript errors, warnings, and often shader compilation diagnostics. The Network panel helps find 404 files, incorrect content types, blocked cross-origin requests, and slow downloads. The Performance panel can identify long JavaScript tasks and frame stalls. GPU inspection tools depend on browser and device, so do not assume every user has the same debugging features.

Keep shader error checking enabled during development. Three.js exposes renderer debug settings; custom shader errors should be read alongside the actual GLSL source and compile log. A shader may compile on one GPU and fail on another due to different capabilities or precision behavior.

```js
renderer.debug.checkShaderErrors = true;

try {
  renderer.render(scene, camera);
} catch (error) {
  console.error("Rendering failed:", error);
  showFallbackMessage("This device could not render the 3D preview.");
}
```

Not every GPU issue throws a JavaScript exception, so a `try/catch` is not a substitute for checking browser diagnostics. In production, log useful context without exposing sensitive data, and provide a message that lets the rest of the page remain usable.

## 3. Handle WebGL context loss

The WebGL context is the browser-managed connection to graphics resources. The browser can lose it due to GPU resets, resource pressure, driver changes, or testing tools. During loss, the canvas cannot render. A context-restored event indicates that the browser has restored the underlying context.

```js
const canvas = renderer.domElement;

canvas.addEventListener("webglcontextlost", () => {
  status.textContent = "Graphics context lost. Waiting for recovery…";
  pauseAppUpdates();
});

canvas.addEventListener("webglcontextrestored", () => {
  status.textContent = "Graphics context restored. Resuming the preview…";
  resumeAppUpdates();
});
```

Three.js manages its renderer's WebGL context lifecycle. Do not create a second renderer over the same canvas in response to a context event. Keep your source scene and asset information available so your application can rebuild app-level state if needed. If you use raw WebGL directly, follow the WebGL context event requirements, including the browser's restoration behavior. Avoid preventing default on events handled by Three.js unless the Three.js version and integration specifically require it.

`WebGLRenderer` exposes `forceContextLoss()` and `forceContextRestore()` for controlled testing when the necessary extension is supported. Use these methods only in a test or debug flow, not as ordinary production recovery.

```js
// Development-only test button handler:
document.querySelector("#simulate-loss").addEventListener("click", () => {
  renderer.forceContextLoss();
});
```

Test that your interface does not freeze or claim the preview is still active while the context is lost. Some devices may take time to restore or may fail to restore; keep an alternate content path.

## 4. Check capabilities and degrade gracefully

WebGL 2, shader precision, extensions, maximum texture sizes, and available memory differ by device. Check the capabilities relevant to the feature you need instead of assuming support. If a feature is optional, use a simpler material or effect when it is absent.

```js
const maxTextureSize = renderer.capabilities.maxTextureSize;
console.log("Maximum supported texture dimension:", maxTextureSize);

if (!renderer.capabilities.isWebGL2) {
  showStatus("Using the basic preview mode on this device.");
}
```

Capability properties evolve; consult the current renderer API and test the actual feature you rely on. A capability value does not promise that a complex scene will fit in memory or run smoothly. Limit texture dimensions, provide a static image or 2D information when rendering is unavailable, and avoid treating an unsupported feature as a fatal page error.

For simple detection before renderer creation, check whether the browser can create the needed context, but still handle renderer construction failure:

```js
function canCreateWebGL2() {
  const testCanvas = document.createElement("canvas");
  return Boolean(testCanvas.getContext("webgl2"));
}

if (!canCreateWebGL2()) {
  showFallbackMessage("A WebGL 2 preview is unavailable in this browser.");
} else {
  startThreeViewer();
}
```

Context availability tests can consume resources if you keep many test contexts alive. Use a temporary canvas and do not create multiple test renderers just to check support.

## 5. Diagnose assets and deployment

A model that works locally can fail after deployment because file paths are case-sensitive, the base URL changes, or the server blocks cross-origin resources. Check the actual deployed network requests. Use relative or configured public asset URLs consistently. Check licenses and attribution requirements for models, textures, and environment maps.

For a loaded glTF, inspect errors from `loadAsync`, verify that referenced textures and buffers are uploaded, and log progress for large downloads. A GLB file may contain embedded assets, while a `.gltf` file may reference separate files that must also be deployed. Don't assume one file was the whole asset package.

## 6. Build a browser/device test matrix

Choose tests based on the audience: desktop integrated graphics, a lower-powered phone, a high-density display, a browser with WebGL disabled, and a headset if using XR. Test the first load, repeated model replacement, resizing, tab background/foreground transitions, and a long-running session.

Automated tests can verify that the viewer initializes and that buttons work, but screenshots can vary by GPU and driver. Keep visual expectations tolerant where appropriate. Always manually inspect rendering on the devices most likely to be used.

## Exercises (with answers)

### 1. The canvas is black but there are no JavaScript errors. What do you inspect?

**Answer:** Check canvas dimensions, camera position/aspect/clipping, whether the render loop runs, object transforms, material/lighting, and the browser's shader diagnostics. Reduce the scene to a basic material object.

### 2. Should you create a new renderer after context restoration?

**Answer:** Not automatically. Three.js manages the renderer context lifecycle. Keep application state and follow current Three.js guidance rather than creating another renderer over the same canvas from an event handler.

### 3. Is WebGL 2 support a performance guarantee?

**Answer:** No. It only indicates API availability. Scene complexity, memory, shader cost, and device speed still matter.

### 4. A `.gltf` works on your machine but not production. What might be missing?

**Answer:** Referenced buffers or textures may not have been deployed, URLs may be incorrect or case-mismatched, or server/CORS policy may block the requests.

## Challenge: make a recoverable viewer

Add a status region and fallback image to a small Three.js viewer. Handle initialization errors and listen for context loss/restoration. Add a development-only button to simulate loss when supported. Test a bad asset URL and a context-loss cycle.

**Suggested solution checklist:**

1. Keep fallback text and image in HTML outside the renderer canvas.
2. Catch renderer creation and asset loading errors and show a clear status.
3. Pause expensive application updates while the context is unavailable.
4. Let Three.js manage its renderer context; do not create another renderer in an event callback.
5. Test at least one low-powered device and one unsupported/failing path.
6. Confirm that recovery or fallback leaves the rest of the page usable.

## Key takeaways

- Reduce a rendering bug to a minimal scene and inspect console, network, and performance tools.
- WebGL context loss can happen; communicate it and preserve application state for recovery.
- Three.js manages its renderer context; avoid duplicate renderers on the same canvas.
- Feature detection is not a promise of adequate performance.
- Test asset deployment and real target devices, and retain useful non-WebGL content.

## References

- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
- [MDN: `webglcontextlost` event](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextlost_event)
- [MDN: `webglcontextrestored` event](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextrestored_event)
- [Three.js Manual](https://threejs.org/manual/)
