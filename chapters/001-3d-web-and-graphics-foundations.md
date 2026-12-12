# Chapter 001: 3D, the Web, and Graphics Foundations

## What you will learn

By the end of this chapter, you will be able to explain what a 3D scene is, name the main parts of a Three.js application, describe the trip from a 3D object to pixels on a screen, and distinguish a 3D library from the browser graphics API beneath it.

## 3D graphics in everyday language

A normal web page is mostly a collection of two-dimensional boxes: text, buttons, images, and panels. A 3D scene adds another coordinate so an object can sit in front of, behind, or beside another object. The browser still displays a flat rectangle of pixels. The 3D program calculates what a camera would see and paints that view into a canvas.

Think of a small virtual photo studio:

- The **scene** is the studio and everything placed in it.
- A **mesh** is a visible object, such as a cube or a chair.
- Its **geometry** describes the shape and points that form it.
- Its **material** describes how its surface looks.
- **Lights** influence the appearance of materials that react to light.
- A **camera** chooses the view, like a photographer framing a shot.
- The **renderer** turns the scene and camera into pixels on an HTML canvas.

The analogy is useful, but remember that the objects are data and math. Three.js does not create a physical studio; it prepares instructions that the graphics hardware can draw.

## What Three.js is—and what it is not

Three.js is a JavaScript 3D library. It supplies useful building blocks such as scenes, cameras, geometries, materials, lights, loaders, and renderers. Without a library, a developer would have to work much closer to a low-level graphics API and manage many details manually.

WebGL is a browser API for drawing graphics with the GPU. Three.js can use WebGL to render a scene, and its renderer handles much of the setup for you. The library is not a game engine with every feature built in: physics, networked multiplayer, complex editing tools, and application-specific user interfaces usually require additional code or another library.

## From object data to a picture

When a frame is drawn, the renderer roughly follows this path:

1. Read the camera position and projection.
2. Read each visible object's geometry, material, and transform.
3. Prepare the relevant lights, textures, and render state.
4. Ask the graphics system to draw triangles and other primitives.
5. Put the resulting pixels in the canvas.

This explains a common beginner surprise: creating a mesh does not automatically make it visible. The mesh must be added to a scene, the camera must point at it, and the renderer must render that scene with that camera.

```text
geometry + material -> mesh
scene + camera + mesh -> renderer.render(scene, camera)
renderer -> pixels in the canvas
```

The arrow diagram is a mental model, not a literal list of JavaScript function calls. Later chapters turn each part into working code.

## Coordinates and the camera

A 3D point has three coordinates, usually written `(x, y, z)`. In a typical Three.js scene, `x` moves left or right, `y` moves up or down, and `z` moves toward or away from the viewer. The camera determines what “toward the viewer” means in the final picture. Moving an object does not move the camera, and moving the camera does not move the object.

For example, placing a cube at `(0, 0, 0)` means it is at the scene's origin. Moving it to `(2, 0, 0)` changes its horizontal position. A perspective camera makes distant objects look smaller; an orthographic camera keeps apparent size independent of distance, which is useful for diagrams and some strategy games.

These coordinates are scene units, not automatically meters or pixels. A project can choose that one unit represents a meter, a centimeter, or simply one convenient step. Consistency matters more than the label.

## What JavaScript you need

You do not need advanced mathematics to begin. You should be comfortable with variables, objects, functions, arrays, imports, and basic DOM work. Three.js examples often use ES modules and asynchronous functions. We will explain unfamiliar syntax as it appears.

Useful JavaScript ideas include:

```js
const position = { x: 0, y: 1, z: 0 };
const moveRight = (amount) => {
  position.x += amount;
};

moveRight(2);
console.log(position.x); // 2
```

This example is ordinary JavaScript, not Three.js. A Three.js object's `position` is a vector-like object with methods and properties, but the idea of changing coordinates is similar.

## Exercises

1. In your own words, what does the renderer produce?
2. A cube exists in JavaScript but is not visible. Name three things you would check.
3. Match each item to its job: camera, geometry, material, scene.
4. If an object moves from `(0, 0, 0)` to `(0, 2, 0)`, which coordinate changed?

### Answers

1. It produces a two-dimensional image of the 3D scene and displays it in a canvas.
2. Check that the mesh is added to the scene, that the camera can see it, and that `renderer.render(scene, camera)` is called. Also check clipping range and material/light requirements.
3. The camera chooses a view; geometry describes shape; material describes surface appearance; the scene is the container/root for objects being rendered.
4. The `y` coordinate changed, so the object moved along the vertical scene axis in the usual coordinate convention.

## Challenge: explain the pipeline

Explain how a colored cube becomes visible on a web page. Use these words: geometry, material, mesh, scene, camera, renderer, canvas. Then draw the same process as a seven-item flow diagram.

### One possible answer

Geometry describes the cube's shape, and a material describes its color and surface. Combining them creates a mesh. The mesh is added to a scene. A camera chooses which part of the scene to view. The renderer draws that view into a canvas, and the canvas appears in the web page.

## Key takeaways

- Three.js is a JavaScript 3D library; the browser still displays a flat canvas of pixels.
- A visible object usually combines geometry and material in a mesh.
- A scene, camera, and renderer work together to produce a frame.
- Coordinates are scene units, and a camera controls the view.

## References

- [Three.js Manual: Fundamentals](https://threejs.org/manual/pages/fundamentals.html)
- [Three.js Manual: Creating a Scene](https://threejs.org/manual/pages/creating-a-scene.html)
- [Three.js Manual: Scene Graph](https://threejs.org/manual/pages/scenegraph.html)
