# Lorebook. · Café Studio

> Studio all-in-one berbasis web (1 file HTML, 100% client-side) untuk **scan, audit, merapikan, membuat, mengedit, dan mengetes Lorebook** bagi **SillyTavern**, **Lumiverse**, dan **Janitor AI**.

<p align="center">
  <strong>🌐 Pilih Bahasa / Choose Language:</strong><br/>
  <a href="#-bahasa-indonesia">🇮🇩 Bahasa Indonesia</a> ·
  <a href="#-english">🇬🇧 English</a>
</p>

<p align="center">
  <img alt="Client-Side" src="https://img.shields.io/badge/100%25-Client--Side-2A64B5?style=flat-square" />
  <img alt="Engines" src="https://img.shields.io/badge/Engines-SillyTavern%20%7C%20Lumiverse%20%7C%20Janitor%20AI-167E56?style=flat-square" />
  <img alt="Bilingual" src="https://img.shields.io/badge/UI-ID%20%7C%20ID%2BEN%20%7C%20EN-CC3B80?style=flat-square" />
  <img alt="Made by rottenpalate" src="https://img.shields.io/badge/GitHub-rottenpalate-54657C?style=flat-square&logo=github" />
</p>

---

<details open id="-bahasa-indonesia">
<summary><h2>🇮🇩 Bahasa Indonesia</h2></summary>

### Apa ini?
**Lorebook. · Café Studio** adalah aplikasi web ringan (cukup satu file `index.html`) yang awalnya dibuat sebagai **scanner & panduan menulis Lorebook**, lalu dikembangkan menjadi **editor lengkap + simulator + pembuat regex**.

Cocok dipakai kalau kamu:
- Mau mengecek kenapa Lorebook-mu **bocor** di chat acak atau **nggak pernah nyala**.
- Mau menghemat token tanpa membuang detail penting.
- Mau pindah/konversi Lorebook antar **SillyTavern**, **Lumiverse**, dan **Janitor AI**.
- Mau belajar cara bikin entry yang rapi (World, Location, NPC, NSFW, Secret, Random Event).

> 🔗 **Live Demo:** `https://rottenpalate.github.io/scan-1/` *(ganti `<nama-repo>` sesuai nama repositorimu)*  
> 🔒 **Privasi:** 100% berjalan di browser (tanpa server & tanpa tracking). File dan draf otomatis tersimpan di `localStorage` perangkatmu.

---

### Apa saja fiturnya & buat apa?

#### 1. Topbar (Akses Cepat dari Semua Tab)
| Tombol | Fungsinya |
| :--- | :--- |
| **`↑` (Import)** | Membuka file `.json` Lorebook langsung dari perangkat. |
| **`↓` (Export)** | Mengunduh Lorebook aktif sebagai `.json` (sesuai target engine: objek `{ entries }` untuk ST/Lumi, array `[ ... ]` untuk JAI). |
| **`ID` / `ID+EN` / `EN`** | 1 tombol kecil untuk mengganti bahasa antarmuka, pesan audit, panduan, dan regex secara berurutan. |
| **`Themes`** | Membuka pengaturan **Editor Layout** (`Simple` / `Pro`), **Appearance** (`Dark` / `Light`), dan **Color Theme** (`Blue`, `Mono`, `Sakura`, `Matcha`, `Iris`, `Honey`). Warna **NSFW tetap pink** agar tidak tertukar dengan error merah. |

#### 2. Aksi Awal & Pilihan Target Engine
- **Import** — Unggah / drag-and-drop file `.json` Lorebook.
- **Paste** — Tempel JSON mentah (termasuk array `[ ... ]` dari editor `<>` Janitor AI).
- **Demo** — Memuat contoh Lorebook *Chaldea Archives* untuk langsung mencoba semua fitur.
- **New** — Membuat entry baru dari 7 template siap pakai (`Blank`, `World Setting`, `Location`, `Side NPC`, `NSFW / Intimacy`, `Secret / Twist`, `Random Event`).
- **Mode Engine (`Lumi`, `Lumi Rx`, `ST`, `JAI`)** — Menyesuaikan aturan audit & simulasi sesuai platform:
  - **Lumi**: plain words di Lumiverse (memperingatkan regex & Whole Words).
  - **Lumi Rx**: mode regex di Lumiverse (ingatkan toggle *Use Regex*).
  - **ST**: SillyTavern (auto-regex, dukungan penuh Injection, Sticky, Delay, Recursion).
  - **JAI**: Janitor AI (plain words only, skip Sticky/Recursion, cek *Message Depth* & batas `<150` token).

