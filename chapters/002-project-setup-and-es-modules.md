# Chapter 002: Project Setup and ES Modules

## Goals

You will create a small Three.js project, install the library, understand the files involved, and run the page from a local development server. This chapter focuses on a reliable setup; the next chapter builds the first complete scene.

## Why use a development server?

A browser page that imports JavaScript modules or loads model and texture files is subject to browser security rules. Double-clicking `index.html` opens it with a `file://` address, where module imports and local assets may be blocked. A development server gives the page an `http://localhost` address and serves files consistently.

For a new project, a build tool such as Vite provides a local server, module resolution, and a production build. The commands below use npm and the vanilla JavaScript template so the setup stays focused on Three.js.

```sh
npm create vite@latest threejs-playground -- --template vanilla
cd threejs-playground
npm install
npm install three
npm run dev
```

Follow any prompts from the installed Vite version. Open the local URL printed by the command, usually `http://localhost:5173/`. Keep the terminal running while you work. Stop the server with `Ctrl+C`.

## Understand the project files

A starter project generally contains an HTML entry point, JavaScript source, styles, and a package manifest:

```text
threejs-playground/
├── index.html       # The page and its mount point
├── src/
│   ├── main.js      # Your application entry point
│   └── style.css    # Page and canvas styles
├── package.json     # Dependencies and commands
└── node_modules/    # Installed packages; do not edit by hand
```

The exact starter files can change between Vite releases. The important idea is that `package.json` records dependencies and scripts, `src/main.js` contains application code, and `index.html` loads that code.

## Import Three.js as a module

Open `src/main.js` and replace the starter code with this small setup check:

```js
import './style.css';
import * as THREE from 'three';

console.log('Three.js revision:', THREE.REVISION);

const message = document.createElement('p');
message.textContent = `Three.js ${THREE.REVISION} is loaded.`;
document.body.append(message);
```

If the message appears in the page and the console has no import error, your project can resolve the `three` package. The `* as THREE` syntax imports the package's named exports into one namespace object. It is common in examples because classes such as `Scene`, `PerspectiveCamera`, and `WebGLRenderer` are then accessed as `THREE.Scene`, `THREE.PerspectiveCamera`, and `THREE.WebGLRenderer`.

The imported CSS line is a Vite feature. In another build system, CSS may be linked through HTML instead. The JavaScript import from `three` is the important library connection.

## Dependencies and reproducibility

`npm install three` adds a dependency declaration to `package.json` and downloads package files into `node_modules`. Commit `package.json` and the generated lockfile (usually `package-lock.json`) to a project repository. Do not commit `node_modules`; it is large and can be recreated with `npm install`.

When another learner clones the project, `npm install` reads the manifest and lockfile to install the recorded dependency tree. Pinning a version in the lockfile helps keep examples reproducible. Do not assume that a code snippet from an old blog post matches your installed version; confirm the current API in the official documentation.

```sh
npm list three
npm run build
```

The first command reports the installed package. The second asks the build tool to prepare production assets. A successful build does not prove that every 3D feature works in every browser, but it catches many import and syntax problems early.

## Optional: use an import map without a build tool

For a tiny experiment, an import map can tell the browser where the bare `three` module name lives. Use a fixed version and run the page through a local HTTP server. Do not replace the version placeholder with an unpinned `latest` URL for a project that needs repeatable behavior.

```html
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@YOUR_VERSION/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@YOUR_VERSION/examples/jsm/"
  }
}
</script>
<script type="module">
  import * as THREE from 'three';
  console.log(THREE.REVISION);
</script>
```

Replace `YOUR_VERSION` with an actual version, and keep the core and addon paths on the same release. For real projects, prefer the npm setup above or follow the latest official installation guide.

## Common setup problems

- **`Failed to resolve import "three"`:** run `npm install three` in the project directory, then restart the dev server.
- **The page still shows the starter screen:** confirm you edited the entry file loaded by `index.html` and that the browser refreshed.
- **A blank page:** open the browser console. Syntax errors and failed imports are usually reported there.
- **Assets fail from a `file://` page:** start the local server and open its HTTP URL.
- **An addon import fails:** check the exact addon path and make sure the package version is installed; addons are not all exported from the root package.
- **It works on one machine but not another:** compare Node/npm versions and use the project's lockfile.

## Exercises

1. What problem does a development server solve for a module-based Three.js page?
2. Which two project files should normally be committed so dependency installation is reproducible?
3. What does `import * as THREE from 'three'` give your code?
4. Why should the Three.js core and its addons use compatible versions?

### Answers

1. It serves the project over HTTP, which allows the browser to load modules and assets under normal web security rules.
2. Commit `package.json` and the package manager lockfile, such as `package-lock.json`.
3. It creates a namespace object containing the package's exports, so code can refer to classes like `THREE.Scene`.
4. Addons use Three.js APIs that can change between releases; mismatched versions can cause missing exports or runtime incompatibilities.

## Challenge: create a setup checklist

Make a short checklist another learner can follow to clone and run your project. Include the Node/npm prerequisite, install command, dev-server command, and one check that proves Three.js loaded.

### Example answer

1. Install a supported Node.js release with npm.
2. Clone the project and enter its folder.
3. Run `npm install` to use the lockfile.
4. Run `npm run dev` and open the displayed localhost URL.
5. Confirm the console prints `THREE.REVISION` without errors.

## Key takeaways

- Install Three.js into a JavaScript project and run it through a local server.
- Keep dependency manifests and lockfiles; leave `node_modules` out of version control.
- Use ES modules and check the installed package version when following examples.
- Use the official installation page when build-tool or import-map details change.

## References

- [Three.js Manual: Installation](https://threejs.org/manual/pages/installation.html)
- [Three.js Manual: Creating a Scene](https://threejs.org/manual/pages/creating-a-scene.html)
- [Vite Guide: Getting Started](https://vite.dev/guide/)
- [Three.js package on npm](https://www.npmjs.com/package/three)
