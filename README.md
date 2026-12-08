# Still — image notes

A browser-based photo metadata and color palette tool. Drop in an image to view available EXIF details, image dimensions, and a five-color palette. Export a finished slide as a PNG in portrait 4:5, square 1:1, or landscape 1.91:1 format.

## Run locally

Open `index.html` in a modern browser. No build step or server is required.

## Deploy with GitHub Pages

The included GitHub Actions workflow deploys the site on every push to `main`. In the repository, open **Settings → Pages** and set the source to **GitHub Actions**. After that one-time setting, pushes to `main` publish automatically.

The site is static. Uploaded images are processed in the browser and are not sent to a server.

## Deploy with Vercel and track visits

Import this repository in Vercel and keep the project root as `./`. Vercel can serve the existing static site directly; no build command or output directory is needed. Connect the repository to enable automatic deployments on pushes.

To track page views, open the project in Vercel, go to **Analytics**, and enable **Web Analytics**. Vercel generates project-specific tracking routes when Analytics is enabled. Copy the plain HTML tracking script path for the project and set it as `vercelAnalyticsPath` near the top of the inline script in `index.html`, then deploy again. Analytics data appears in the project's **Analytics** dashboard after visits. The tracking hook is inactive until that path is configured.

To collect real-user performance metrics, enable **Speed Insights** in the same Vercel project. In Vercel's setup guide, select **Other** or **HTML** instead of **Next.js**; this repository has no Next.js app, so don't run the package/component instructions shown for Next.js. Use the plain HTML script path Vercel gives you, set it in `vercelSpeedInsightsPath` in `index.html`, then redeploy. Metrics will appear in the project's **Speed Insights** dashboard after real visits to the Vercel deployment. Speed Insights is available on all Vercel plans.

The app continues to process selected images locally in the browser; it does not upload them to Vercel.