#### 3. Tab `Scanner` (Audit, Book Info, Tools, Simulator & Editor)
- **Book Info Drawer** (klik nama buku) — Mengatur *Book Name*, *Folder*, *Global Scan Depth*, *Description*, *Export Filename*, plus tombol **Merge (`+`)**, **Undo (`↩`)**, **Download JSON**, dan **Delete Book**. Dilengkapi pill ringkasan `active`, `constant`, `active tok`, dan `total tok`.
- **Health & Token Pie Chart** — Switch antara grafik kesehatan (`Clean`, `Warn`, `Error`) dan distribusi token aktif (`Constant`, `Location`, `NPC`, `NSFW` pink, `Other`).
- **Alat 1-Klik** *(semua dilindungi Undo)*:
  - **Whole Words** — Menyalakan *Match Whole Words* & mematikan *Case Sensitive* pada semua entry.
  - **Dupes** — Menghapus keyword duplikat di dalam entry.
  - **Plain** — Mengubah keyword `/regex/` menjadi kata biasa.
  - **Regex** — Meringkas variasi kata yang mirip menjadi regex `/\b...\b/i`.
  - **NSFW Gate** *(pink)* — Otomatis memasang `Selective: ON` + Secondary Keys eksplisit + pengaturan anti-bocor/loop.
  - **JAI Ready** — Menyiapkan seluruh entry agar kompatibel dengan Janitor AI.
  - **Copy JSON / Copy JAI `[]`** — Salin cepat format ST/Lumiverse atau array Janitor AI ke clipboard.
- **Live Simulator** — Mengetes kalimat chat sebelum dipakai di RP:
  - Input **Pesan User Terbaru (Depth 1)** & **Balasan Bot Sebelumnya (Depth 2+)** untuk menguji *bot echo-loop*.
  - Mendukung **Turn #** (Delay / Min Msgs), **Recursive Scan** (+ peringatan *Recursion Blowout*), **Selective Logic** (`AND ANY`, `NOT ALL`, `NOT ANY`, `AND ALL`), serta **Inclusion Groups**.
- **Entries Editor (`Simple` / `Pro`)**:
  - **Mode `Simple`**: form datar ringkas (cocok untuk edit cepat). Menyimpan di mode Simple **tidak menghapus** pengaturan Pro yang sudah ada.
  - **Mode `Pro`**: terkelompok menjadi *Identity & Content* + 6 sub-accordion dengan *live summary* (`Injection`, `Activation`, `Group`, `Timing`, `Recursion`, `Metadata`).
  - **Expand Editor (`⤢`)**: membuka modal tulis layar lebar lengkap dengan hitungan token/karakter dan chip cepat (`{{char}}`, `{{user}}`, `<world>`, `<location>`, `<npc>`, `<intimacy>`, `- bullet`).
  - **Drag Handle (`⋮⋮`)**: tahan & seret untuk mengurutkan entry (halus di layar sentuh HP maupun mouse).
  - **Switch `ON/OFF` langsung di baris**: entry yang dimatikan berubah jadi **grayscale + garis putus-putus + judul dicoret** dan dilewati saat simulasi/cek tabrakan keyword.
  - **Select Mode & Bulk Actions**: checkbox disembunyikan secara default; klik `☐ Select` untuk memilih banyak entry dan ubah *Group*, *Order*, *Depth*, *ON/OFF*, atau *Delete* sekaligus.
  - **Filter & Search**: cari berdasarkan judul, keyword, group, atau isi teks; filter `All`, `Issues`, `NSFW`, `Clean`, `OFF`; plus tombol `▴ Collapse`.
  - **Smart Fixes & Suggested Keywords**: mendeteksi kata yang terlalu umum (`room`, `bed`, `eyes`, dll.) lalu memberi tombol 1-klik untuk hapus, ganti frasa dari isi teks, atau kunci dengan Secondary Keys.

#### 4. Tab `Regex` (Smart Regex Lab)
- **Smart Builder**: ketik variasi kata dipisah koma (misal `Rayshift, rayshifting`), pilih akhiran cepat (`+s`, `+es`, `+ed`, `+ing`, `+er`, `y→ies`), opsi (`Stem Compress`, `\b`, `/i`, `Auto Accents`), serta daftar kata yang diblokir (*negative lookahead*).
- **Live Tester**: menguji regex langsung pada teks contoh RP dengan highlight kuning pada kata yang cocok.
- **Patterns Library**: 6 contoh pola siap pakai (Whole Word, Endings, Accents, Synonyms, Hyphen/Space, Lookahead NSFW).

