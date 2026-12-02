# BITEFLOW — GitHub Pages deployment

This is a static frontend demo. No build step is required.

## Publish with GitHub Pages
1. Sign in to GitHub and create a new **public** repository (for example, `biteflow`).
2. Extract this ZIP on your computer.
3. Upload `index.html`, `styles.css`, and `app.js` directly to the repository's top level (not inside another folder). Commit the files.
4. Open the repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then click **Save**.
7. Wait for GitHub Pages to finish publishing. The site URL will appear in Settings → Pages, usually `https://YOUR-USERNAME.github.io/REPOSITORY/`.

## Demo limitations
This is a frontend-only student project. Cart/orders/admin data are stored in the visitor's browser using localStorage. Checkout does not collect real payments. The admin view is not protected by real authentication and must not be used for real customer, payment, or business data.
