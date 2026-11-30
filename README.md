# Leonard at 40: The Golden Chapter — VIP Gala Frontend

Interactive gala invitation and RSVP web application for **Leonard at 40: The Golden Chapter** (January 1, 2027 at Thaba Moshate Hotel, Burgersfort), featuring an interactive fireworks engine, guest tier selection, local soundtrack playback, and optional `n8n` webhook integration.

---

## Project Structure

```text
C:\Users\mokga\Projects\vip-gala-birthday
├── index.html
├── README.md
└── assets
    ├── audio
    │   ├── ukushona-kwelanga.mp3
    │   └── impilo-yami.mp3
    └── images
        └── vip-gala-birthday.webp
```

> **Note on Media Files:** Make sure `assets/images/vip-gala-birthday.webp` and any local audio tracks inside `assets/audio/` are present before pushing to Git so images and soundtracks load on Vercel. If a file is missing, the UI gracefully falls back with a helpful notice.

---

## Running Locally

### Option 1: Open Directly in a Browser
Double-click `index.html` in `C:\Users\mokga\Projects\vip-gala-birthday` (or open it with Chrome, Edge, or Brave).

### Option 2: Run a Local Static Server (Recommended for Audio & Testing)
Open PowerShell in the project folder and start a local server:

```powershell
cd C:\Users\mokga\Projects\vip-gala-birthday
npx --yes serve .
```

Then open the local URL printed in the terminal (for example, `http://localhost:3000`).

---

## Current Backend Status (`n8n` — Paused for Later)

The backend workflow in `n8n` (`v2.49.8`) is partially built and will be completed in a later session:
- **Trigger:** `Webhook` (`GET`) endpoint on local `n8n` (`localhost:5678`)
- **Transform:** `Code` node normalizing `guestName`, `guestTier`, and `songRequest` with an `Africa/Johannesburg` (`SAST`) timestamp and `isVipPriority` flag (`guestTier === "Royal Table"`)
- **Routing & Storage:** `IF` node splitting VIP vs. standard guests into the `golden_chapter_rsvps` Data Table (`guestName`, `guestTier`, `isVipPriority`, `songRequest`, `receivedAtSAST`, `status`)

> **Important Before Deploying to Vercel:** Because `http://localhost:5678` only runs on your local Windows machine, external visitors opening your Vercel link won't be able to reach `localhost:5678` unless you expose `n8n` publicly (for example, via a tunnel or hosted `n8n` instance) or temporarily handle RSVP confirmations in the UI until the backend is published.

---

## Pushing to Git

1. Initialize Git (if not already initialized) inside `C:\Users\mokga\Projects\vip-gala-birthday`:

   ```powershell
   git init
   git branch -M main
   ```

2. Stage and commit your files:

   ```powershell
   git add .
   git commit -m "Add VIP Gala invitation UI and README"
   ```

3. Create a new repository on GitHub (or your preferred Git host), add it as `origin`, and push:

   ```powershell
   git remote add origin https://github.com/<your-username>/vip-gala-birthday.git
   git push -u origin main
   ```

---

## Deploying to Vercel for a Shareable Link

1. Go to [vercel.com](https://vercel.com) and sign in with your Git provider account.
2. Click **Add New... → Project** and import your `vip-gala-birthday` repository.
3. Keep the default settings:
   - **Framework Preset:** `Other` (static HTML)
   - **Build Command:** *(leave empty)*
   - **Output Directory:** *(leave empty / root)*
4. Click **Deploy**.
5. Once the deployment finishes, copy your generated `https://<project-name>.vercel.app` URL and share it with your network. Future `git push` updates to `main` will automatically redeploy.