# Still — image notes

A browser-based photo metadata and color palette tool. Drop in an image to view available EXIF details, image dimensions, and a five-color palette. Export a finished slide as a PNG in portrait 4:5, square 1:1, or landscape 1.91:1 format.

## Run locally

Open `index.html` in a modern browser. No build step or server is required.

## Deploy with GitHub Pages

The included GitHub Actions workflow deploys the site on every push to `main`. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**. After that one-time setting, pushes to `main` publish automatically.

The site is static. Uploaded images are processed in the browser and are not sent to a server.
