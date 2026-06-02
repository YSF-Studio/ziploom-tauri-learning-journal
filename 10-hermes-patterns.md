# 10 — Hermes Agent Patterns

> Cara maksimal pake Hermes Agent (atau AI coding assistant lain) untuk develop Tauri v2 app. Best practices yang udah teruji di ZipLoom.

---

## 🎯 Pattern 1: Subagent untuk Task Kompleks

**Kapan:** Task > 5 langkah atau butuh baca banyak file.

**Cara:**
```
Gunakan delegate_task() untuk spawn subagent.
Beri context yang detail: file paths, error messages, constraints, what NOT to do.

Contoh:
- "Baca file X, Y, Z. Implementasi fitur A. JANGAN ubah fungsi B, C, D."
- "Cari root cause dari bug X. Fokus di file Y. Jangan utak-atik Z."
```

**Pain Point:** Subagent kadang kehabisan iterasi (max_iterations). Kalo butuh banyak patch, pecah jadi beberapa task kecil.

✅ **Do:** Satu subagent untuk satu goal spesifik.
❌ **Don't:** Satu subagent untuk "bikin semuanya" — bakal timeout.

---

## 🎯 Pattern 2: Konteks yang Detail

**Kapan:** Setiap kali minta bantuan AI.

**Cara:**
Include di context:
- File paths yang relevan
- Error messages lengkap (copy-paste, bukan "error")
- Versi library / framework
- Apa yang SUDAH dicoba
- Apa yang JANGAN diubah

**Contoh baik:**
```
File: src/routes/+page.svelte (line 180-196)
Masalah: loadForensic() hang. Ada timeout 10s.
Yang udah dicoba: naikin timeout jadi 30s, tapi masih error.
JANGAN ubah: fungsi compress(), extract(), Rust backend.
```

**Contoh buruk:**
```
Inspect tab gak bisa — tolong fix.
```

---

## 🎯 Pattern 3: Multiple Small Patches > One Big Patch

**Kapan:** Setiap kali perlu ngubah file.

**Cara:**
Gunakan `patch()` untuk perubahan kecil dan terfokus. Jangan `write_file()` untuk rewrite besar.

```
# ✅ BAIK: 5 patch kecil
patch(file, old="let x = 1", new="let x = 2")
patch(file, old="fn old_name", new="fn new_name")

# ❌ BURUK: 1 rewrite besar (risiko hilangin kode)
write_file(file, content="... entire 500 lines ...")
```

**Kenapa:** Patch punya **fuzzy matching** — gak perlu exact match. Safety net lebih baik.

---

## 🎯 Pattern 4: Jangan Percaya Subagent 100%

**Kapan:** Setiap subagent selesai.

**Cara:**
Subagent summary adalah **self-report**, bukan verified facts. Subagent bisa klaim "file written" atau "upload successful" padahal gagal.

**Selalu verify:**
```bash
# Kalo subagent klaim file berubah
cat path/to/file

# Kalo subagent klaim push berhasil
git log --oneline -1

# Kalo subagent klaim test lulus
cargo test
```

---

## 🎯 Pattern 5: Memory Management

**Kapan:** Setiap sesi Hermes Agent.

**Cara:**
Gunakan `memory()` untuk nyimpen:
- Preferensi user (panggilan "Master", suka solusi langsung jalan)
- Fakta environment (OS, tool versions, path quirks)
- Konvensi project (YSF Studio apps end with "Loom")

**JANGAN simpen ke memory:**
- Progress task (gunakan `session_search()` untuk recall)
- PR numbers, commit SHAs, issue numbers (stale dalam seminggu)

---

## 🎯 Pattern 6: Cron Jobs untuk Background Task

**Kapan:** Perlu task recurring (trading monitor, backup, report).

**Cara:**
Gunakan `cronjob()` untuk schedule:
```javascript
// Contoh: monitoring tiap 5 menit
cronjob({
  action: "create",
  schedule: "every 5m",
  prompt: "Check X. If Y > threshold, alert to channel Z.",
  deliver: "telegram:-1001234567890"
})
```

---

## 🎯 Pattern 7: Handle Hardcoded Paths

**Kapan:** Kode punya path absolut (contoh: `/home/kali/...`).

**Cara:** 
Path absolut di development environment BEDA dengan production. Pake relative path atau env variable:
```rust
// ❌ Hardcoded
PathBuf::from("/home/kali/ziploom-dummy-test/project")

// ✅ Portable  
PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("tests").join("samples")
```

---

## 🎯 Pattern 8: Error Handling di Tauri Command

**Kapan:** Bikin command yang bisa return error.

**Cara:**
Gunakan `Result<T, String>` untuk Tauri command:
```rust
#[tauri::command]
pub fn my_command(name: String) -> Result<String, String> {
    if name.is_empty() {
        return Err("Name cannot be empty".into());
    }
    Ok(format!("Hello, {}!", name))
}
```

**Frontend:**
```javascript
try {
  const result = await invoke("my_command", { name: "World" });
} catch (e) {
  // e is the error String from Rust
  console.error(e);
}
```

---

## 🎯 Pattern 9: Testing Strategy dengan Hermes

**Kapan:** Butuh nulis test.

**Cara:**
1. **Unit tests** — pake `#[test]` di Rust untuk functions pure logic
2. **Integration tests** — pake `$ cargo test --test scenario_tests` untuk real files
3. **GUI tests** — inject JavaScript via Tauri WebView (manual)

**Tips:**
- Generate sample files di test setup (jangan hardcoded paths)
- Pake `--test-threads=1` kalo test pake shared state
- Console.log penting — biar tau progress test

---

## 🎯 Pattern 10: Cross-Platform Build

**Kapan:** Build buat macOS dari Linux, atau Windows dari mana aja.

**Cara:**
Build Tauri **harus** di platform target. Gak bisa cross-compile semudah Rust biasa.

```bash
# Build di platform target masing-masing
# macOS: npm run tauri build
# Windows: npm run tauri build
# Linux: npm run tauri build
```

**Praktis:** Develop di Linux (lebih cepet), build final di masing-masing platform.

---

## 📋 Ringkasan

| Pattern | Use Case | Tool |
|---------|----------|------|
| Subagent | Task kompleks >5 langkah | `delegate_task()` |
| Detail context | Setiap minta bantuan | Semua tool |
| Small patches | Ngubah file | `patch()` |
| Verify subagent | Setelah subagent selesai | `terminal()` |
| Memory | Nyimpen fakta | `memory()` |
| Cron job | Task recurring | `cronjob()` |
| Handle paths | Path absolut | `env!()` macro |
