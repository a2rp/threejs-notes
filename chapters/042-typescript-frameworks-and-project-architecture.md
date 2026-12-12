# Chapter 042: TypeScript, Frameworks, and Project Architecture

## What you will learn

As a Three.js project grows, keeping all code in one file makes loading, input, rendering, and cleanup hard to reason about. TypeScript can catch many mistakes before runtime, and framework integrations can help organize UI and scene components. They do not remove the need to understand the underlying scene, renderer, and resource lifecycles.

By the end, you will be able to:

- organize a Three.js application by responsibility;
- use types for scenes, cameras, meshes, loaders, and app state;
- keep setup and teardown together;
- understand the distinction between imperative Three.js and a React renderer such as React Three Fiber;
- avoid doing per-frame work through framework state updates.

## 1. Separate responsibilities

A small viewer can begin in one module, but a growing project benefits from clear boundaries. One possible structure is:

```text
src/
  app.ts                 # page setup and UI wiring
  viewer/
    Viewer.ts            # renderer, scene, camera, frame loop, resize
    createScene.ts       # scene objects and lights
    loadAssets.ts        # model and texture loading
    input.ts             # pointer and keyboard handling
    dispose.ts           # owned-resource cleanup helpers
  types/
    app-state.ts         # application-specific data shapes
public/
  models/
  textures/
```

These names are examples, not rules. Keep each module focused: `loadAssets` should not attach buttons, and a UI component should not silently create extra render loops. Pass dependencies explicitly where it improves clarity—for example, pass the scene or an `onSelect` callback to an input helper.

An application may have separate **UI state** and **scene state**. UI state includes selected product, loading status, and visible panel. Scene state includes camera transforms and object positions. Decide which system owns each value. If both React and an imperative Three.js class mutate the same camera, bugs become difficult to track.

## 2. Add TypeScript types

The Three.js Manual describes community-maintained TypeScript definitions. In a typical project, install `three` and the corresponding `@types/three` package according to the setup guide for your chosen Three.js version:

```sh
npm install three
npm install --save-dev typescript @types/three
```

Use types from Three.js to document what a function needs and returns:

```ts
import * as THREE from "three";

export function createScene(): {
  scene: THREE.Scene;
  camera: THREE.PerspectiveCamera;
  renderer: THREE.WebGLRenderer;
} {
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(50, 1, 0.1, 100);
  camera.position.z = 5;

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  return { scene, camera, renderer };
}
```

Typing a mesh reference makes its intent clear:

```ts
const boxGeometry = new THREE.BoxGeometry();
const boxMaterial = new THREE.MeshStandardMaterial({ color: "orange" });
const box: THREE.Mesh<THREE.BoxGeometry, THREE.MeshStandardMaterial> =
  new THREE.Mesh(boxGeometry, boxMaterial);
scene.add(box);
```

TypeScript catches errors such as misspelled properties or passing the wrong object type. It cannot prove that an asset exists, a GPU is fast enough, or a glTF file contains a clip with a particular name. Validate runtime data too.

## 3. Represent app state with data types

Use types for states that the application expects rather than scattering arbitrary strings:

```ts
export type ViewerStatus = "idle" | "loading" | "ready" | "error";

export interface ProductOption {
  id: string;
  label: string;
  modelUrl: string;
  color: number;
}

export interface ViewerState {
  status: ViewerStatus;
  selectedProductId: string | null;
  errorMessage?: string;
}
```

This makes UI states explicit. For example, a loading indicator appears for `loading`, while retry controls may appear for `error`. Still validate data received from a URL, API, storage, or user input; a TypeScript type is not runtime validation.

## 4. Give the viewer a lifecycle

An imperative viewer class can keep its renderer, observer, and animation frame together. The caller creates it once and calls `dispose()` when the owning UI is removed.

```ts
export class Viewer {
  private readonly renderer: THREE.WebGLRenderer;
  private readonly scene: THREE.Scene;
  private readonly camera: THREE.PerspectiveCamera;
  private readonly resizeObserver: ResizeObserver;
  private animationFrameId = 0;
  private disposed = false;

  constructor(private readonly container: HTMLElement) {
    this.scene = new THREE.Scene();
    this.camera = new THREE.PerspectiveCamera(50, 1, 0.1, 100);
    this.camera.position.z = 5;
    this.renderer = new THREE.WebGLRenderer({ antialias: true });
    this.container.appendChild(this.renderer.domElement);

    this.resizeObserver = new ResizeObserver(() => this.resize());
    this.resizeObserver.observe(container);
    this.resize();
    this.animate();
  }

  private resize(): void {
    const { width, height } = this.container.getBoundingClientRect();
    if (width <= 0 || height <= 0) return;
    this.renderer.setSize(width, height, false);
    this.camera.aspect = width / height;
    this.camera.updateProjectionMatrix();
  }

  private animate = (): void => {
    if (this.disposed) return;
    this.renderer.render(this.scene, this.camera);
    this.animationFrameId = requestAnimationFrame(this.animate);
  };

  dispose(): void {
    if (this.disposed) return;
    this.disposed = true;
    cancelAnimationFrame(this.animationFrameId);
    this.resizeObserver.disconnect();
    this.renderer.dispose();
    this.renderer.domElement.remove();
  }
}
```

