<div align="center">

# 👑 Leonard at 40: The Golden Chapter
### *VIP Royal Birthday Gala & Interactive RSVP Experience*

**January 1, 2027 · Thaba Moshate Hotel Casino and Convention Resort · Fetakgomo Tubatse**

[![Live Gala Site](https://img.shields.io/badge/Live_Gala_Experience-vip--gala--birthday.vercel.app-d97706?style=for-the-badge&logo=vercel&logoColor=white)](https://vip-gala-birthday.vercel.app/)
[![Milestone](https://img.shields.io/badge/Milestone-40th_Royal_Chapter-0f172a?style=for-the-badge&logoColor=facc15)](#the-golden-chapter-gallery)
[![Stack](https://img.shields.io/badge/Frontend-HTML5_%7C_Tailwind_%7C_Canvas-eab308?style=for-the-badge)](#project-structure)

---

<img src="./assets/images/vip-gala-birthday.webp" alt="Leonard Phokane — Guest of Honor: The Golden Chapter" width="420" />

*“A Night Under the Desert Moon — stepping boldly into forty years of vision, grace, and royal celebration.”*

</div>

---

## 🖼️ The Golden Chapter Gallery

To celebrate this 40th milestone in style, the repository is designed as a visual tribute combining bespoke AI-generated gala artwork with interactive web engineering. Below is the curated exhibition layout for the celebration assets:

| Exhibition Piece | Visual Preview | Milestone Story & Creative Direction |
| :--- | :---: | :--- |
| **I. The Guest of Honor**<br>*Hero Portrait (`vip-gala-birthday.webp`)* | <img src="./assets/images/vip-gala-birthday.webp" alt="Guest of Honor Portrait" width="220" /> | **Royal Desert Formal:** Framed in brushed champagne gold on the live site, celebrating Leonard Phokane at 40 against a starlit desert-night palette. |
| **II. Thaba Moshate Royal Arrival**<br>*Venue & Red Carpet (`gala-venue-arrival.webp`)* | <img src="https://image.pollinations.ai/prompt/luxury%20african%20desert%20palace%20hotel%20night%20gold%20lanterns%20red%20carpet%20starlit%20sky%20cinematic%208k?width=600&height=400&nologo=true" alt="Thaba Moshate Royal Arrival" width="220" /> | **19:30 SAST · Fetakgomo Tubatse:** Golden lanterns, welcome elixirs, and regal hospitality at *Thaba Moshate Hotel Casino and Convention Resort*. |
| **III. Candlelit Gala Banquet**<br>*Royal Table & Strings (`gala-banquet-hall.webp`)* | <img src="https://image.pollinations.ai/prompt/opulent%20black%20and%20gold%20gala%20banquet%20table%20candlelight%20champagne%20glasses%20orchestral%20luxury%20night%20photorealistic?width=600&height=400&nologo=true" alt="Candlelit Gala Banquet" width="220" /> | **21:00 SAST · Royal Table Tier:** An intimate evening of fine dining, live orchestral strings, and curated Amapiano soul. |
| **IV. Midnight Grand Salvo**<br>*Fireworks & Crown Toast (`midnight-grand-salvo.webp`)* | <img src="https://image.pollinations.ai/prompt/golden%20and%20royal%20white%20fireworks%20exploding%20over%20desert%20dunes%20midnight%20celebration%20champagne%20toast%20cinematic?width=600&height=400&nologo=true" alt="Midnight Grand Salvo" width="220" /> | **00:00 SAST · New Year's Day 2027:** Interactive HTML5 Canvas pyrotechnics in champagne gold and royal white lighting up the Limpopo night sky. |

> **Tip for Offline Archiving:** Pieces **II–IV** above render live AI-crafted milestone visuals directly in GitHub's README viewer. If you want local copies inside `assets/images/`, save them using the filenames listed in the table above.

---

## 🎶 Curated Gala Soundtrack

The frontend includes a custom `<audio>` engine with URL-encoded path resolution and graceful fallback notices for the evening's featured tracks:

1. **Kwelanga 2.0** — *Bassie, M-Touch, Range, Amaza ft. Tman, Xpress, LeemcKrazy*
2. **Impilo Yami (My Life)** — *Soulful Deep Amapiano · Emotional Love & Pain Anthem*

---

## 📁 Project Structure

```text
C:\Users\mokga\Projects\vip-gala-birthday
├── index.html
├── README.md
└── assets
    ├── audio
    │   ├── Bassie, M-Touch, Range, Amaza - Kwelanga 2.0 ft. Tman, Xpress, LeemcKrazy, [Official Lyric Video] [mhuFOo8FgyI].mp3
    │   └── Impilo Yami (My Life) – Soulful Deep Amapiano _ Emotional Love & Pain Anthem. [orxIxOLsyTM].mp3
    └── images
        └── vip-gala-birthday.webp
```

> **Note on Media Files:** Ensure `assets/images/vip-gala-birthday.webp` and both `.mp3` files in `assets/audio/` are committed and pushed to `main` so portraits and soundtracks load seamlessly on Vercel.

---

## 🚀 Running Locally

### Option 1: Open Directly in a Browser
Double-click `index.html` inside `C:\Users\mokga\Projects\vip-gala-birthday` to preview the hero showcase, interactive fireworks canvas, and RSVP card.

### Option 2: Run a Local Static Server (Recommended for Audio & Testing)
Open PowerShell in the project folder and launch `serve`:

```powershell
cd C:\Users\mokga\Projects\vip-gala-birthday
npx --yes serve . -l 3000
```

Open `http://localhost:3000` in Chrome, Edge, or Brave, click anywhere on the night sky to launch custom fireworks, and toggle **Music: ON** in the top navigation bar.

---

## ⚙️ Backend Workflow Status (`n8n` Automation)

The RSVP pipeline is wired to an `n8n` (`v2.49.8`) automation workflow:

* **Trigger:** `Webhook` (`GET`) endpoint receiving `guestName`, `guestTier`, and `songRequest`
* **Transform:** `Code` node normalizing guest details with an `Africa/Johannesburg` (`SAST`) timestamp and `isVipPriority` flag (`guestTier === "Royal Table"`)
* **Routing & Storage:** `IF` node splitting VIP vs. standard guests into the `golden_chapter_rsvps` SQLite Data Table (`guestName`, `guestTier`, `isVipPriority`, `songRequest`, `receivedAtSAST`, `status`)

### Building & Connecting the n8n Workflow (From Setup to Live App)

1. **Install & start n8n:**
   - **Docker:**
     ```bash
     docker run -it --rm \
       --name n8n \
       -p 5678:5678 \
       -v n8n_data:/home/node/.n8n \
       docker.n8n.io/n8nio/n8n
     ```
   - **npx:**
     ```bash
     npx n8n
     ```
   - Open `http://localhost:5678` and finish owner setup.

2. **Configure the Webhook trigger node:**
   - Create a new workflow and add a **Webhook** node set to `GET` with path `6a904fe5-c165-4557-b993-aacb8a8b9008` (matching `N8N_WEBHOOK_URL` in `index.html`).
   - Set **Respond** to `Immediately` or `When Last Node Finishes` (or add a **Respond to Webhook** node for a custom JSON confirmation).

3. **Normalize fields in a Code node:**
   - Read incoming fields from `$json.query` (`guestName`, `guestTier`, `songRequest`, `guestEmail`, `plusOnes`, `toastNote`, `passCode`).
   - Format `receivedAtSAST` using `Africa/Johannesburg` (`en-ZA`), compute `isVipPriority` (`guestTier === "Royal Table"` or `"ROYAL COURT VIP"`), and pass the normalized object forward.

4. **Route with an IF node & store records:**
   - Branch VIP vs. standard guests with an **IF** node.
   - Save records to your `golden_chapter_rsvps` Data Table / database / sheet, and optionally add notification nodes (email, WhatsApp, or Slack) for VIP arrivals.

5. **Test, switch to Production URL, and activate:**
   - Use `/webhook-test/6a904fe5-c165-4557-b993-aacb8a8b9008` in `index.html` with **Listen for test event** active in n8n to inspect test payloads.
   - Once verified, point `N8N_WEBHOOK_URL` to your n8n `/webhook/...` production URL (using a public/hosted n8n URL if testing from `https://vip-gala-birthday.vercel.app/`), save, and toggle the workflow **Active / Published**.

> **Live Deployment Note:** While `N8N_WEBHOOK_URL` points to `http://localhost:5678`, public visitors on [https://vip-gala-birthday.vercel.app/](https://vip-gala-birthday.vercel.app/) will see a friendly offline notice on RSVP submission until `n8n` is exposed via a public URL or tunnel.

---

## 📦 Git & Vercel Deployment

### Commit & Push Gallery Updates
```cmd
cd C:\Users\mokga\Projects\vip-gala-birthday
git add README.md index.html assets/
git commit -m "Update README gallery and media paths for Leonard at 40"
git push origin main
```

### Vercel Hosting Configuration
* **Live Production URL:** [https://vip-gala-birthday.vercel.app/](https://vip-gala-birthday.vercel.app/)
* **Framework Preset:** `Other` (Static HTML)
* **Root Directory:** `./`
* **Build & Output Commands:** *(Leave empty — automatic redeploys trigger on every push to `main`)*