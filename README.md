# VTuber Room 3-Layer Spec (OBS Studio & VTube Studio)

Open technical reference and free sample PNG pairs for **3-layer 2.5D VTuber stream rooms**: placing your 2D VTuber or PNGTuber avatar naturally **between** a 16:9 anime room background (`z-far`) and a matching 32-bit transparent PNG foreground desk/microphone overlay (`z-near`).

- **Interactive 2.5D Preview & All 6 Free 2K Packs (No Sign-Up)**: https://2dvtubermaker.com/vtuber-background?utm_source=github.com
- **AI Customizer (Matched 2K Room + 32-Bit RGBA Desk PNG in 1 Click)**: https://2dvtubermaker.com/vtuber-background?utm_source=github.com
- **Live Reference Page (GitHub Pages)**: https://lihong397.github.io/vtuber-room-3-layer-spec/

![Cyber Neon 3-Layer VTuber Room Example](samples/preview-cyber-neon.png)

## Why 3-Layer VTuber Backgrounds Beat Flat Images

Most flat backgrounds leave your avatar floating awkwardly in front of the wall. Splitting the scene into two lighting-matched PNG files solves depth immediately:

| File Name | Format | Resolution | Layer Role |
| :--- | :--- | :--- | :--- |
| `01_room_background_16x9.png` | 24-bit PNG (16:9) | 1920×1080 – 2752×1536 | Far room interior, lighting & window ambience |
| `02_desk_foreground_transparent_rgba.png` | 32-bit RGBA PNG (transparent upper ~75%) | 1920×1080 – 2752×1536 | Foreground desk, boom mic, keyboard, drinks & props |

---

## OBS Studio 3-Layer Source Order (Top → Bottom)

1. **Top (`Foreground`)**: **Image Source** → `02_desk_foreground_transparent_rgba.png` (32-bit transparent PNG)
2. **Middle (`Avatar`)**: **Game Capture** (*Allow Transparency* enabled) or **Window Capture** → VTube Studio / PNGTuber / VtuSnap Live Stage
3. **Bottom (`Background`)**: **Image Source** → `01_room_background_16x9.png` (16:9 room background)

---

## VTube Studio (`Item Order`) Setup

| Asset File | VTube Studio Folder | Exact Layer Setting | Pin Setting |
| :--- | :--- | :--- | :--- |
| `01_room_background_16x9.png` | `StreamingAssets/Backgrounds/` | Select in **Background Picker** (sits behind avatar) | N/A |
| Your 2D VTuber Model | Loaded Live2D / VTS Model | Default **`Order 0`** | N/A |
| `02_desk_foreground_transparent_rgba.png` | `StreamingAssets/Items/` | Load as **Item** → set **`Item Order` to `+1`** (or higher) | Leave **Unpinned** so the desk stays grounded while your avatar moves behind it |

---

## Free Sample Pairs in This Repo (`samples/`)

- **Cyber Neon Gaming Room**: [`01_cyber_neon_room_16x9.png`](samples/01_cyber_neon_room_16x9.png) + [`01_cyber_neon_desk_rgba.png`](samples/01_cyber_neon_desk_rgba.png)
- **Rainy Lo-Fi Cafe**: [`05_lofi_cafe_room_16x9.png`](samples/05_lofi_cafe_room_16x9.png) + [`05_lofi_cafe_desk_rgba.png`](samples/05_lofi_cafe_desk_rgba.png)

Download all **6 free matched room + transparent desk packs** (Cyber Neon, Cozy Pastel Bedroom, Arcane Witch Study, Sakura Tatami Studio, Rainy Lo-Fi Cafe, Starlight Observatory), test your own avatar live behind any desk with webcam/mic tracking, or generate custom matched room + transparent RGBA desk sets with AI (12–30 credits, 1K/2K):

👉 **https://2dvtubermaker.com/vtuber-background?utm_source=github.com**

## License

- **Commercial streaming allowed**: Free for monetized Twitch, YouTube, Kick, TikTok & Bilibili streams and VODs.
- **No sign-up, no watermark, no attribution required** (crediting VtuSnap / `2dvtubermaker.com` is appreciated).
- Do not resell or repackage the raw PNG files as standalone asset packs.
