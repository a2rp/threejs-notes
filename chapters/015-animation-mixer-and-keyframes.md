# Chapter 015: AnimationMixer and Keyframes

## Goals

Play a Three.js animation clip, update it with frame time, control looping and playback speed, and create a small keyframe animation in code.

## Clips, tracks, actions, and mixers

Three.js animation separates what changes from how it is played:

- An **AnimationClip** is a collection of time-based tracks.
- A **KeyframeTrack** stores values for a property at times such as 0, 1, and 2 seconds.
- An **AnimationAction** controls one clip: play, pause, loop, fade, or change its speed.
- An **AnimationMixer** evaluates actions for a particular root object and applies their values.

This design lets one model have several clips, such as idle, walk, and jump. You can play or blend those actions without writing a custom interpolation loop for every property.

## Play a clip from a loaded model

Loaders such as `GLTFLoader` can return both a model and an array of animation clips. This example assumes you already have a `model` and `animations` array:

```js
const mixer = new THREE.AnimationMixer(model);
const clip = animations[0];

if (clip) {
  const action = mixer.clipAction(clip);
  action.play();
}
```

The animation will not advance until the mixer is updated. In your render loop, calculate the delta time and call `mixer.update(deltaSeconds)`:

```js
function animate(deltaSeconds) {
  mixer.update(deltaSeconds);
  renderer.render(scene, camera);
}
```

Use the same delta-time source as the rest of the scene. Do not pass milliseconds; mixer time is measured in seconds.

## Looping and one-shot actions

Actions repeat by default. To play an action once and hold its last pose, set its loop mode and clamp behavior:

```js
const action = mixer.clipAction(clip);
action.setLoop(THREE.LoopOnce, 1);
action.clampWhenFinished = true;
action.reset().play();
```

Other loop modes include `THREE.LoopRepeat` and `THREE.LoopPingPong`. `repetitions` controls how many times the action repeats for loop modes that support a count. For a one-shot action, listen for the mixer's `finished` event if the application needs to transition to another state.

```js
mixer.addEventListener('finished', (event) => {
  if (event.action === action) {
    console.log('The clip finished.');
  }
});
```

Do not keep creating new actions on every button click without managing the previous action. Reset or reuse the existing action when that matches the intended behavior.

## Playback speed, weight, and fading

An action's `timeScale` changes its playback rate: 1 is normal speed, 0.5 is half speed, and 2 is double speed. Weight controls how strongly an action contributes when multiple actions affect compatible properties.

```js
action.timeScale = 0.75;
action.setEffectiveWeight(1);
```

Use fades to transition between actions instead of abruptly replacing poses:

```js
walkAction.reset().fadeIn(0.2).play();
idleAction.fadeOut(0.2);
```

If both clips write the same properties, the mixer blends their contributions according to weights. Design transitions intentionally; overlapping actions can produce unexpected results when they affect different bones or tracks.

## Create a simple clip in code

This clip moves an object's position from the origin to X=1 and back over two seconds:

```js
const times = [0, 1, 2];
const values = [
  0, 0, 0,
  1, 0, 0,
  0, 0, 0,
];

const track = new THREE.VectorKeyframeTrack('.position', times, values);
const clip = new THREE.AnimationClip('slide', 2, [track]);
const mixer = new THREE.AnimationMixer(mesh);
const action = mixer.clipAction(clip);
action.play();
```

The track name `.position` binds to the root object's position. A property track needs the correct number of values per key: a vector uses three numbers, a quaternion uses four, and a scalar uses one. The clip duration is in seconds and should cover the keyframe times.

## Stop and clean up

When an animated model is removed, stop its actions and release mixer bindings if the model will not be reused:

```js
mixer.stopAllAction();
mixer.uncacheRoot(model);
```

Stopping actions is different from freeing geometry, materials, and textures. Those resources have their own lifecycle, described in Chapter 034.

## Exercises

1. Which object advances an animation clip by delta time?
2. What does `action.timeScale = 0.5` do?
3. Which loop mode is appropriate for a one-time door-opening clip?
4. A vector track has 4 keyframes. How many numeric values are needed if each key stores a 3D position?

### Answers

1. The `AnimationMixer`, using `mixer.update(deltaSeconds)`.
2. It plays at half the normal speed.
3. `THREE.LoopOnce`, often with `clampWhenFinished = true` to hold the final pose.
4. Twelve numeric values: four keys times three components per position.

## Challenge: build an idle-to-action transition

Use an idle clip and a short action clip from a model. Start idle, play the action on a button press, fade idle out while the action fades in, then return to idle when the action finishes. Prevent repeated clicks from starting overlapping copies.

### Example solution outline

Create one mixer and one reusable action per clip. Start the idle action once. In the button handler, ignore input while the one-shot is active; otherwise reset the action, fade it in, and fade idle out. Listen for the mixer's `finished` event and fade idle back in. Update the mixer once in the render loop.

## Key takeaways

- Clips contain tracks; actions control playback; a mixer applies animation to a root object.
- Update the mixer every frame with delta time in seconds.
- Choose looping, speed, fades, and one-shot completion behavior deliberately.
- Stop actions and uncache a root when an animated model is discarded.

## References

- [Three.js Manual: Animation System](https://threejs.org/manual/pages/animation-system.html)
- [Three.js API: AnimationMixer](https://threejs.org/docs/#api/en/animation/AnimationMixer)
- [Three.js API: AnimationAction](https://threejs.org/docs/#api/en/animation/AnimationAction)
- [Three.js API: AnimationClip](https://threejs.org/docs/#api/en/animation/AnimationClip)
