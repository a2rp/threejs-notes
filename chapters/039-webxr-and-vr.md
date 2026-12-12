# Chapter 039: WebXR and VR

## What you will learn

WebXR lets a browser present immersive augmented- or virtual-reality experiences on compatible devices. Three.js provides renderer support and addons such as `XRButton`, but the browser, device, permissions, and user gesture all participate in starting a session. This chapter builds the mental model for a basic VR scene and explains how to handle controllers, comfort, and fallback behavior.

By the end, you will be able to:

- prepare a Three.js WebGL renderer for XR;
- add an XR session button and use the renderer animation loop;
- retrieve controller groups and respond to a select action;
- understand coordinate spaces, comfort, support checks, and graceful fallback;
- test on an actual headset instead of assuming desktop preview proves readiness.

## 1. What WebXR adds

In a normal page, the application supplies one camera view. In immersive VR, the device tracks the user's head and the renderer draws views for the eyes. Three.js's `WebXRManager` connects the renderer to the browser's XR session and exposes controller and session information. Let the renderer manage the XR camera; do not try to fake stereo by duplicating the camera yourself.

XR may require a secure context (usually HTTPS, with localhost treated specially), supported browser/device APIs, user permission, and a user gesture to begin. Support is not uniform. An XR button can display an unsupported message or only offer modes the device supports. Always preserve a useful non-XR version of the page.

## 2. Enable XR and add the session button

`XRButton` is an addon. The following example assumes your scene, camera, renderer, and lights are already initialized:

```js
import * as THREE from "three";
import { XRButton } from "three/addons/webxr/XRButton.js";

renderer.xr.enabled = true;
renderer.xr.setReferenceSpaceType("local-floor");
document.body.appendChild(XRButton.createButton(renderer));

function renderFrame() {
  // Update app state here; the renderer supplies the XR camera during a session.
  renderer.render(scene, camera);
}

renderer.setAnimationLoop(renderFrame);
```

`setAnimationLoop()` is the renderer's recommended loop for applications that may enter XR. It lets Three.js coordinate rendering with the XR session. Avoid starting an independent `requestAnimationFrame` loop for the same renderer. When your app no longer needs to render, call `renderer.setAnimationLoop(null)`.

The session button must be activated by the user. Do not start an immersive session automatically on page load. If you provide a separate custom button, follow WebXR's user-activation requirements and the current Three.js API. For a first project, the provided addon avoids many setup details.

## 3. Keep content at comfortable scale

World units do not have an automatic real-world meaning. Pick a convention, such as one unit representing one meter, and size your objects and room accordingly. A chair that is the size of a building can feel confusing or uncomfortable. Use a floor reference and a stable horizon where appropriate.

The reference space describes how tracked poses relate to the scene. `local-floor` is a common choice for experiences designed around standing or floor-level content, but the session/device may support different spaces. Consider seated users and provide a way to reposition or recenter the scene where needed.

Comfort basics:

- keep frame times stable and avoid unnecessary overdraw;
- avoid moving the virtual camera independently of the user's head without a clear reason;
- avoid rapid acceleration, forced rotation, flashing, and sudden scale changes;
- keep important content in a comfortable viewing area and make text large enough to read;
- provide instructions before entering and a non-XR alternative.

These guidelines do not guarantee comfort for every person. Make motion optional and test with users in the intended setting.

## 4. Add a controller and handle selection

The renderer exposes controller groups. A controller target-ray group represents where a pointing ray aims; the grip group represents the held-object pose. These are different spaces and serve different purposes. A pointing cursor belongs with the controller group; an object held in the user's hand belongs with the grip group.

```js
const controller = renderer.xr.getController(0);
scene.add(controller);

controller.addEventListener("select", () => {
  // The user pressed the controller's select action.
  // Perform an app action such as selecting the currently targeted object.
  selectCurrentTarget();
});
```

This event alone does not tell your application which object was targeted. For pointing interaction, create a ray from the controller's world transform and use a `THREE.Raycaster` to find intersections, or use an established interaction helper. Update the ray/cursor as the controller pose changes, and keep selection feedback visible. Always make the action possible with a controller and, when practical, with a desktop pointer or accessible HTML control too.

For debugging, add a visible ray or small cursor to show where the controller points. Verify that ray direction and world transforms are correct in the chosen reference space. The controller index is not a permanent identity; users may connect different devices or only one controller.

## 5. Handle session lifecycle

The XR session can end because the user exits, the device disconnects, or the browser ends the session. Do not assume immersive mode remains active forever. The renderer's `xr.isPresenting` can help check current presentation state. If the session owns temporary objects, listeners, or resources, release them at the appropriate lifecycle boundary.

```js
renderer.xr.addEventListener("sessionstart", () => {
  status.textContent = "XR session started.";
});

renderer.xr.addEventListener("sessionend", () => {
  status.textContent = "XR session ended. You can continue in the 3D preview.";
});
```

Keep browser UI and instructions outside the immersive-only view so users can understand how to enter and leave. If you add raw session event listeners, remove them when the viewer is destroyed. Avoid creating multiple listeners each time the user re-enters.

## 6. Test support and fallback behavior

Test at least three paths:

1. A compatible headset and browser, including permission and session exit.
2. A desktop or mobile browser without immersive XR support.
3. A failure case such as insecure hosting, denied permission, or a device with incomplete support.

The fallback should still explain the content and allow important actions. A desktop orbit view can be useful, but it is not a complete substitute for keyboard and touch controls. Use HTTPS for deployed experiences, show a clear session button, and handle the unsupported case with ordinary page content.

## Exercises (with answers)

### 1. Why use `setAnimationLoop()`?

**Answer:** It lets Three.js coordinate rendering with regular and XR sessions. For an XR-enabled renderer, avoid running a separate competing animation loop.

### 2. Should the app call `requestSession()` immediately on load?

**Answer:** No. Immersive sessions require user activation and should start from a clear user action such as the XR button.

### 3. What is the difference between controller and grip groups?

**Answer:** The controller group represents the pointing target ray; the grip group represents the pose of an object held in the hand.

### 4. Does a desktop browser test prove headset readiness?

**Answer:** No. Test the actual target headset and browser, including permissions, controller input, comfort, session exit, and performance.

## Challenge: a small XR interaction

Create a simple room with a floor and three colored objects. Add `XRButton`, enable XR, use `setAnimationLoop`, and let the first controller select an object with a visible pointing ray. Also provide desktop buttons that select each object. Show session status and preserve an ordinary 3D preview when XR is unavailable.

**Suggested solution checklist:**

1. Use one renderer and enable its XR manager before creating the XR button.
2. Add scene content at a consistent, comfortable scale.
3. Use `getController(0)` for pointing and a raycaster for target selection.
4. Give selected objects a clear visual state and expose selection through desktop HTML controls.
5. Use `setAnimationLoop` and stop it when the viewer is destroyed.
6. Test headset entry/exit, no-XR fallback, denied permission, and controller absence.

## Key takeaways

- WebXR depends on device/browser support, permissions, secure hosting, and a user gesture.
- Enable `renderer.xr`, add the XR button, and use `renderer.setAnimationLoop()`.
- Controller pointing and grip poses serve different purposes.
- Build comfort, stable scale, clear session controls, and fallback into the experience.
- A desktop preview is not a substitute for headset testing.

## References

- [Three.js API: WebXRManager](https://threejs.org/docs/pages/WebXRManager.html)
- [Three.js API: XRButton](https://threejs.org/docs/pages/XRButton.html)
- [Three.js Manual](https://threejs.org/manual/)
- [MDN: WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)
