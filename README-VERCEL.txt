# DriveEasy — Vercel-ready

This is a static HTML, CSS and JavaScript website. It does not need React, npm install, or a build command.

## Deploy on Vercel
1. Extract this ZIP.
2. Upload the extracted folder to a GitHub repository (the `index.html` must be at the repository root).
3. In Vercel, choose **Add New → Project** and import that GitHub repository.
4. In Project Settings → Build & Development Settings:
   - Framework Preset: **Other**
   - Build Command: **Override → leave empty / disabled**
   - Output Directory: **Override → `.`**
   - Install Command: **leave empty / disabled**
5. Click **Deploy**.

You can also deploy the extracted folder with the Vercel CLI from this directory using `vercel` and then `vercel --prod`.

## Important
- Keep `index.html`, `style.css`, `script.js`, `data/`, `services/`, and `assets/` together at the root.
- This project uses browser LocalStorage for demo data. Accounts and bookings are stored in each visitor's browser, not in a shared database.
