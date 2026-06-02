# 00 — Overview & Arsitektur

## Apa Itu ZipLoom?

ZipLoom adalah **archive utility desktop** — compress, extract, inspect, dan forensic analysis untuk berbagai format arsip (ZIP, TAR, GZ, BZ2, XZ, ZST, 7z, RAR).

**Tech Stack:**
- **Frontend:** Svelte 5 (JavaScript, bukan TypeScript)
- **Backend:** Rust 2021 edition
- **Desktop Framework:** Tauri v2
- **AI Assistant:** Hermes Agent (DeepSeek V4 Flash)

## Arsitektur Aplikasi

```
┌─────────────────────────────────────────────┐
│              Tauri v2 Shell                   │
│  ┌─────────────────┐  ┌──────────────────┐  │
│  │  Svelte 5 UI     │  │  Rust Backend     │  │
│  │  (WebView)       │◄─┤  (Native Binary)  │  │
│  │                  │IP│                   │  │
│  │  - Compress Tab  │C │  - archive_ops    │  │
│  │  - Extract Tab   │  │  - crypto         │  │
│  │  - Inspect Tab   │  │  - scanner        │  │
│  │  - About Tab     │  │  - filters        │  │
│  └─────────────────┘  │  - license         │  │
│                       └──────────────────┘  │
└─────────────────────────────────────────────┘
```

## Prinsip Desain

1. **100% Offline** — Tidak ada request internet (kecuali update)
2. **NO AI** — Deterministik murni untuk forensik
3. **Open Core** — MIT GitHub + $7.99 binary
4. **Dual Target** — Public (70/30 fitur) + Master (100% unlock)

## Kenapa Tauri?

| Aspek | Tauri v2 | Electron |
|-------|----------|----------|
| Ukuran Binary | ~5-10 MB | ~150-200 MB |
| RAM Usage | ~50-100 MB | ~200-500 MB |
| Bahasa Backend | Rust (safe, fast) | Node.js |
| Cross-platform | macOS/Win/Linux | macOS/Win/Linux |
| App Store Compat | ✅ | ❌ (macOS) |