This class owns the renderer but does not yet own or dispose scene geometries, materials, or textures. Add those resources to a scene-specific cleanup strategy. A reusable app might also inject the render loop rather than having each viewer create its own. The example demonstrates lifecycle grouping, not a universal framework.

## 5. Frameworks: choose one owner for the render loop

You can use Three.js directly with React, Vue, Svelte, or another UI framework. In that arrangement, the framework owns the HTML lifecycle while a viewer module imperatively owns the Three.js scene. Use component mount/unmount hooks to create and dispose the viewer. Keep UI data in framework state and pass deliberate commands or values into the viewer.

React Three Fiber (R3F) is a separate React renderer for Three.js. It lets you describe scene objects as React components and provides hooks such as `useFrame`. It is not simply a wrapper around a manually created renderer. If you choose R3F, let its `<Canvas>` own the renderer and its render loop. Do not create a second Three.js renderer inside the same canvas.

```tsx
import { useRef } from "react";
import { Canvas, useFrame } from "@react-three/fiber";
import type { Mesh } from "three";

function SpinningBox() {
  const meshRef = useRef<Mesh>(null);

  useFrame((_state, delta) => {
    if (meshRef.current) {
      meshRef.current.rotation.y += delta * 0.6;
    }
  });

  return (
    <mesh ref={meshRef}>
      <boxGeometry />
      <meshStandardMaterial color="orange" />
    </mesh>
  );
}

export function ProductPreview() {
  return (
    <Canvas camera={{ position: [0, 0, 5] }}>
      <ambientLight intensity={1} />
      <SpinningBox />
    </Canvas>
  );
}
```

Hooks such as `useFrame` must be used within the R3F canvas context. Avoid calling React `setState` for every animation frame; frequent state updates can trigger unnecessary UI work. Mutate the Three.js object through a ref for continuous motion, and use React state for meaningful, lower-frequency UI changes. Check the R3F documentation for its version-specific setup and typing guidance.

## 6. Keep frame logic predictable

Keep the render loop small: update animations and controls, then render. Move network loading, button wiring, and long computations out of the per-frame callback. Use elapsed time or delta rather than an assumed number of frames per second. For multiple scenes or views, centralize scheduling when appropriate.

When code grows, add boundaries only when they clarify responsibilities. An abstraction that hides every Three.js concept can make debugging harder for a beginner. A good module name tells the reader what it owns and what it cleans up.

## Exercises (with answers)

### 1. Who owns the renderer in R3F?

**Answer:** The R3F `<Canvas>` renderer. Do not manually create a second renderer for the same canvas.

### 2. Should every frame call React `setState`?

**Answer:** Usually not. Use a ref and `useFrame` to update Three.js object transforms continuously. Reserve React state for meaningful UI state changes.

### 3. Does an interface validate an API response?

**Answer:** No. TypeScript types are removed at runtime. Validate external data before treating it as a `ProductOption` or other typed value.

### 4. Why does `Viewer.dispose()` cancel its loop?

**Answer:** The viewer owns the scheduled animation callback. Canceling it prevents a removed viewer from continuing to render and retaining objects.

## Challenge: typed product viewer

Create a typed viewer with a `ProductOption` list, loading/ready/error status, a typed product selector, and a `dispose()` method. Implement either a vanilla Three.js viewer integrated into a framework component lifecycle or an R3F version. Do not mix the two renderer ownership models.

**Suggested solution checklist:**

1. Define the option and status types.
2. Validate external product data before rendering.
3. Keep scene setup, loading, UI, and cleanup responsibilities clear.
4. Ensure there is exactly one owner for the renderer and frame loop.
5. Cancel animation and disconnect observers when the component is removed.
6. Show an error state if a model fails instead of leaving a permanent blank canvas.

## Key takeaways

- Organize a growing viewer by responsibility and explicit ownership.
- TypeScript helps catch code mistakes but cannot validate runtime files or device capabilities.
- Pair setup with teardown so loops, observers, listeners, and renderers are released.
- Direct Three.js and React Three Fiber are different integration models; choose who owns the renderer.
- Use per-frame mutation for animation and framework state for meaningful UI changes.

## References

- [Three.js Manual: Installation and TypeScript types](https://threejs.org/manual/pages/installation.html)
- [Three.js type definitions](https://github.com/three-types/three-ts-types)
- [React Three Fiber: Hooks](https://r3f.docs.pmnd.rs/api/hooks)
- [React Three Fiber: TypeScript](https://r3f.docs.pmnd.rs/next/api/typescript)
