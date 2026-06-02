# 01 — Setup & Scaffolding

## Pain Points & Solutions

### 🔴 PP-01: Tauri v2 Template Berubah

**Problem:** Tauri v2 CLI beda dari v1. `create-tauri-app` pake Vite + vanilla JS, bukan Svelte 5.

**Solution:**
```bash
# JANGAN pake cara lama
npm create tauri-app@latest

# PAKE ini
npm create tauri-app@latest ziploom -- --template svelte
cd ziploom
npm install
```

### 🔴 PP-02: Rust Edition Mismatch

**Problem:** Cargo.toml pake edition = "2015" tapi `async fn` error.

**Solution:** Set `edition = "2021"` di Cargo.toml. Tapi error tetap muncul karena lint parser misinterpretasi file. **Abaikan pre-existing lint errors — build tetap OK.**

```toml
[package]
edition = "2021"
rust-version = "1.77.2"
```

### 🔴 PP-03: Python Toolchain Mismatch

**Problem:** Hermes Agent di Kali Linux pake Python 3.11, tapi `pip` nunjuk ke Python 3.13.

**Solution:** Selalu pake `uv` (Rust-based package manager) atau venv untuk isolate dependency.

```bash
pip install uv
uv venv
source .venv/bin/activate
```

### 🔴 PP-04: npm Run Build Gagal

**Problem:** `npm run build` error "Could not read package.json" kalo dijalain dari folder salah.

**Solution:** Pastikan `cd` ke folder repo dulu.
