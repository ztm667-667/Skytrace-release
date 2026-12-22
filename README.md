<div align="center">

# SKYTRACE

**Free, Portable, GPU-Accelerated Livery & Vinyl Studio for Forza Horizon 6**

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

*Pure C++ / Qt6 / OpenCV · CUDA & OpenCL Dual Backends · ~71 MB Portable Zip · Zero Python Setup*

</div>

---

## Highlights

- **High-Fidelity GPU Generation (Fine 15)**: Joint optimization using 15 calibrated Forza Horizon 6 native shapes for smooth gradients, crisp anime eyes, and clean hair edges—supporting both **NVIDIA (CUDA)** and **AMD / Intel (OpenCL)**.
- **Built-in Offline Cutout & Split Crop**:
  - **Cutout Studio**: Zero-model PS-style cutout tools (Magic Wand, GrabCut smart selection, Polygon Lasso, soft/hard Keep & Erase brushes, Contract/Expand/Feather, White & Black Defringe).
  - **Split Crop**: Straight-line or custom polygon multi-cut splitting with tile preview for cross-body liveries.
- **Local Refinement**: Select any region with strict polygon boundaries to add high-density detail, backed by a full history timeline, undo/redo, and 4-view comparison.
- **314 Built-in Offline Logos**: Searchable by category or creator, with local SVG import/delete and one-click game import.
- **Complete File & Save Manager**: Browse local `temp` JSON/SVG files and FH6 game saves—supports 1,400 native FH6 shape SVG export, send-to-refine, blank-layer cleanup, rename, safe delete, automatic pre-write backups, and game-process safety checks.
- **Optional VE Handoff**: Seamlessly send your own works to **FH6 Vinyl Group Editor (VE)** for manual vector editing and 3D car preview, while keeping Skytrace itself lightweight.
- **5 Native UI Languages**: English (default), Simplified Chinese, Traditional Chinese, Japanese, and Korean.

---

## Core Pages

### 1. Create — Drop & Go
Clean entry screen supporting drag-and-drop single or batch images (`PNG`, `JPG/JPEG`, `BMP`, `WEBP`), with live GPU backend status and instant theme/language switching.

![Create Home](assets/01-create-home.jpg)

### 2. Ready to Create — Cutout, Split Crop & Generation Modes
Access **Split Crop** and **Cutout** right on the preview canvas, then choose between **Portrait / Fine Mode**, **Logo / Hard-Edge Sticker**, or **Local Refinement**.

![Ready to Create](assets/02-ready-to-create.jpg)

### 3. Import — Memory Import & Save Import
Import `JSON` or `FH6 SVG` artwork via **Memory Import** or **Save Import** (single or batch new vinyl groups) with automatic save account detection, backup protection, and game-running checks.

![Import](assets/03-import.jpg)

### 4. LOGO Library — 314 Offline Community Logos
Filter by category or creator, search in real time, import your own local SVGs, export SVGs, or import directly into the game.

![LOGO Library](assets/04-logo-library.jpg)

### 5. Files — Local Files & Game Saves Organizer
Inspect all custom vinyl groups in your FH6 save with thumbnails and layer counts. Send any group back to **Region Refine**, scan and clean blank layers, export SVG, rename, or safely delete.

![Files and Game Saves](assets/05-files-saves.jpg)

---

## Quick Start

1. Download the latest Windows x64 archive from **Releases** (coming soon).
2. Extract the entire archive to a folder (keep `Skytrace.exe` together with its bundled DLLs, Qt plugins, and resource packs).
3. Launch `Skytrace.exe`. Click the globe icon in the top-right corner at any time to switch between **English / 简体中文 / 繁體中文 / 日本語 / 한국어**.

> **Save Safety Notice**: Always **close Forza Horizon 6 completely** and wait for cloud sync to finish before using **Save Import** or **Game Saves** write operations. Keep a manual backup of your save folder.

---

## Links

- **Source Repository**: [ztm667-667/Skytrace](https://github.com/ztm667-667/Skytrace)
