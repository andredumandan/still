# Still — image notes

A browser-based photo metadata and color palette tool. Drop in an image to view available EXIF details, image dimensions, and a five-color palette. Export a finished slide as a PNG in portrait 4:5, square 1:1, or landscape 1.91:1 format.

## Run locally

1. Install dependencies: `npm install`
2. Build analytics bundle: `npm run build` (this bundles the Vercel Analytics integration)
3. Open `index.html` in a modern browser

The analytics integration uses the `@vercel/analytics` package and will automatically track page views when deployed to Vercel with Web Analytics enabled.

## Deploy with GitHub Pages

The included GitHub Actions workflow deploys the site on every push to `main`. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**. After that one-time setting, pushes to `main` publish automatically.

The site is static. Uploaded images are processed in the browser and are not sent to a server.

## Deploy with Vercel and track visits

Import this repository in Vercel and keep the project root as `./`. The included `vercel.json` serves the static site from the repository root, where `index.html` and the PWA assets live. Connect the repository to enable automatic deployments on pushes.

To track page views, open the project in Vercel, go to **Analytics**, and enable **Web Analytics**. The site is already configured with the `@vercel/analytics` package (bundled in `dist/analytics.min.js`), so analytics will automatically start working once you enable it in the Vercel dashboard. Analytics data appears in the project's **Analytics** dashboard after visits.

To collect real-user performance metrics, enable **Speed Insights** in the same Vercel project. In Vercel's setup guide, select **Other** or **HTML** instead of **Next.js**; this repository has no Next.js app, so don't run the package/component instructions shown for Next.js. Use the plain HTML script path Vercel gives you, set it in `vercelSpeedInsightsPath` in `index.html`, then redeploy. Metrics will appear in the project's **Speed Insights** dashboard after real visits to the Vercel deployment. Speed Insights is available on all Vercel plans.

The app continues to process selected images locally in the browser; it does not upload them to Vercel.