#### 5. Tab `Guide` (Tutorial & Panduan Injection)
- **Visual Cheat-Sheet** — Diagram alur injeksi Lorebook ke prompt (bisa diketuk untuk zoom).
- **01 · Blueprints (6 Kategori)** — Panduan, setting, template siap salin, dan larangan untuk *World, Location, NPC, NSFW, Secret, Random Event*.
- **02 · Before vs After** — Contoh memangkas basa-basi agar hemat token + catatan penggunaan paragraf.
- **03 · Token Caps & 4 Keyword Tiers** — Batas ideal token per kategori & level keamanan keyword.
- **04 · Panduan Injection** — Penjelasan ramah mobile mengenai **Position** (*Before/After Char, EM, AN, @ Depth, Outlet*), **Depth** (beda `@ Depth` di ST/Lumi vs `Message Depth` di JAI & alasan tiap angka), **Role** (`System`, `User`, `Assistant`), dan **Order**.
- **05 · Troubleshooter** — Solusi cepat untuk masalah umum (nggak nyala, salah tangkap, looping, NSFW bocor, token boros).

#### 6. Tab `Engines` (Panduan per Platform)
- Visual cheat-sheet (tap to zoom), patokan setting, resep entry, dan alur export/import untuk **SillyTavern**, **Lumiverse**, dan **Janitor AI**.
- **Quick Convert** — Panduan singkat memindahkan file antar platform (`ST ↔ Lumi`, `ST/Lumi → JAI`, `JAI → ST/Lumi`).

---

### Cara Menjalankan / Hosting Sendiri
1. Unduh atau clone repositori ini.
2. **Lokal:** buka langsung file `index.html` di browser (tidak perlu install apa pun).
3. **GitHub Pages:** aktifkan di *Settings → Pages → Deploy from a branch* (`main` / root).

</details>

---

<details id="-english">
<summary><h2>🇬🇧 English</h2></summary>

### What is this?
**Lorebook. · Café Studio** is a lightweight, single-file (`index.html`) web app built to **scan, audit, write, edit, simulate, and learn Lorebooks** for **SillyTavern**, **Lumiverse**, and **Janitor AI**.

Originally started as a Lorebook scanner and writing guide, it now includes a full editor so you can inspect, fix, organize, test, and export everything in one place.

> 🔗 **Live Demo:** `https://rottenpalate.github.io/scan-1/` *(replace `<repo-name>` with your repository name)*  
> 🔒 **Privacy:** 100% client-side (no backend, no tracking). Drafts auto-save locally in your browser's `localStorage`.

---

### Features & What Everything Does

#### 1. Topbar (Always Accessible)
| Control | Purpose |
| :--- | :--- |
| **`↑` (Import)** | Load a `.json` Lorebook from your device from any tab. |
| **`↓` (Export)** | Download your Lorebook as `.json` (`{ entries }` object for ST/Lumi, `[ ... ]` array for JAI). |
| **`ID` / `ID+EN` / `EN`** | One compact button that cycles UI text, audit messages, regex notes, and guides between Indonesian, bilingual, and English. |
| **`Themes`** | Choose **Editor Layout** (`Simple` / `Pro`), **Appearance** (`Dark` / `Light`), and **Color Theme** (`Blue`, `Mono`, `Sakura`, `Matcha`, `Iris`, `Honey`). **NSFW always stays pink** so it never looks like a red error. |

