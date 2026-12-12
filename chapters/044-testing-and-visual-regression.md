# Chapter 044: Testing and Visual Regression

## What you will learn

Three.js output depends on assets, browser APIs, graphics hardware, drivers, timing, and color settings. A useful test strategy checks ordinary logic and user interactions while treating rendered screenshots as evidence that needs a controlled environment. This chapter shows what to test at each level.

By the end, you will be able to:

- test pure scene helpers without creating a real WebGL renderer;
- test loading, controls, and fallback behavior in a browser;
- capture stable visual regression screenshots;
- reduce flaky tests caused by animation, asynchronous assets, or platform differences;
- decide which checks belong in CI and which need manual device testing.

## 1. Test behavior at multiple levels

Not every test needs a GPU. Separate concerns so most logic can run quickly:

- **Unit tests:** pure calculations, configuration selection, asset path building, color conversion helpers, and app state transitions.
- **Integration tests:** loader success/failure handling, scene construction, resource ownership, and user control behavior.
- **Browser end-to-end tests:** page startup, canvas presence, controls, loading status, responsive layout, and fallback behavior.
- **Visual regression:** compare a representative canvas or page screenshot with an approved baseline.
- **Manual device tests:** performance, touch, XR, WebGL context loss, and hardware-specific rendering.

Trying to instantiate `WebGLRenderer` in a DOM-only test environment often fails because the test runner does not provide a real WebGL context. Keep pure logic separate from renderer creation. Mock the boundary only when the behavior under test does not depend on actual GPU rendering.

## 2. Test pure helpers with unit tests

For example, a camera framing helper can be tested as a normal TypeScript function without WebGL:

```ts
// camera-framing.ts
export function getCameraDistance(radius: number, fovDegrees: number): number {
  if (radius <= 0) throw new Error("radius must be positive");
  if (fovDegrees <= 0 || fovDegrees >= 180) throw new Error("invalid field of view");
  const halfFovRadians = (fovDegrees * Math.PI / 180) / 2;
  return radius / Math.sin(halfFovRadians);
}
```

```ts
// camera-framing.test.ts
import { describe, expect, it } from "vitest";
import { getCameraDistance } from "./camera-framing";

describe("getCameraDistance", () => {
  it("returns a distance large enough to fit a positive radius", () => {
    expect(getCameraDistance(1, 50)).toBeGreaterThan(1);
  });

  it("rejects invalid input", () => {
    expect(() => getCameraDistance(0, 50)).toThrow();
    expect(() => getCameraDistance(1, 180)).toThrow();
  });
});
```

The example helper is intentionally isolated. In a real scene, also account for camera aspect ratio, object bounds, and desired framing. Unit tests should verify the behavior that matters, not restate every line of implementation.

## 3. Test browser behavior with Playwright

Browser tests can exercise real DOM controls and a browser canvas. Wait for a clear application state rather than sleeping for an arbitrary number of milliseconds:

```ts
import { test, expect } from "@playwright/test";

test("viewer loads and controls are usable", async ({ page }) => {
  await page.goto("/products/lamp");

  await expect(page.getByRole("heading", { name: "Desk lamp" })).toBeVisible();
  await expect(page.getByRole("status")).toHaveText("3D preview ready.");
  await expect(page.getByRole("button", { name: "Rotate left" })).toBeEnabled();

  await page.getByRole("button", { name: "Rotate left" }).click();
  await expect(page.getByRole("status")).toHaveText("View rotated left.");
});
```

The sample assumes the page exposes a status update for the action. Prefer observable user behavior over inspecting private Three.js objects from the test. Add tests for missing assets, retry controls, keyboard focus, narrow viewport layout, and model selection.

Make test assets deterministic: serve them locally in the test fixture, use stable URLs, and avoid relying on a third-party CDN. If the application supports a test mode, it can turn off continuous motion and use a known camera position. Keep test-only switches out of normal production paths or protect them behind your build environment.

## 4. Capture visual baselines carefully

Playwright can compare a screenshot against a stored baseline:

```ts
test("product preview matches the approved composition", async ({ page }) => {
  await page.goto("/products/lamp?visualTest=1");
  await expect(page.getByRole("status")).toHaveText("3D preview ready.");

  const canvas = page.locator("canvas");
  await expect(canvas).toBeVisible();
  await expect(canvas).toHaveScreenshot("lamp-preview.png", {
    animations: "disabled",
    caret: "hide",
  });
});
```

