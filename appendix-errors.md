# APPENDIX — Error Catalog

> Semua error yang pernah muncul dan solusinya. Cari berdasarkan kode error atau kata kunci.

---

## 📂 Compilation Errors (Rust)

### `error[E0670]: async fn is not permitted in Rust 2015`

**Cause:** Rust 2015 edition gak support `async fn`. Tapi Cargo.toml udah set `edition = "2021"`.

**Fix:** Abaikan error ini — **false positive** dari lint parser. Build tetap OK. Error ini muncul karena file Rust punya `async fn` yang valid tapi parser salah interpretasi.

✅ `cargo build` works despite this error.

---

### `error[E0255]: the name '__cmd__cancel_scan' is defined multiple times`

**Cause:** Tauri v2 macro `#[tauri::command]` generate internal macro name. Kadang konflik kalo function `pub`.

**Fix:** Hapus `pub` dari function:
```rust
// ❌ pub fn cancel_scan() { }
// ✅ fn cancel_scan() { }
```

---

### `error[E0425]: cannot find type AtomicBool in this scope`

**Cause:** `use std::sync::atomic::AtomicBool` ada di dalam scope fungsi, bukan top-level.

**Fix:** Pake fully qualified path:
```rust
fn generate_forensic_report_inner(
    cancel: &std::sync::atomic::AtomicBool,
)
```

Atau pindahin `use` ke top-level file.

---

### `error[E0061]: this enum variant takes 2 arguments but 1 argument was supplied`

**Cause:** `sevenz_rust::Error::Io` butuh 2 arguments: `(std::io::Error, Cow<'static, str>)`.

**Fix:**
```rust
return Err(sevenz_rust::Error::Io(
    std::io::Error::new(std::io::ErrorKind::Interrupted, "SCAN_CANCELLED"),
    std::borrow::Cow::Borrowed("")
));
```

---

### `error[E0382]: borrow of moved value: 'name'`

**Cause:** Variable `name` (String) dipindah ownership ke closure atau struct, tapi dipake lagi setelahnya.

**Fix:** Clone sebelum move:
```rust
let n = name.clone(); // clone before move
some_function(name);   // name moved here
println!("{}", n);     // n is still alive
```

---

### `error[E0277]: the trait bound 'sevenz_rust::Error: From<&str>' is not satisfied`

**Cause:** Di callback `for_each_entries`, error type adalah `sevenz_rust::Error`, bukan `String`. Jadi `"msg".into()` gak bisa.

**Fix:**
```rust
// Di dalam sevenz_rust callback
return Err(sevenz_rust::Error::Io(
    std::io::Error::new(std::io::ErrorKind::Other, msg),
    std::borrow::Cow::Borrowed("")
));
```

---

## 🖥️ Frontend Errors (Svelte 5)

### 🔴 Svelte 5 Rune: state not reactive

**Cause:** Variable biasa (let x) vs `$state(x)` di Svelte 5.

**Fix:** Semua variable yang perlu reactive harus pake `$state()`:
```svelte
<script>
  let tab = $state(0);      // ✅ reactive
  let counter = 0;          // ❌ NOT reactive
</script>
```

---

### 🔴 Toast Auto-Dismiss Bikin User Bingung

**Cause:** `$effect` auto-dismiss `msg` setelah 6 detik — error ilang sebelum user lihat.

**Fix:** Jangan dismiss error messages (yang mulai dengan ❌):
```javascript
$effect(() => {
  if (msg && !msg.startsWith("❌")) {
    const t = setTimeout(() => msg = "", 6000);
    return () => clearTimeout(t);
  }
});
```

---

### 🔴 Template Crash Silent (Event Handlers Mati)

**Cause:** Error di `sortedEntries()` atau `buildTree()` (misal `.path` undefined) bikin Svelte 5 template crash. Semua event handler jadi gak berfungsi.

**Fix:** Guard setiap property access:
```javascript
function sortedEntries() {
  let list = [...insEntries];
  if (!list.length) return list;
  try {
    list.sort((a, b) => (a.path || "").localeCompare(b.path || ""));
  } catch(e) { console.error('[SORT] error:', e); }
  return list;
}
```

---

### 🔴 Tab Inspect Gak Bisa Diklik

**Cause 1:** Modal overlay `forensicPwOpen` pake `position: fixed; z-index: 200` nutup tab buttons.

**Cause 2:** `insBusy` stuck `true` karena `loadForensic` hang tanpa timeout.

**Fix:**
1. Tambah timeout di invoke calls
2. Loading indicator biar tau proses jalan
3. Guard `buildTree` biar gak crash

---

### 🔴 `loadForensic` Dipanggil Tanpa `await`

**Cause:** `pickInsArchive()` panggil `loadForensic(sel)` tanpa `await` — jadi fire-and-forget. Error gak terdeteksi.

**Fix:**
```javascript
async function pickInsArchive() {
  const sel = await open({...});
  if (sel) { await loadForensic(sel); }  // ✅ await
}
```

---

## 🔧 Tauri IPC Errors

### 🔴 Sync Command Blocking UI

**Cause:** Tauri v2 sync command berpotensi blocking thread pool di Windows.

**Fix:** 
1. Pake `std::thread::spawn` untuk heavy computation
2. Pake polling-based progress (bukan event-based)
3. Pastikan ada timeout di frontend (30s untuk list, 120s untuk full scan)

---

### 🔴 Progress Bar via Event Tidak Sampai

**Cause:** `app.emit()` dari blocking thread gak reliable — event bisa ilang sebelum UI sempet render.

**Fix:** Ganti ke **polling-based** approach: background thread update global static state, frontend polling tiap 500ms:
```javascript
// Frontend
scanInterval = setInterval(async () => {
  const prog = await invoke("get_scan_progress");
  scanProgress = prog.percent;
  if (prog.isDone) clearInterval(scanInterval);
}, 500);
```

---

## 🐍 Hermes Agent / Tool Errors

### 🔴 File Not Found (System Path)

**Cause:** Path hardcoded for Linux (`/home/kali/...`), gagal di Mac/Windows.

**Fix:** Pake `env!("CARGO_MANIFEST_DIR")` untuk path relatif ke crate root:
```rust
let dir = PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("tests").join("samples");
```

---

### 🔴 LazyLock Race Condition di Test

**Cause:** Test pertama mulai nulis sample files, test lain mulai baca sebelum selesai.

**Fix:** Pake `std::sync::LazyLock` + hapus dir setiap run biar fresh:
```rust
static SCENARIO_DIR: LazyLock<PathBuf> = LazyLock::new(|| {
    let dir = ...;
    let _ = std::fs::remove_dir_all(&dir);
    // create all files synchronously
    dir
});
```
