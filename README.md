# Spatial Lab — 3D Math & Mechanics

A browser-based interactive workspace for 3D geometry and introductory mechanics.

## Features

- Construct 3D points, lines, segments, rays, planes and vectors from coordinates.
- Build cubes, cuboids, spheres, cylinders, cones, pyramids and triangular prisms.
- Orbit, zoom and pan around the 3D scene.
- Toggle the coordinate axes, grid and object labels.
- Inspect object properties and analyze supported spatial relationships.
- Run vector calculations and basic mechanics calculations.
- Save and load projects as JSON, and export the scene as a PNG image.

## Run locally

No Java, C, Node.js, build tools, or external libraries are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local web-server preview (optional), run this command from the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository and upload the files in this folder.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Wait for GitHub Pages to publish the site. The published address will appear in the Pages settings.

The entry file is `index.html`, so the repository can be published directly from its root. No workflow or compilation step is needed.

## Project structure

```text
spatial-lab-github/
├── index.html
├── README.md
├── .nojekyll
└── .gitignore
```

## Notes and limitations

- The 3D view is drawn with the browser's Canvas 2D API using a lightweight custom projection and camera. It does not depend on Three.js or a remote CDN.
- All calculations and project storage run locally in the browser.
- The problem-image area currently previews an image; it does not perform OCR or AI extraction.
- Constraint tools currently check geometric relationships; they do not automatically move objects to satisfy constraints.
- This is an educational tool. Verify calculations independently when using results in assessed or safety-critical work.

## Browser support

Use a current version of Chrome, Edge, Firefox or Safari. JavaScript and Canvas 2D must be enabled.