Visual screenshots are sensitive to viewport size, device scale factor, fonts, browser version, GPU, driver, shader implementation, color management, and animation time. Keep the test environment consistent and capture only after assets are ready. If a screenshot differs, inspect the diff before updating the baseline. Do not accept a changed baseline automatically just to make CI green.

Use tolerances carefully. A very strict pixel-for-pixel comparison can fail due to harmless rendering differences; a very loose threshold can hide real visual regressions. Compare the part that matters, and use DOM assertions for text and control states rather than relying on pixels for everything.

## 5. Make rendering deterministic enough to test

For a stable screenshot:

1. Fix the viewport and device scale factor.
2. Use local test assets and wait for loader completion.
3. Fix camera, model transforms, renderer settings, and lighting.
4. Disable or pause animation in visual-test mode.
5. Avoid random scene data or seed the random generator.
6. Wait for fonts and other page content to settle.
7. Keep browser and graphics environment consistent in CI.

Some applications can render a known frame on demand rather than using a perpetual animation loop. If the preview changes in response to an input, assert the accessible text/control state and capture only when the scene reaches the expected state.

## 6. Test failures and cleanup

Tests should verify that resources and loops do not accumulate when a viewer is mounted and removed repeatedly. A browser test can navigate between routes or toggle the viewer while monitoring obvious symptoms such as duplicated canvases, repeated listeners, and renderer statistics. `renderer.info` is useful for diagnostics but is not a precise byte counter.

Test these failure paths:

- model request returns 404 or invalid data;
- texture request fails while the model loads;
- renderer creation fails or WebGL is unavailable;
- a viewer is closed during loading;
- reduced motion is enabled;
- narrow resize or hidden container changes dimensions;
- worker or XR support is unavailable where those features are used.

When a test fails, save the browser trace, screenshot, and console/network logs. Those artifacts often reveal more than a single “expected visible” assertion.

## 7. Keep CI and manual checks complementary

Continuous integration is good for logic, predictable browser behavior, build checks, and a stable visual baseline. A CI runner may not match a real mobile GPU, so it cannot replace device tests. Use a small manual matrix for the actual target audience: at least a desktop, a lower-powered mobile device, and a headset for XR projects.

## Exercises (with answers)

### 1. Why can a unit test avoid WebGL?

**Answer:** Pure helpers do not need a renderer. Keeping calculations and configuration separate lets them run in Node or a lightweight test environment without creating a real GPU context.

### 2. Why is `waitForTimeout(5000)` brittle?

**Answer:** It guesses how long loading takes. On a fast machine it wastes time, and on a slow one it may still be too short. Wait for an explicit ready status or another observable condition.

### 3. What should you do when a screenshot diff fails?

**Answer:** Inspect the new screenshot and diff, confirm the environment and scene state, and decide whether the change is an intended design update or a regression before updating the baseline.

### 4. Does a passing CI screenshot guarantee smooth phone rendering?

**Answer:** No. CI hardware may be very different. Test representative real devices for performance, touch, memory, and GPU-specific behavior.

## Challenge: test a product viewer

Add unit tests for a camera-fit helper, browser tests for model readiness and selection controls, and a screenshot baseline for the canvas. Include a missing-asset test and a reduced-motion test. Run the suite twice to confirm that it is not dependent on timing or random animation state.

**Suggested solution checklist:**

1. Put pure geometry/camera calculations in functions that do not create the renderer.
2. Use Playwright role-based locators for headings, buttons, and status messages.
3. Add a deterministic visual-test mode with fixed scene state and local assets.
4. Capture a canvas screenshot only after the status reports ready.
5. Review any image diff before changing the baseline.
6. Keep at least one manual device test in the release checklist.

## Key takeaways

- Test pure logic, browser behavior, visuals, and device performance at different layers.
- A DOM-only test runner is not a replacement for a real browser WebGL context.
- Wait for explicit ready states and make visual tests deterministic.
- Inspect screenshot changes before accepting new baselines.
- CI catches regressions but does not represent every GPU or mobile device.

## References

- [Playwright: Visual comparisons](https://playwright.dev/docs/test-snapshots)
- [Playwright: Page screenshot assertions](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1)
- [Vitest: Mocking](https://vitest.dev/guide/mocking)
- [Three.js API: WebGLRenderer](https://threejs.org/docs/pages/WebGLRenderer.html)
