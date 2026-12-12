# Chapter 003: Your First Three.js Scene

## Goals

In this chapter you will create a scene, add a camera and one visible object, and ask the renderer to draw them. By the end, you will know which objects are essential for a first frame and how to diagnose the classic blank canvas.

## The smallest useful scene

A basic Three.js scene needs three things to make an image: a `Scene`, a `Camera`, and a `WebGLRenderer`. To give the camera something to see, add a `Mesh` to the scene. A mesh combines a geometry (shape data) with a material (surface appearance).

If you used the Vite project from Chapter 002, open `index.html` and make sure it has a mount point and a module script. This example lets Three.js create the canvas and appends it to the page.

```html
<body>
  <script type="module" src="/src/main.js"></script>
</body>
```

Set the page to fill the browser window. Put this in `src/style.css`:

```css
html,
body {
  width: 100%;
  height: 100%;
  margin: 0;
}

body {
  overflow: hidden;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
}
```

Now replace `src/main.js` with the scene setup:

```js
import './style.css';
import * as THREE from 'three';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20232a);

const camera = new THREE.PerspectiveCamera(
  60, // vertical field of view, in degrees
  window.innerWidth / window.innerHeight,
  0.1, // nearest visible distance
  100, // farthest visible distance
);
camera.position.z = 4;

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const geometry = new THREE.BoxGeometry(1, 1, 1);
const material = new THREE.MeshBasicMaterial({ color: 0x43a6df });
const cube = new THREE.Mesh(geometry, material);
scene.add(cube);

renderer.render(scene, camera);
```

Start the project with `npm run dev` and open the localhost address. You should see a blue square-like face against a dark background. The cube looks flat because the camera is looking almost straight at one face. The next chapters explain transforms and camera movement, which will help reveal its depth.

## Read the code in order

1. `new THREE.Scene()` creates the container that will be drawn.
2. `PerspectiveCamera` describes a perspective view. Its aspect ratio should match the canvas shape.
3. `WebGLRenderer` creates a canvas and manages drawing through the browser graphics system.
4. `BoxGeometry` supplies the cube's vertex data.
5. `MeshBasicMaterial` gives the cube a color that does not depend on lights.
6. `Mesh` combines the geometry and material. Adding it to the scene makes it part of the scene graph.
7. `renderer.render(scene, camera)` draws one frame.

The camera is at the origin by default and looks down its local negative Z direction. The cube is also at the origin, so we move the camera back to `z = 4`. The camera's near/far range includes the cube, so it is not clipped.

## Why use MeshBasicMaterial here?

`MeshBasicMaterial` is intentionally simple: its color is visible without lights. That makes it a useful first material when learning the scene setup. It does not show realistic shading. In later lighting chapters, use a light-reactive material such as `MeshStandardMaterial` and add suitable lights.

## A common debugging sequence

When the canvas is blank, check one thing at a time:

- Is the browser showing the right page and did the dev server start?
- Does the JavaScript import successfully? Look at the browser console.
- Is the mesh added to the scene?
- Is the camera aimed at the mesh and positioned far enough away?
- Is the mesh between the camera's near and far clipping distances?
- Did the code call `renderer.render(scene, camera)`?
- Is the renderer's canvas in the document and given visible dimensions?

Useful temporary checks include `console.log(scene.children)` and `console.log(camera.position)`. Remove noisy debugging logs when the issue is fixed.

## Exercises

1. Which call creates the canvas and draws the scene?
2. What two objects are combined to construct a mesh?
3. Why is the camera moved to `z = 4` in the example?
4. Change the background color to a light gray. Which line controls it?

### Answers

1. `renderer.render(scene, camera)` draws a frame; `WebGLRenderer` owns the canvas.
2. A geometry and a material.
3. The camera begins at the origin and looks down negative Z. The cube is at the origin, so moving the camera to positive Z lets it see the cube from in front.
4. The `scene.background` assignment controls the background. For example, use `new THREE.Color(0xdedede)`.

## Challenge: add a second object

Add a green sphere beside the cube. Choose a sphere geometry and a `MeshBasicMaterial`. Set its position so the sphere does not overlap the cube, add it to the scene, and render both objects.

### One solution

```js
const sphereGeometry = new THREE.SphereGeometry(0.5, 24, 16);
const sphereMaterial = new THREE.MeshBasicMaterial({ color: 0x55cc77 });
const sphere = new THREE.Mesh(sphereGeometry, sphereMaterial);
sphere.position.x = 1.5;
scene.add(sphere);

renderer.render(scene, camera);
```

The values `24` and `16` control the sphere's segment counts. Higher counts make a smoother silhouette but add more vertices. Keep them modest for a simple object.

## Key takeaways

- A first frame comes from a scene, a camera, and a renderer.
- A mesh needs geometry and material, and it must be added to the scene.
- The camera position and clipping range determine whether an object is visible.
- `MeshBasicMaterial` is easy to see but does not respond to lighting.

## References

- [Three.js Manual: Creating a Scene](https://threejs.org/manual/pages/creating-a-scene.html)
- [Three.js API: Scene](https://threejs.org/docs/#api/en/scenes/Scene)
- [Three.js API: PerspectiveCamera](https://threejs.org/docs/#api/en/cameras/PerspectiveCamera)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/#api/en/renderers/WebGLRenderer)
