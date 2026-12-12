# Chapter 020: Shadows and Shadow Mapping

## Goals

Enable shadow maps, configure a light and objects to cast and receive shadows, tune the shadow camera, and recognize the quality-versus-performance trade-off.

## How a shadow map works

A shadow map is an image of the scene rendered from the light's point of view. During the visible render, Three.js compares a surface's distance from the light with the stored depth to determine whether the surface is in shadow. This is an approximation and has resolution, bias, and coverage limits.

A light illuminating an object does not automatically mean you will see a shadow. The renderer, light, and relevant meshes all have to participate.

## Enable the three parts

```js
renderer.shadowMap.enabled = true;
keyLight.castShadow = true;

cube.castShadow = true;
floor.receiveShadow = true;
```

The object that blocks light needs `castShadow = true`. The surface showing the shadow needs `receiveShadow = true`. Start with one shadow-casting light. Several shadow maps can be costly.

```js
const keyLight = new THREE.DirectionalLight(0xffffff, 3);
keyLight.position.set(4, 8, 4);
keyLight.castShadow = true;
scene.add(keyLight);
```

The light's position and shadow camera determine which area can cast shadows. A shadow may disappear even when these flags are correct if the shadow camera does not include the object or receiver.

## Fit the shadow camera

Directional and spot lights have shadow cameras. A directional light uses an orthographic shadow camera. Keep its bounds as small as the relevant scene area while including both the caster and receiver.

```js
const shadowCamera = keyLight.shadow.camera;
shadowCamera.left = -6;
shadowCamera.right = 6;
shadowCamera.top = 6;
shadowCamera.bottom = -6;
shadowCamera.near = 0.1;
shadowCamera.far = 20;
shadowCamera.updateProjectionMatrix();
```

The shadow camera is not your main camera. If the subject or floor falls outside this frustum, it cannot appear in the shadow map. Use a `CameraHelper` to see the shadow camera while debugging.

```js
const helper = new THREE.CameraHelper(keyLight.shadow.camera);
scene.add(helper);
```

## Improve shadow quality

The shadow map resolution is measured in pixels. Increasing `mapSize` may sharpen edges but costs memory and render time. Set it before the first shadow render where practical:

```js
keyLight.shadow.mapSize.set(1024, 1024);
```

Bias settings can reduce acne or detached-looking shadows. They are adjustments, not universal fixes:

```js
keyLight.shadow.normalBias = 0.02;
```

Begin with the smallest useful map and tune the shadow camera bounds before raising resolution. A large map covering an unnecessarily large area can still look soft.

## Softness and light type

Real area lights produce soft-edged shadows because light comes from a surface rather than a point. A basic shadow map from a directional or point-like source tends to have sharper edges. PCF filtering options can soften the result, with additional cost and possible artifacts. Choose a shadow type supported by your renderer version and test it across target devices.

The shape and placement of the light affect the shadow direction. A directional light's position relative to its target controls ray direction; a point light produces shadows from its position. Do not add several shadow-casting lights just to make the scene brighter.

## Common shadow problems

- **No shadow:** enable renderer shadow maps, mark the light to cast, mark the object to cast, and mark the receiver to receive.
- **Shadow is missing on one side:** inspect the light and shadow camera direction and frustum bounds.
- **Shadow looks pixelated:** reduce the shadow camera area, then increase map size if needed.
- **Shadow acne:** tune `normalBias` or other documented bias values carefully.
- **Shadow floats above the surface:** recheck bias and the geometry's scale/transform.
- **Performance drops:** limit shadow-casting lights, map resolution, and shadow camera coverage.

Use debug helpers and temporarily simplify the scene. Fix the camera/frustum before hiding artifacts with large bias values.

## Exercises

1. Name the three kinds of objects/settings that must be enabled for a basic shadow.
2. What does `light.shadow.camera` control?
3. Why might a smaller shadow-camera area look sharper?
4. Does a larger shadow map always improve performance?

### Answers

1. The renderer's shadow map, the light's `castShadow`, and the mesh caster/receiver flags.
2. It defines the volume captured into the light's shadow map.
3. The available shadow-map pixels are concentrated on a smaller region, increasing detail where it matters.
4. No. Higher resolution uses more memory and rendering work and can make performance worse.

## Challenge: add a contact shadow

Build a lit sphere above a floor. Make the sphere cast a shadow and the floor receive it. Use a directional light helper and shadow-camera helper to ensure the sphere and floor are inside the relevant regions. Adjust the light direction and map size until the shadow is clear without excessive cost.

### Example solution outline

Enable `renderer.shadowMap`, set the directional light's `castShadow`, set the sphere's `castShadow`, and set the floor's `receiveShadow`. Tighten the directional shadow camera around the sphere and floor, update its projection matrix, and use a modest map size such as 1024 square as a starting point. Tune `normalBias` only after verifying the frustum and geometry.

## Key takeaways

- Shadow maps need renderer, light, caster, and receiver configuration.
- The light's shadow camera must include both objects and surfaces involved.
- Map resolution and frustum size trade quality for performance.
- Debug the shadow camera before adjusting bias values.

## References

- [Three.js Manual: Shadows](https://threejs.org/manual/pages/shadows.html)
- [Three.js API: LightShadow](https://threejs.org/docs/#api/en/lights/shadows/LightShadow)
- [Three.js API: DirectionalLightShadow](https://threejs.org/docs/#api/en/lights/shadows/DirectionalLightShadow)
