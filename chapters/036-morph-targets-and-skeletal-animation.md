# Chapter 036: Morph Targets and Skeletal Animation

## What you will learn

Animated models often arrive with their motion authored in a 3D tool. Three.js can play animation clips from a glTF model using `AnimationMixer` and `AnimationAction`. It can also blend morph targets by changing weights on a mesh. This chapter explains how to load, play, switch, inspect, and clean up those animations.

By the end, you will be able to:

- identify the difference between skeletal animation and morph targets;
- load a glTF model and inspect its clips;
- update an animation mixer using elapsed seconds;
- switch or cross-fade actions and respond to user controls;
- change morph target influences and retire animation state safely.

## 1. Two common animation techniques

### Skeletal animation

A skeleton is a hierarchy of bones. Vertices carry bone indices and weights that tell the renderer which bones affect them. Moving a bone changes the position of its weighted vertices. This is useful for characters and articulated objects because one animation can move many parts of the mesh together. Authoring the rig and skin weights is usually done in a 3D content tool; a loader imports the result.

### Morph targets

A morph target stores an alternate set of vertex positions, often representing a facial expression, mouth shape, or a small deformation. A weight controls how strongly the base shape blends toward each target. Morphs are useful for expressions and shape changes, but many independent targets can increase data and rendering cost.

These approaches can be combined. A character may use skeletal motion for walking and morph targets for facial expressions. For a beginner project, inspect the asset first: a model may contain no animation clips or morph targets at all.

## 2. Load an animated glTF asset

`GLTFLoader` is a Three.js addon and must be imported explicitly. A glTF result commonly contains a scene root, animation clips, and optionally cameras or other scenes.

```js
import * as THREE from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
const gltf = await loader.loadAsync("/models/character.glb");

const characterRoot = gltf.scene;
scene.add(characterRoot);

console.log("Available clips:", gltf.animations.map((clip) => clip.name));
```

The model's bones, mesh, and materials are usually arranged below `gltf.scene`. Add the root once and move or rotate that root to place the character. Individual animation tracks target objects inside the hierarchy, so renaming or restructuring children after loading can make tracks fail to find their targets.

Loading is asynchronous. A production interface should show progress or a loading state, handle errors, and avoid starting animations until the model is ready. Use a model you are permitted to use and test its scale, orientation, and license before shipping it.

## 3. Play a clip with AnimationMixer

An `AnimationMixer` plays clips for a root object. An `AnimationAction` represents a clip playing on that mixer. Update the mixer every rendered frame using elapsed time in seconds.

```js
const mixer = new THREE.AnimationMixer(characterRoot);
const idleClip = gltf.animations.find((clip) => clip.name === "Idle");

if (idleClip) {
  const idleAction = mixer.clipAction(idleClip);
  idleAction.play();
}

let previousTime = performance.now();

function animate(now) {
  const deltaSeconds = (now - previousTime) / 1000;
  previousTime = now;

  mixer.update(deltaSeconds);
  renderer.render(scene, camera);
  requestAnimationFrame(animate);
}

requestAnimationFrame(animate);
```

The `now` value from `requestAnimationFrame` is in milliseconds; `AnimationMixer.update()` expects seconds. Dividing by 1000 matters. A delta measured from frame to frame keeps the animation's speed tied to elapsed time rather than assuming every device produces exactly 60 frames per second.

If your application already has a shared frame loop, update the mixer there instead of creating a second loop. If the tab becomes inactive and later resumes, a very large delta can produce a jump. Depending on the application, clamp the delta or pause animation while hidden:

```js
const deltaSeconds = Math.min((now - previousTime) / 1000, 0.05);
```

Clamping prevents a huge jump but means animation time slows while large frame delays occur. Choose deliberately for the intended experience.

## 4. Find clips reliably

Do not assume every asset calls a clip `Idle` or `Walk`. Inspect the list and create a map by name:

```js
const clipsByName = new Map(
  gltf.animations.map((clip) => [clip.name, clip]),
);

for (const clip of gltf.animations) {
  console.log(clip.name, clip.duration, clip.tracks.length);
}

const walkClip = clipsByName.get("Walk");
if (!walkClip) {
  console.warn("This model does not contain a Walk clip.");
}
```

Clip names, durations, and track paths depend on the asset. A clip can target only one object or many objects in the hierarchy. If a clip appears not to play, verify that the mixer uses the correct root, the clip exists, the action is played, and the frame loop calls `mixer.update()`.

## 5. Switch and cross-fade actions

An abrupt switch can look like a pose jump. Cross-fading blends from one action to another over a duration:

```js
const actions = new Map(
  gltf.animations.map((clip) => [clip.name, mixer.clipAction(clip)]),
);

let currentAction;

function playAction(name, fadeSeconds = 0.25) {
  const nextAction = actions.get(name);
  if (!nextAction) {
    console.warn(`Unknown animation: ${name}`);
    return;
  }

  if (nextAction === currentAction) return;

  nextAction.reset();
  nextAction.enabled = true;
  nextAction.setEffectiveTimeScale(1);
  nextAction.setEffectiveWeight(1);
  nextAction.play();

  if (currentAction) {
    currentAction.crossFadeTo(nextAction, fadeSeconds, false);
  }

  currentAction = nextAction;
}
```

Asset clips may have different loop expectations. A looping walk and a one-shot jump should not necessarily use the same loop mode. For a one-shot action:

