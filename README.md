# MeshDrop

**MeshDrop** is a lightweight, mobile-friendly web utility that lets 3D creators upload `.glb` models and publish them directly to the Creator Store using official Open Cloud APIs—no desktop Studio required.

---

## Features

- **Mobile-First Interface:** Designed to work smoothly on iOS and Android mobile browsers.
- **Bring Your Own Key (BYOK):** Any creator can enter their own Open Cloud API key and User/Group ID.
- **Client-Side Privacy:** API keys and Creator IDs are stored exclusively in your device's local browser (`localStorage`) and are never logged or stored on a database.
- **One-Click Creator Store Publishing:** Automatically lists uploaded models on the Creator Store (Free) or provides a manual publish button after upload.
- **Instant Asset ID Copy:** One-tap button to copy your newly generated Asset ID.

---

## How to Use MeshDrop

### 1. Generate an Open Cloud API Key
1. Open the [Creator Hub Credentials Dashboard](https://create.roblox.com/dashboard/credentials).
2. Click **Create API Key** and give it a name (e.g., `MeshDrop`).
3. Under **Access Permissions**, add:
   - **Assets** (`assets:write`)
   - **Creator Store Products** (`creator-store-product:write`) *(required if using auto-publish)*
4. Under **Security → Accepted IP Addresses**, enter `0.0.0.0/0` (required for mobile data and dynamic Wi-Fi IPs).
5. Click **Save & Generate Key** and copy your key.

### 2. Upload & Publish Your Model
1. Open the live **MeshDrop** webpage on your phone.
2. Paste your **Open Cloud API Key** and select **User ID** or **Group ID** along with your numeric ID.
3. Enter a **Model Name** and optional **Description**.
4. Select a `.glb` file (**max 20 MB**).
5. Leave **Auto-Publish to Creator Store (Free)** checked if you want it listed immediately, then tap **Upload Model**.
6. Once processing completes, tap **Copy Asset ID** or open your new Creator Store listing link.

---

## Self-Hosting Guide

Want to host your own instance of MeshDrop?

1. **Deploy a CORS Relay (Cloudflare Worker):**
   - Browsers block direct cross-origin `POST` requests to `apis.roblox.com`.
   - Deploy a free Cloudflare Worker that forwards requests strictly to `https://apis.roblox.com/` and appends `Access-Control-Allow-Origin: *` headers.
2. **Configure `index.html`:**
   - Update `PROXY_BASE_URL` inside `index.html` with your Worker URL.
3. **Enable GitHub Pages:**
   - Fork or clone this repository, go to **Settings → Pages**, set the branch to `main` (`/ (root)`), and click **Save**.

---

## Limitations

- **File Size:** Open Cloud asset uploads are capped at **20 MB** per `.glb` file.
- **Paid Listings:** This tool publishes models as **Free** on the Creator Store. Paid listings require ID verification, Stripe onboarding, and manual configuration in the Creator Dashboard.

---

## Disclaimer

MeshDrop is an independent community utility built on public Open Cloud APIs. It is not affiliated with, endorsed, sponsored, or specifically approved by Roblox Corporation.
