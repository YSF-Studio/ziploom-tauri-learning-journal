# APPENDIX — Command Cheatsheet

> Referensi cepat untuk develop ZipLoom dan project Tauri lainnya.

---

## 🏗️ Tauri Project

```bash
# Create new project
npm create tauri-app@latest my-app -- --template svelte

# Dev mode (hot reload)
npm run tauri dev

# Build production
npm run tauri build

# Build only frontend
npm run build
```

---

## 🦀 Rust Backend

```bash
# Build
cd src-tauri && cargo build

# Build release
cargo build --release

# Run all tests
cargo test -- --test-threads=1 --nocapture

# Run specific test
cargo test --test scenario_tests -- --nocapture

# Run specific test function
cargo test test_zip_roundtrip -- --nocapture

# Check compilation (fast)
cargo check

# Fix warnings
cargo fix --lib -p ziploom-tauri --tests
```

---

## 🖥️ Frontend (Svelte 5)

```bash
# Install dependencies
npm install

# Add package
npm install package-name

# Dev mode
npm run dev          # Vite only (no Tauri)
npm run tauri dev    # With Tauri window
```

---

## 📦 Git & GitHub

```bash
# Clone
git clone https://github.com/YSF-Studio/ziploom.git

# Status
git status

# Add & commit
git add file.rs
git commit -m "fix: something"
git push

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard changes
git checkout -- file.rs
```

---

## 🔬 Debugging

```bash
# DevTools in Tauri
# Right-click → Inspect Element

# Rust eprintln (appears in Tauri console)
eprintln!("[DEBUG] value: {}", x);

# Frontend console
console.debug('[INSPECT] forensic_load OK');
console.error('[INSPECT] ERROR:', errMsg);
```

---

## 🐍 Hermes Agent CLI

```bash
# Kirim pesan
hermes send "pesan"

# Schedule task
hermes cron create --schedule "every 1h" --prompt "..."

# List skills
hermes skills list

# View skill
hermes skills view skill-name
```

---

## 🏠 Useful Hermes Tools

| Tool | Fungsi | Kapan Pake |
|------|--------|------------|
| `read_file(path)` | Baca file dengan line numbers | Ganti `cat`/`head` |
| `write_file(path, content)` | Tulis file baru | Ganti `echo >` |
| `patch(path, old, new)` | Edit spesifik | Ganti `sed` |
| `search_files(pattern)` | Cari file/konten | Ganti `grep`/`find` |
| `terminal(command)` | Execute shell | Build, git, dll |
| `delegate_task(goal)` | Subagent | Task kompleks |
| `memory(action, ...)` | Simpan preference | Fakta permanen |
| `cronjob(action, ...)` | Schedule task | Recurring job |