```js
const jumpAction = actions.get("Jump");
if (jumpAction) {
  jumpAction.reset();
  jumpAction.setLoop(THREE.LoopOnce, 1);
  jumpAction.clampWhenFinished = true;
  jumpAction.play();
}
```

Use mixer events if you need to react when a one-shot clip finishes. Remember that cross-fades and overlapping actions can blend properties in ways that depend on the asset's tracks. Test transitions using the actual model, not only a simple placeholder.

## 6. Drive morph targets

For a mesh with morph targets, Three.js exposes the target names and a weight array. A target weight is commonly between zero and one, but the asset and material setup determine how it is intended to be used.

```js
let faceMesh;

characterRoot.traverse((object) => {
  if (object.isMesh && object.morphTargetDictionary) {
    console.log(object.name, object.morphTargetDictionary);
    if (object.name === "Face") faceMesh = object;
  }
});

function setExpression(name, weight) {
  if (!faceMesh?.morphTargetDictionary || !faceMesh.morphTargetInfluences) return;

  const index = faceMesh.morphTargetDictionary[name];
  if (index === undefined) {
    console.warn(`Unknown morph target: ${name}`);
    return;
  }

  faceMesh.morphTargetInfluences[index] = THREE.MathUtils.clamp(weight, 0, 1);
}

setExpression("Smile", 0.7);
```

The target dictionary maps a name to an index; do not hard-code an index unless the asset pipeline guarantees its order. The mesh could have a different name or no morph targets. Log the available dictionary during development and handle the missing case gracefully.

If a slider drives a morph weight, keep the control labeled and provide a text value for accessibility. When using the same target alongside a clip that also animates it, the two influences may interact. Decide which system owns that weight or design the animation to blend intentionally.

## 7. Pause, slow down, and clean up

Set `mixer.timeScale` to zero to pause all actions controlled by that mixer; restore it to one to resume at normal speed. An action can also have its own time scale or weight. This is useful for cutscenes, inactive panels, and user-controlled playback.

```js
function pauseAnimations(paused) {
  mixer.timeScale = paused ? 0 : 1;
}

function setPlaybackSpeed(speed) {
  mixer.timeScale = THREE.MathUtils.clamp(speed, 0, 2);
}
```

When removing an animated model permanently, stop its actions and uncache its root so the mixer can release references:

```js
function removeAnimatedModel(root, mixer) {
  mixer.stopAllAction();
  mixer.uncacheRoot(root);
  scene.remove(root);

  root.traverse((object) => {
    if (!object.isMesh) return;

    object.geometry.dispose();
    const materials = Array.isArray(object.material)
      ? object.material
      : [object.material];
    for (const material of materials) material.dispose();
  });
}
```

This cleanup assumes the model owns those geometries and materials. glTF materials may reference textures, and other objects may share them; dispose shared textures only through the code that owns their lifetime. If a mixer is dedicated to this root, `uncacheRoot` is appropriate after actions have been stopped. Consult the API when uncache behavior matters to your application.

## Exercises (with answers)

### 1. Why is the animation extremely fast?

Your code passes `now - previousTime` directly to `mixer.update()`.

**Answer:** The frame timestamp difference is in milliseconds, while the mixer expects seconds. Divide by 1000 before updating.

### 2. Why is there no animation?

The model is visible, but does not move. Name three checks.

**Answer:** Check that the model has clips, the selected clip exists, the action's `play()` method was called, and `mixer.update(deltaSeconds)` runs each frame. Also confirm the mixer root matches the animated hierarchy.

### 3. A face slider changes the wrong expression. What should you inspect?

**Answer:** Inspect `mesh.morphTargetDictionary` and look up the index by the exact target name instead of assuming an array position.

### 4. Is a morph target the same as a bone?

**Answer:** No. A bone moves weighted vertices through a skeleton; a morph target blends toward an alternate vertex shape. Both can animate a mesh and can coexist.

## Challenge: add a character animation panel

Load a glTF character, display its available clip names, add buttons for two looping clips and one one-shot clip, and add a slider for a named facial morph if the model has one. Include play/pause and a playback-speed control. If a feature is absent from the asset, show a useful message rather than throwing an error.

**Suggested solution plan:**

1. Create one mixer for the loaded root and call `mixer.update(deltaSeconds)` in the application's existing render loop.
2. Build the action map from `gltf.animations` rather than assuming clip order.
3. Cross-fade between compatible looping actions and set one-shot behavior explicitly.
4. Traverse the root to find meshes with `morphTargetDictionary`; look up a morph by name.
5. Pause or change speed by setting the mixer's time scale.
6. On replacement, stop actions and uncache the old root before disposing only resources owned by that model.

## Key takeaways

- Skeletal animation moves vertices using bones and weights; morph targets blend alternate shapes.
- `GLTFLoader` returns animation clips separately from the scene root.
- Use `AnimationMixer` and update it with elapsed seconds on each frame.
- Discover clip and morph names from the loaded asset instead of assuming them.
- Cross-fades can soften transitions; one-shot clips need deliberate loop settings.
- Stop actions and release the mixer root when the animated asset is removed.

## References

- [Three.js API: AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html)
- [Three.js API: SkinnedMesh](https://threejs.org/docs/pages/SkinnedMesh.html)
- [Three.js API: Mesh and morph targets](https://threejs.org/docs/pages/Mesh.html)
- [Three.js API: GLTFLoader](https://threejs.org/docs/pages/GLTFLoader.html)
