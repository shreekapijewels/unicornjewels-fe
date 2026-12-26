# Unicorn Diamond Stock V4 — Frontend (Vercel)
Static HTML/CSS/JavaScript. No Node.js, npm, React, build or API secrets needed.

1. Extract `frontend.zip`. Upload the CONTENTS of the `frontend/` folder to the root of a new private GitHub repository (including `vercel.json`). If you keep the folder itself in a repository, select `frontend` as the Root Directory.
2. Import the repository into a Vercel Pro project. Framework Preset: Other; Build Command: empty; Install Command: empty; Output Directory: `.`. No environment variables. The first deploy can be done before Render exists: login won't work yet.
3. Copy the stable production URL (not a preview URL) and configure Render `APP_ORIGIN` to that exact origin, no trailing slash.
4. After deploying the Render backend, edit `vercel.json` and replace `https://YOUR-RENDER-SERVICE.onrender.com` with the actual HTTPS Render origin. Keep `/api/:path*` on the end. Commit and redeploy.
5. Check `https://YOUR-FRONTEND/api/health` returns `{"status":"ok","database":"postgresql"}`. Open the frontend root page and sign in with admin or staff credentials configured on Render.

Only static UI is public. API endpoints check backend authentication. The Vercel external rewrite makes requests same-origin in the browser. Do not change JS to call Render directly: this would require a different authentication/CORS setup. Cookies are host-only, Secure, HttpOnly, SameSite=Strict. No tokens in localStorage. Only the stable production origin can make POST requests; preview deployments won't authenticate without a separate configuration.

The dashboard updates every 5 seconds while visible and no entry form is open. It preserves V3's synchronous API requests; slow connections can briefly block the UI. Both roles can see purchase costs, supplier balances and profits. Stock and profit use cumulative weighted-average costs, not FIFO/lot-specific accounting. Frontend is not a PWA and requires internet.

See the separate DEPLOYMENT_GUIDE.md for complete setup and validation instructions.
