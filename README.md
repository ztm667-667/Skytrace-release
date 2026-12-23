<div align="center">

<img src="assets/skytrace-logo.png" alt="SKYTRACE" width="340" />

**Free, Portable, GPU-Accelerated Livery & Vinyl Studio for Forza Horizon 6**

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

*Pure C++ / Qt6 / OpenCV · CUDA & OpenCL Dual Backends · ~71 MB Portable Zip · Zero Python Setup · 5 UI Text Languages*

</div>

---

## Contributors & Partners

- **Creator & Lead Developer**: Harry ([ztm667-667](https://github.com/ztm667-667))
- **Code & Engineering Contributors**: [Yuki-Kitayama](https://github.com/Yuki-Kitayama), [F3ankk (Daohui Xie)](https://github.com/F3ankk)
- **VE Handoff Partner (FH6 Vinyl Group Editor)**: [KlaraStellaa](https://github.com/KlaraStellaa) ([FH6-Vinyl-Group-Editor](https://github.com/KlaraStellaa/FH6-Vinyl-Group-Editor))
- **LOGO Library Partner**: 彩绘公社 (Livery Commune)
- **Original LOGO Creators**: 暴躁老面, 隐性显杏珠, 冰晶, Sh1onQwQ, Aoba, F3ankk *(Please respect original creators and do not re-share their vinyl groups.)*

---

## Quick Start

1. Download the latest Windows x64 archive (`Skytrace20270101.zip`) from [**Releases**](https://github.com/ztm667-667/Skytrace-release/releases/latest).
2. Extract the entire archive to a folder (keep `Skytrace.exe` together with its bundled DLLs, Qt plugins, and resource packs).
3. Launch `Skytrace.exe`. Click the globe icon in the top-right corner to switch UI text language at any time (**English / 简体中文 / 繁體中文 / 日本語 / 한국어**).

> **Save Safety Notice**: Always **close Forza Horizon 6 completely** and wait for cloud sync to finish before using **Save Import** or **Game Saves** write operations. Keep a manual backup of your save folder.

---

## Full Feature Breakdown

### 1. Create & Image Preprocessing
- **Single & Batch Input**: Drag-and-drop or browse one or multiple images (`PNG`, `JPG/JPEG`, `BMP`, `WEBP`) with queue navigation.
- **Built-in Offline Cutout Studio (`Cutout`)**: Zero AI models, instant startup, pure OpenCV + Qt PS-style toolkit right below `Split Crop`:
  - **Magic Wand (`W`)**: Tolerance slider (1–100), Contiguous / Global color toggle, `Shift + Click` to restore removed areas.
  - **Smart Select GrabCut (`G`)**: Drag a box around the subject, then refine edges with Keep (green) / Erase (red) guide strokes.
  - **Polygon Lasso (`L`)**: Click to place vertices, double-click or click start to close, right-click to undo last point, Keep Inside (`Enter`) or Erase Inside (`Delete`).
  - **Keep Brush (`B`) & Eraser (`E`)**: Adjustable size (2–160 px) and hardness (10–100%), right-click to temporarily invert brush.
  - **Edge Refine**: Contract 1px, Expand 1px, Feather 2px, One-Click Defringe White / Defringe Black.
  - **Canvas & History**: Scroll-to-zoom, `Space + Drag` or middle-click pan, double-click to fit, 4 backdrops (Checker / Dark / Light / Green), Hold-to-Compare original, 30-step Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), Reset, Export Transparent PNG, or Apply directly back to Create.
- **Cross-Body Split Crop (`Split Crop`)**:
  - Supports **Straight Crop (rectangle)** and **Custom Crop (open polyline 2-point cut or closed polygon)** with self-intersection checks, right-click undo, and draggable handles.
  - Preview all split tiles before confirming, delete unwanted tiles or undo deletions, and perform multi-cut splits in place.
- **Generation Modes & Dual GPU Backends**:
  - **Portrait / Fine Mode (Fine 15)**: Joint optimization using 15 calibrated FH6 native shapes for smooth gradients, crisp anime eyes, and zero transparent-area spill.
  - **Logo / Hard-Edge Sticker Mode**: Optimized for flat logos, racing decals, and crisp typography.
  - **Local Refinement Mode**: Generate a base first, then add high-density detail to selected regions.
  - **Customizable Parameters**: Layer budget, search iterations (`1–12`), FH6 / FH5 target switch, and advanced resolution/color/learning-rate controls.
  - **Dual GPU Backends**: Supports **NVIDIA (CUDA)** and **AMD / Intel (OpenCL)** via decoupled IPC v7 architecture.

### 2. Local Refinement (Region Refine)
- **Strict Polygon Hard Constraints**: Add layers inside any custom polygon region with zero spill or pixel changes outside the boundary.
- **Same Fine 15 GPU Engine**: High layer utilization and fast convergence, with optional manual total layer budget override (auto-managed by default).
- **History Timeline & 4-View Comparison**: Browse every refinement node, undo/redo, discard unconfirmed redraws, or confirm to keep. Compare **Current Kept / Before Last Redraw / Original Base / Diff Highlight** with synchronized zoom & pan.
- **Batch & Direct Handoff**: Select any finished artwork from a batch to refine, then export `JSON` / `SVG`, send directly to **Import**, or hand off to **VE**.

### 3. Import (Memory & Save Import)
- **Memory Import**: Preview `JSON` / `FH6 SVG` artwork and inject directly into the running game.
- **Save Import**: Single or batch multi-select / drag-and-drop `JSON` and `FH6 SVG` files to create new vinyl groups (with per-item naming) or target existing groups. Automatically detects FH6 save accounts with manual folder fallback.
- **Save Safety Guardrails**: First-time risk notice, running-game process detection (blocks writes while FH6 is open), external cloud-sync change protection, creator-ID template checks, automatic pre-write backups, and post-commit read-back verification.

### 4. LOGO Library (314 Built-in Offline SVGs)
- **Curated Offline Pack**: 314 deduplicated community logos from 6 creators packed in a compact compressed asset bundle.
- **Fast Discovery**: Filter by category or creator, search in real time, and multi-select across categories.
- **Local SVG Management**: Import your own local SVGs into the library, delete single or multiple imported copies (original files and built-in logos are always protected).
- **One-Click Actions**: Export SVG or single/double-click import directly into the game (with first-time creator copyright notice).

### 5. Files (Local Files & Game Saves Organizer)
- **Local Files**: Opens your local `temp` folder by default to search, preview, and multi-select generated `JSON` / `SVG` files.
- **Game Saves**: Card-grid browser for all custom vinyl groups in your FH6 save with thumbnails, layer counts, author names, search, sorting, and full save backup.
- **1,400 Native FH6 Shape SVG Export**: Exports vinyl groups to SVG referencing all 1,400 FH6 native shapes, preserving translation, rotation, skew, mirror, non-uniform scale, color, opacity, nested transformed groups, and layer order (embedding only used shapes).
- **Save Maintenance Toolkit**: Send any custom group back to **Region Refine**, scan & clean blank/zero-size layers, rename groups, and single/batch **Safe Delete**.

### 6. Edit in VE (Optional Hand-Drawn Handoff)
- **Seamless Handoff**: Send your own `JSON` / `FH6 SVG` works from the sidebar, result screen, or Region Refine directly into **FH6 Vinyl Group Editor (VE)** for manual vector editing and 3D car body preview.
- **Non-Destructive & Portable**: Generates an isolated SVG copy in cache without altering your original file; remembers your local VE executable path (`Shift + Click` to change). Built-in logos and game saves are excluded from VE handoff to respect original authors.

### 7. UI & Everyday Polish
- **5 UI Text Languages**: Switch anytime via the top-right globe icon between **English** (default on first launch), **简体中文**, **繁體中文**, **日本語**, and **한국어** (persisted across upgrades).
- **Modern Interface**: Dark & Light dynamic glass themes, flicker-free click-through `?` help tooltips, live run log viewer, and built-in update checker.

---

## Core Pages Preview

### 1. Create — Drag & Drop Entry
![Create Home](assets/01-create-home.jpg)

### 2. Ready to Create — Split Crop, Cutout & Generation Modes
![Ready to Create](assets/02-ready-to-create.jpg)

### 3. Import — Memory Import & Save Import
![Import](assets/03-import.jpg)

### 4. LOGO Library — 314 Built-in Offline Logos
![LOGO Library](assets/04-logo-library.jpg)

### 5. Files — Local Files & Game Saves Organizer
![Files and Game Saves](assets/05-files-saves.jpg)

---

## Links

- **Source Repository**: [ztm667-667/Skytrace](https://github.com/ztm667-667/Skytrace)
- **FH6 Vinyl Group Editor (VE)**: [KlaraStellaa/FH6-Vinyl-Group-Editor](https://github.com/KlaraStellaa/FH6-Vinyl-Group-Editor)
