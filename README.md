# Interactive City View

[View the related team demo][team-demo] · [Run locally](#getting-started)

Interactive City View is a browser-based 3D city diorama built with
[Three.js](https://threejs.org/). After a cinematic camera fly-in, visitors can
explore a stylized city, watch autonomous vehicles move through the scene, and
interact with selected objects and landmarks.

This is a visual WebGL prototype rather than a geographic map, city-building
game, or live-data application.

## Configured interactions

The source defines the following object actions:

| Object | Action |
| --- | --- |
| Dog | First selection enlarges it; the next opens Petfinder |
| Mercedes-Benz | Opens the Mercedes-Benz SL page |
| Helicopter | Opens the Boeing AH-64 Apache page |
| Burger shop | Opens a Hanover-area burger ordering page |
| Cafe | Opens Lou's Restaurant |
| Bus stop | Opens Dartmouth Coach |

External destinations open in a new browser window or tab and may be affected
by popup-blocking settings. Interactions are tied to mesh names inside the GLB
files, so re-exporting or replacing a model may require updating its selectors
in [`src/script.js`](src/script.js).

## Technology

- JavaScript, HTML, and CSS
- [Three.js](https://threejs.org/) 0.134
- WebGL
- GLB/glTF and Draco
- OrbitControls
- TWEEN
- Webpack 5 and Babel
- Blender

## Getting started

### Prerequisites

- Node.js and npm
- A modern browser with WebGL support

### Installation

```bash
git clone https://github.com/Maxproto/Interactive-City-View-Project.git
cd Interactive-City-View-Project
npm ci
npm run dev
```

The development server normally opens the project automatically. If it does
not, open the local address printed in the terminal.

### Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Webpack development server |
| `npm run build` | Create an optimized production build in `dist/` |
| `npm run deploy` | Deploy with Vercel (CLI and authentication required) |

## Project structure

```text
Interactive-City-View-Project/
├── 3d files/
│   └── starterscene.blend       # Blender source scene
├── bundler/
│   ├── webpack.common.js
│   ├── webpack.dev.js
│   └── webpack.prod.js
├── src/
│   ├── index.html               # Application shell
│   ├── main.css                 # Full-screen layout
│   ├── script.js                # Scene, models, controls, and animation
│   └── debug.js                 # Experimental lighting helpers
├── static/
│   ├── favicon/
│   ├── models/gltf/             # Bundled 3D models
│   └── textures/                # Cubemap textures
├── package.json
└── LICENSE
```

## Credits and asset licenses

The project builds on the
[Three.js Andy Boilerplate](https://github.com/ektogamat/threejs-andy-boilerplate)
by Anderson Mancini.

The following attribution is taken from metadata embedded in the bundled GLB
files. These models are licensed separately under
[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/):

| Asset | Creator |
| --- | --- |
| [City](https://sketchfab.com/3d-models/city-c49442a8f4c240ca8c79cbb2a1c550ba) | [Pinguale](https://sketchfab.com/Pinguale) |
| [Animated Dog, Shiba Inu](https://sketchfab.com/3d-models/animated-dog-shiba-inu-9abfce885a834399b2c3ccaed51cd474) | [quander](https://sketchfab.com/quander) |
| [Low Poly Helicopter](https://sketchfab.com/3d-models/low-poly-helicopter-5bbed2de9baa4a13a7faa72653b78b64) | [antonmoek](https://sketchfab.com/antonmoek) |
| [Mercedes-Benz SL63 AMG](https://sketchfab.com/3d-models/mersedes-benz-sl63-amg-free-f7a625e6f5de425e89e84ae2e92cad65) | [Black Snow](https://sketchfab.com/BlackSnow02) |
| [City Park at Sunset](https://sketchfab.com/3d-models/city-park-at-sunset-ec70492df60b4d42b37b7219b7b2149e) | [Virginia Vidonis](https://sketchfab.com/virginiavidonis) |
| [\[Voxel\] Kakariko Full Scene](https://sketchfab.com/3d-models/voxel-kakariko-full-scene-6ef46d45927945259127a73484f10d24) | [Dyson](https://sketchfab.com/dysonson) |

The bundled character models and skybox textures do not include complete source
and license metadata. Confirm or replace those assets before redistributing the
project outside the terms under which they were originally obtained.

## License

See [`LICENSE`](LICENSE) for the repository's existing code license. Third-party
models and textures remain subject to their respective licenses and attribution
requirements.

[team-demo]: https://dingziao.github.io/2024CS277CG_InteractiveCity/
