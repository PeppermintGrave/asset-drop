# AssetDrop

**AssetDrop** is a mobile-friendly web tool for uploading 3D models, script containers (`.rbxm`/`.rbxmx`), audio, decals, images, animations, and videos directly to your Roblox inventory using official Open Cloud APIs.

---

## Supported Formats & Asset Types

| Category | Supported File Formats | Max Size | Notes |
| :--- | :--- | :--- | :--- |
| **3D Model / Scripts** (`Model`) | `.glb`, `.gltf`, `.fbx`, `.rbxm`, `.rbxmx` | 20 MB | Uploads to **Inventory → My Packages** (or Group Packages). Scripts must be inside a `.rbxm`/`.rbxmx` container. |
| **Decal** (`Decal`) | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | 20 MB | Max 8000×8000 px. Creates both a Decal ID and an underlying Image ID. |
| **Image / Texture** (`Image`) | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | 20 MB | Max 8000×8000 px. Best for textures and UI elements. |
| **Audio** (`Audio`) | `.mp3`, `.ogg`, `.wav`, `.flac` | 20 MB | Max 7 minutes duration. Subject to monthly upload quota. |
| **Animation** (`Animation`) | `.rbxm`, `.rbxmx` | 20 MB | Native `KeyframeSequence` or `CurveAnimation` files only. |
| **Video** (`Video`) | `.mp4`, `.mov` | 3.75 GB | Requires 13+ ID-verified account (max 5 minutes, up to 4096×2160). |

> **Important Note on Packages & Creator Store:** Open Cloud automatically stores all uploaded `Model` assets as **Packages**, which cannot be listed on the Creator Store. Accordingly, AssetDrop uploads all assets directly to your personal or group inventory without attempting Creator Store publishing.

---

## How to Use

1. **Create an Open Cloud API Key:**
   - Open the [Creator Hub Credentials Dashboard](https://create.roblox.com/dashboard/credentials).
   - Create a key with **`assets:write`** permission and set **Accepted IP Addresses** to `0.0.0.0/0`.
2. **Upload Your File:**
   - Open AssetDrop on your phone or computer.
   - Enter your **API Key**, choose **User ID** or **Group ID**, select your **Asset Category**, pick your file, and tap **Upload to Inventory**.
   - Copy the generated `rbxassetid://` URI to use directly in Studio or scripts.

---

## Disclaimer

AssetDrop is an independent community utility built on public Open Cloud APIs and is not affiliated with or endorsed by Roblox Corporation.