#### 2. Quick Actions & Target Engine Strip
- **Import** — Upload or drag-and-drop a `.json` Lorebook.
- **Paste** — Paste raw JSON (including direct `[ ... ]` arrays from Janitor AI's `<>` editor).
- **Demo** — Load the built-in *Chaldea Archives* sample to explore every feature.
- **New** — Spawn an entry from 7 ready-made templates (`Blank`, `World Setting`, `Location`, `Side NPC`, `NSFW / Intimacy`, `Secret / Twist`, `Random Event`).
- **Engine Mode (`Lumi`, `Lumi Rx`, `ST`, `JAI`)** — Adapts audit rules and simulator behavior to your target platform:
  - **Lumi**: plain-word mode for Lumiverse (flags regex & Whole Words).
  - **Lumi Rx**: regex mode for Lumiverse (reminds you to enable *Use Regex*).
  - **ST**: SillyTavern (auto-regex, full Injection, Sticky, Delay, Recursion support).
  - **JAI**: Janitor AI (plain words only, skips Sticky/Recursion, checks *Message Depth* & `<150` token cap).

#### 3. `Scanner` Tab (Audit, Book Info, Tools, Simulator & Editor)
- **Book Info Drawer** (tap book title) — Edit *Book Name*, *Folder*, *Global Scan Depth*, *Description*, *Export Filename*, plus **Merge (`+`)**, **Undo (`↩`)**, **Download JSON**, and **Delete Book**. Displays live pills (`active`, `constant`, `active tok`, `total tok`).
- **Health & Token Pie Chart** — Switch between entry health (`Clean`, `Warn`, `Error`) and active token breakdown (`Constant`, `Location`, `NPC`, pink `NSFW`, `Other`).
- **1-Click Tools** *(all undo-protected)*:
  - **Whole Words** — Enables *Match Whole Words* & disables *Case Sensitive* across all entries.
  - **Dupes** — Strips duplicate keywords inside entries.
  - **Plain** — Converts `/regex/` keys into plain words.
  - **Regex** — Compresses word variants into clean `/\b...\b/i` patterns.
  - **NSFW Gate** *(pink)* — Applies `Selective: ON` + explicit Secondary Keys + anti-leak/loop flags.
  - **JAI Ready** — Optimizes all entries for Janitor AI.
  - **Copy JSON / Copy JAI `[]`** — Copy ST/Lumiverse JSON or JAI array format directly.
- **Live Simulator** — Preview which entries fire before using them in RP:
  - Test **Latest User Message (Depth 1)** + **Previous Bot Reply (Depth 2+)** to catch *bot echo loops*.
  - Supports **Turn #** (Delay / Min Msgs), **Recursive Scan** (with *Recursion Blowout* warnings), **Selective Logic** (`AND ANY`, `NOT ALL`, `NOT ANY`, `AND ALL`), and **Inclusion Groups**.
- **Entries Editor (`Simple` / `Pro`)**:
  - **`Simple` Mode**: compact flat form for quick edits. Saving in Simple mode **preserves** hidden Pro fields.
  - **`Pro` Mode**: grouped *Identity & Content* + 6 collapsible sub-accordions with live summaries (`Injection`, `Activation`, `Group`, `Timing`, `Recursion`, `Metadata`).
  - **Fullscreen Expand (`⤢`)**: spacious content modal with live token/char count and quick-insert chips (`{{char}}`, `{{user}}`, XML tags, bullets).
  - **Drag Handle (`⋮⋮`)**: touch- and mouse-friendly Pointer Events reordering with drop-line indicator & auto-scroll.
  - **Inline `ON/OFF` Switch**: disabled entries turn **grayscale with dashed borders and strikethrough titles** and are excluded from collisions & simulation.
  - **Select Mode & Bulk Actions**: checkboxes stay hidden until you tap `☐ Select`, opening bulk *Group*, *Order*, *Depth*, *ON/OFF*, and *Delete*.
  - **Search, Filters & Collapse**: search title, keys, group, or content; filter by `All`, `Issues`, `NSFW`, `Clean`, `OFF`; one-tap `▴ Collapse`.
  - **Smart Fixes & Suggested Keywords**: flags overly broad words (`room`, `bed`, `eyes`, etc.) with 1-click remove, replace-from-content, or gate-with-Secondary suggestions.

#### 4. `Regex` Tab (Smart Regex Lab)
- **Smart Builder**: type comma-separated variations (e.g. `Rayshift, rayshifting`), toggle quick suffixes (`+s`, `+es`, `+ed`, `+ing`, `+er`, `y→ies`), smart options (`Stem Compress`, `\b`, `/i`, `Auto Accents`), and optional negative lookahead blockers.
- **Live Tester**: highlight regex matches directly on sample RP text.
- **Patterns Library**: 6 copy/try examples (Whole Word, Endings, Accents, Synonyms, Hyphen/Space, NSFW Lookahead).

#### 5. `Guide` Tab (Tutorial & Injection Reference)
- **Visual Cheat-Sheet** — Prompt injection flow diagram (tap to zoom).
- **01 · 6 Entry Blueprints** — Copy-ready templates, settings, and pitfalls for *World, Location, NPC, NSFW, Secret, Random Event*.
- **02 · Before vs. After** — Trimming bloated prose into lean entries (+ balanced note on clean prose).
- **03 · Token Caps & 4 Keyword Tiers** — Recommended caps and keyword safety tiers.
- **04 · Injection Guide** — Mobile-friendly breakdown of **Position** (*Before/After Char, EM, AN, @ Depth, Outlet*), **Depth** (comparing **ST/Lumi `@ Depth`** vs. **JAI `Message Depth`** and why each number fits), **Role** (`System`, `User`, `Assistant`), and **Order**.
- **05 · Troubleshooter** — Quick fixes for dead triggers, misfires, looping, NSFW leaks, and token bloat.

#### 6. `Engines` Tab (Platform Setup)
- Visual cheat-sheets (tap to zoom), recommended settings, entry recipes, and export/import flows for **SillyTavern**, **Lumiverse**, and **Janitor AI**.
- **Quick Convert** — Step-by-step instructions to convert files across platforms.

---

### Usage / Self-Hosting
1. Download or clone this repository.
2. **Locally:** open `index.html` directly in any modern browser — no build step required.
3. **GitHub Pages:** enable under *Settings → Pages → Deploy from a branch* (`main` / root).

</details>

---

<p align="center">
  Made with ☕ by <a href="https://github.com/rottenpalate">@rottenpalate</a>
</p>
