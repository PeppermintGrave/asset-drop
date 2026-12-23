# AssetDrop

**AssetDrop** is a mobile-friendly web tool for bulk-publishing 3D models, script containers (`.rbxm`/`.rbxmx`), audio, decals, images, animations, and videos directly to your Roblox inventory using official Open Cloud APIs, plus a built-in client-side **RBXM / RBXMX Converter** (`?rbxm-converter`) for packaging 3D models and Luau scripts in the browser.

---

## Key Features

- **Batch Inventory Uploads:** Select or drag multiple files at once to upload sequentially with live per-file queue status, custom per-file names, progress tracking, and one-click bulk copying for Asset IDs or `rbxassetid://` URIs.
- **Built-in RBXM / RBXMX Converter (`?rbxm-converter`):** Package 3D models (`.glb`, `.gltf`, `.fbx`, `.obj`, `.stl`, `.dae`, `.ply`, `.3ds`, `.rbxm`, `.rbxmx`) and attach `Script`, `LocalScript`, or `ModuleScript` Luau code locally with zero build dependencies.
- **Auto-Saved Credentials:** API Key, Creator Type, and User/Group ID persist locally in `localStorage` (with a one-click clear button).

---

## Supported Formats & Asset Types

| Category | Supported File Formats | Max Size | Notes |
| :--- | :--- | :--- | :--- |
| **3D Model / Scripts** (`Model`) | `.glb`, `.gltf`, `.fbx`, `.rbxm`, `.rbxmx` | 20 MB | Uploads to **Inventory -> My Packages** (or Group Packages). Scripts must be inside a `.rbxm`/`.rbxmx` container. |
| **Decal** (`Decal`) | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | 20 MB | Max 8000x8000 px. Creates both a Decal ID and an underlying Image ID. |
| **Image / Texture** (`Image`) | `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tga` | 20 MB | Max 8000x8000 px. Best for PBR textures, SurfaceAppearance maps, and UI elements. |
| **Audio** (`Audio`) | `.mp3`, `.ogg`, `.wav`, `.flac` | 20 MB | Max 7 minutes duration. Subject to monthly upload quota. |
| **Animation** (`Animation`) | `.rbxm`, `.rbxmx` | 20 MB | Native `KeyframeSequence` or `CurveAnimation` files only. |
| **Video** (`Video`) | `.mp4`, `.mov` | 20 MB | Requires 13+ ID-verified account (max 5 minutes, up to 4096x2160). Browser relay is capped at 20 MB per file. |

> **Important Note on Packages & Creator Store:** Open Cloud automatically stores all uploaded `Model` assets as **Packages**, which cannot be listed on the Creator Store. Accordingly, AssetDrop uploads all assets directly to your personal or group inventory without attempting Creator Store publishing.

---

## How to Use

1. **Create an Open Cloud API Key:**
   - Open the [Creator Hub Credentials Dashboard](https://create.roblox.com/dashboard/credentials).
   - Create a key with **`assets:write`** permission and set **Accepted IP Addresses** to `0.0.0.0/0`.
2. **Package Scripts or Models (Optional):**
   - Click **RBXM Converter** (`?rbxm-converter`) in the header to load a 3D model and/or Luau script and export a `.rbxm` or `.rbxmx` file (up to 20 MB output).
3. **Upload Your Files:**
   - Open AssetDrop on your phone or computer.
   - Enter your **API Key**, choose **User ID** or **Group ID**, select your **Asset Category**, pick or drop one or more files, review or edit the asset names, and tap **Publish to Roblox Inventory**.
   - Copy the generated Asset ID(s) or `rbxassetid://` URI(s) for use in Studio or scripts.

---

## Disclaimer

AssetDrop is an independent community utility built on public Open Cloud APIs and is not affiliated with or endorsed by Roblox Corporation.
