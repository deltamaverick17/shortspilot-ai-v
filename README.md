# ShortsPilot AI V2 — fresh repository starter

This ZIP fixes the Next.js App Router folder structure. The dashboard source is now in `app/`.

## Create a NEW GitHub repository

1. Open https://github.com/new.
2. Set the repository name to `shortspilot-ai-v2`.
3. Choose Public or Private, then create the repository.
4. Upload the extracted contents of this ZIP to the new repository root.

## Upload files

1. Open your repository: https://github.com/new
2. Remove the old root-level `page.tsx`, `layout.tsx`, and `globals.css` files (the corrected copies are inside `app/`).
3. Upload **all files and folders from inside this ZIP** to the repository root. Keep the `app` folder itself.
4. Commit the changes to the `main` branch.

Your repository should look like:

```text
shortspilot-ai/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
└── tsconfig.json
```

## Deploy on Vercel

1. Go to https://vercel.com/new
2. Import `shortspilot-ai-v2`.
3. Framework preset should be **Next.js**.
4. Use the repository root as the Root Directory.
5. Click **Deploy**.

## Run locally

Requires Node.js 20.9+.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Important implementation status

This is a frontend dashboard starter. It currently supports selecting a local video file in the browser. It does **not** yet upload to cloud storage, generate AI clips, render Shorts, connect YouTube, schedule posts, or retrieve analytics. Those require backend services, storage, video processing, AI integrations, and YouTube OAuth/API setup.
