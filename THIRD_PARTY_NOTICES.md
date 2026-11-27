# Third-Party Dependencies and Licenses

Takeoff3D loads the following pinned third-party dependencies from CDNs at runtime. Their license texts are included in the [`licenses/`](licenses/) directory.

| Dependency | Version | Used for | License | Source |
|---|---:|---|---|---|
| [PDF.js](https://github.com/mozilla/pdf.js) | 3.11.174 | PDF rendering (`pdf.min.js` and `pdf.worker.min.js`) | Apache-2.0 | [cdnjs](https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js) |
| [Three.js](https://github.com/mrdoob/three.js) | 0.128.0 | 3D rendering | MIT | [jsDelivr](https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js) |
| OrbitControls (part of Three.js) | 0.128.0 | 3D camera controls | MIT | [jsDelivr](https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js) |
| [Delaunator](https://github.com/mapbox/delaunator) | 5.0.0 | Triangulation | ISC | [jsDelivr](https://cdn.jsdelivr.net/npm/delaunator@5.0.0/delaunator.min.js) |

The corresponding license texts are [PDF.js Apache-2.0](licenses/PDFJS-LICENSE), [Three.js MIT](licenses/THREEJS-LICENSE), and [Delaunator ISC](licenses/DELAUNATOR-LICENSE). OrbitControls is distributed as part of Three.js and is covered by the Three.js license.

These dependencies are fetched from their CDNs when the application runs; they are not vendored in this repository. Their upstream projects and license notices are linked above.
