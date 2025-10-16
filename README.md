# Netlify (Git) + Cloudflare R2 Viewer Starter

This repo hosts a **static 3D viewer** on Netlify and loads big `.glb` models from **Cloudflare R2**.

## 1) Prepare GitHub
1. Create a **new GitHub repo** (public or private).
2. Add these files to the repo:
   - `index.html` (viewer)
   - `models.example.json` (copy to `models.json` later)
   - `netlify.toml` (optional headers; no build step)

Commit and push.

## 2) Deploy to Netlify (Free)
1. In Netlify, click **New site from Git**.
2. Connect your GitHub and choose this repo.
3. **Build command:** leave empty
4. **Publish directory:** `.` (a single dot)
5. Deploy. You’ll get a URL like `https://your-viewer.netlify.app`.

## 3) Create an R2 bucket (Cloudflare)
1. Cloudflare dashboard → **R2** → **Create bucket** (e.g., `models`).
2. In the bucket **Settings**, enable **Public bucket** (or set up **Custom Domain** like `models.yourdomain.com`).
3. Set **CORS** (Bucket → **CORS**):
```
[
  {
    "AllowedOrigins": ["https://your-viewer.netlify.app"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedHeaders": ["*"],
    "MaxAgeSeconds": 86400
  }
]
```
4. Upload your `.glb` files to the bucket. Ensure **Content-Type** is `model/gltf-binary`.

## 4) Point the viewer to your R2 files
1. Copy `models.example.json` to `models.json`.
2. Edit `models.json` to list your R2 model URLs, for example:
```
{
  "models": [
    {"name": "House", "url": "https://models.yourdomain.com/house.glb"},
    {"name": "Car", "url": "https://models.yourdomain.com/car.glb"}
  ]
}
```
3. Commit `models.json` → push → Netlify redeploys automatically.

## 5) Make your QR links
- You can link a specific model with a query param:
  `https://your-viewer.netlify.app/?model=https://models.yourdomain.com/house.glb`
- Or link the root and let users choose from the dropdown (fed by `models.json`).

## Tips
- Keep GLBs as small as possible (mesh/texture compression).
- If you add a **custom domain** on Netlify, also add it to the R2 **CORS** `AllowedOrigins`.
- If you want a poster/thumbnail, you can host images on Netlify and add them later to the UI.

## Updating models
- Upload new `.glb` to R2 (no Netlify redeploy needed).
- Update `models.json` in GitHub (to list new URLs) → Netlify auto‑updates.
