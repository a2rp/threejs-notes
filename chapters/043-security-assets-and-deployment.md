# Chapter 043: Security, Assets, and Deployment

## What you will learn

A Three.js project downloads JavaScript, models, textures, and sometimes environment maps. A polished scene can still fail in production because its asset paths are wrong, its server blocks cross-origin requests, or an exposed key was placed in frontend code. This chapter covers safe asset handling and a repeatable deployment checklist.

By the end, you will be able to:

- organize and load assets using deployment-safe URLs;
- understand why CORS is controlled by the asset server;
- avoid putting secrets in browser code;
- check file size, provenance, license, and runtime cost;
- deploy and verify a production build, including an app hosted below a domain root.

## 1. Keep assets organized and traceable

Place models, textures, and environment maps in a predictable location. Keep a manifest or short note that records what each asset is, where it came from, who created it, and its license or attribution requirements.

```text
public/
  models/
    desk-lamp.glb
  textures/
    lamp-base-color.webp
    lamp-roughness.webp
  environments/
    studio.hdr
src/
  assets.ts
```

Choose glTF/GLB where it fits your pipeline. A `.gltf` file can reference external buffers and textures, while a `.glb` can package data in one binary file. Ensure every referenced file is deployed. Compress or resize textures and models appropriately, but keep source assets and build outputs organized separately.

Use an asset URL that matches your build tool and deployment base path. For example, in Vite, `import.meta.env.BASE_URL` is designed to represent the configured public base:

```js
const modelUrl = `${import.meta.env.BASE_URL}models/desk-lamp.glb`;
const gltf = await new GLTFLoader().loadAsync(modelUrl);
```

This is Vite-specific syntax. Other bundlers or frameworks have different asset URL conventions. Test under the actual production subpath; a URL starting with `/models/...` points at the domain root and can break when the site is hosted at `/my-app/`.

## 2. Understand CORS

If your page at `shop.example` loads a model from `cdn.example`, the browser treats the request as cross-origin. The asset server must send appropriate CORS response headers for the requesting site. Adding a request header in the Three.js code cannot grant permission that the server has not allowed.

When a cross-origin asset fails:

1. Inspect the Network panel and the exact request URL.
2. Read the console's CORS message and response headers.
3. Configure the asset host to allow the intended origin and required methods/headers.
4. Prefer a controlled CDN or same-origin hosting for assets when appropriate.
5. Avoid wildcard access for private or credentialed resources unless that is an intentional, reviewed policy.

Cross-origin restrictions also affect whether a canvas remains readable for operations such as exporting pixels. If you use a texture from another origin, ensure its server configuration matches the operations your app needs.

## 3. Do not put secrets in frontend code

Any value delivered to a browser can be inspected by the user. A `.env` variable that is compiled into client-side JavaScript is not secret. Do not put private API keys, cloud credentials, database passwords, or signing secrets in Three.js source files, build-time public variables, or a downloadable JSON config.

If a service requires a secret, make the request through a server you control. The server can authenticate the user, apply limits, and return only the information needed by the browser. Public identifiers intended for client use should still be restricted according to the provider's guidance.

## 4. Treat models and textures as input data

Only load assets from sources you trust and have permission to use. A model is data, not a JavaScript program, but a huge or malformed file can still consume excessive memory, cause long decode times, or make a page unusable. When accepting user uploads, enforce size and format limits on the server, validate the upload, and avoid letting arbitrary uploaded files become an unbounded public asset library.

For each asset, check:

- source and license, including redistribution and attribution conditions;
- file and texture dimensions;
- mesh, material, and animation complexity;
- external references embedded in `.gltf` files;
- whether compression or decoder dependencies are required;
- whether the file is necessary for the current page.

Use the Three.js loader appropriate to the format and configure decoders for compressed assets as needed. Do not treat a file extension as proof that the contents are valid or safe. Catch loader errors and set reasonable limits in the surrounding application.

## 5. Use browser security controls thoughtfully

Content Security Policy (CSP) can restrict which scripts, workers, images, and network connections a page may load. A Three.js application may need policies that account for its module scripts, workers, textures, models, and API connections. Start from your deployed architecture and add only the sources you need; copying a broad policy from another project can either break assets or weaken protection.

Other useful habits include:

- serve the site and assets over HTTPS;
- use trusted and maintained package versions;
- review dependencies and lockfile changes;
- avoid injecting model names or external text into HTML with unsafe APIs;
- show errors without exposing internal paths, tokens, or sensitive server details.

## 6. Build and deploy

The development server can hide production problems. A production build may use a different base path, cache behavior, asset hashing, or content security policy. A common workflow is:

```sh
npm run build
npm run preview
```

The script names depend on your package setup. Inspect the output directory and verify that the HTML, JavaScript, CSS, models, and textures are all present. If a hosting provider serves the app under a subdirectory, configure the bundler's base path and test the exact deployed URL.

Check response headers and caching. Versioned JavaScript and hashed assets can usually be cached for a long time; HTML may need shorter caching so new builds become available. Large model files should not be accidentally loaded on every route if the user never opens the viewer. Use lazy loading for optional scenes and consider progressive loading for large assets.

## 7. Verify the live deployment

After deployment, open the production site in a fresh session and check:

- no missing files or console errors;
- correct model paths on the production domain and subpath;
- CORS response headers for external assets;
- no private secrets in downloaded JavaScript or source maps;
- reasonable loading time and memory use on a phone;
- fallback text and controls when a model fails;
- HTTPS and a CSP that permits only the required sources.

## Exercises (with answers)

### 1. Where should a private API key go?

**Answer:** On a server-side environment that is not sent to the browser. The frontend should call your server or a provider-approved public endpoint.

### 2. Who fixes a CORS error?

**Answer:** The owner/configuration of the asset server must allow the requesting origin with appropriate response headers. Client-side Three.js code cannot override browser CORS enforcement.

### 3. Why does `/models/item.glb` break on a subpath deployment?

**Answer:** A leading slash resolves from the domain root. If the app is hosted under `/demo/`, that URL requests `/models/...` instead of `/demo/models/...`. Use the bundler's base URL or another deployment-aware asset strategy.

### 4. Is a public model safe just because it is a `.glb` file?

**Answer:** Not necessarily. Check provenance, license, size, complexity, and parser errors. Validate user uploads and limit resource consumption.

## Challenge: production asset audit

Deploy a small viewer with one model and two textures to a staging URL. Record each asset's source and license, verify the production URL, and capture a list of network requests. Test the same site on a narrow viewport and with one intentionally missing model.

**Suggested solution checklist:**

1. Keep assets in a clear directory and use a base-path-aware URL.
2. Build and preview production output before deployment.
3. Verify all external requests and CORS headers in developer tools.
4. Confirm no secret credentials appear in the built JavaScript or config files.
5. Handle load failure with visible text and retain product information outside the canvas.
6. Record asset ownership, license, file size, and any decoder requirements.

## Key takeaways

- Deployment paths and cross-origin access are frequent causes of missing models.
- CORS permissions come from the asset server's response headers.
- Anything sent to the browser is public; keep secrets on a server.
- Track asset provenance, license, size, and complexity.
- Test the production build, base path, request headers, and fallback behavior.

## References

- [Three.js Manual: Loading a glTF file](https://threejs.org/manual/pages/load-gltf.html)
- [MDN: Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/CSP)
- [Vite: Public base path](https://vite.dev/guide/build.html#public-base-path)
