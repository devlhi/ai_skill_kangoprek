# Panduan Memaksimalkan Kemampuan OMP untuk Developer

Secara bawaan (*factory default*), `omp` sudah menyalakan tool coding inti (`read`, `edit`, `bash`, `grep`, `glob`, `eval`, `lsp.enabled`, `/plan`, `/vibe`, `/commit`, auto-compaction). Namun beberapa fitur paling kuat masih berstatus **`false` / `off`** atau membutuhkan binary pendukung di OS agar benar-benar bekerja.

Dokumen ini merangkum seluruh konfigurasi global, binary eksternal, dan pola kerja terbaik agar `omp` berjalan pada kemampuan penuh di semua proyek.

---

## 1. Pengaturan Global Wajib (`~/.omp/agent/config.yml`)

Semua pengaturan di `~/.omp/agent/config.yml` bersifat **global** (otomatis berlaku untuk seluruh proyek dan seluruh git worktree di mesin Anda). Lihat contoh lengkapnya di [`config/config.example.yml`](config/config.example.yml).

### A. Second-Model Review Otomatis (`advisor`)
Menugaskan model kedua (misal model berbeda keluarga/provider) untuk me-review hasil kerja agen utama dan menangkap bug logika, asumsi keliru, atau klaim yang belum diverifikasi:
```yaml
advisor:
  enabled: true
  reviewMode: agent-end
```
- **`agent-end`** jauh lebih efisien dibanding `turn`: advisor hanya mengaudit saat agen utama hendak menyelesaikan jawaban, bukan memotong di setiap langkah baca file.
- Pastikan `modelRoles.advisor` diisi di `/model` atau `config.yml`.

### B. Memori Jangka Panjang Lintas Sesi (`mnemopi` + `autolearn`)
Secara default `memory.backend` bernilai `"off"`, sehingga sesi baru atau worktree baru tidak tahu konteks keputusan dari sesi sebelumnya.
```yaml
memory:
  backend: mnemopi
mnemopi:
  scoping: per-project-tagged
  embeddingVariant: multilingual
autolearn:
  enabled: true
```
- **`per-project-tagged`**: catatan proyek tetap terisolasi per proyek, sementara pelajaran umum (`scope: global`) bisa diakses dari semua proyek.
- **`multilingual`**: mendukung pencarian memori semantik dalam Bahasa Indonesia maupun Bahasa Inggris.
- **`autolearn.enabled: true`**: membuka tool `learn` dan `manage_skill` agar prosedur yang berhasil dapat dikodifikasi menjadi skill permanen (`~/.omp/agent/managed-skills/`).
- Gunakan `/memory view` atau `/memory diagnose` untuk memeriksa status memori.

### C. Pembagian `modelRoles` yang Tepat (Perhatian Khusus `judge` & `vision`)
*(Jika Anda memakai AI gateway **9router**, lihat panduan khusus `models.yml` & Combo di [`PANDUAN-9ROUTER-OMP.md`](PANDUAN-9ROUTER-OMP.md)).*

Atur lewat `/model` (tab Roles) atau di `config.yml`:
- **`default` / `slow` / `task`**: model terkuat Anda (`:max` atau `:xhigh`) untuk eksekusi kode dan subagent utama.
- **`plan` & `advisor`**: sebaiknya model kuat kedua sebagai *second opinion* arsitektur & code review.
- **`smol`**: dipakai oleh subagent `scout` (pencari kode), `sonic`, dan worker `/vibe` tier `fast`. Set ke `:max` bila mengutamakan akurasi penuh, atau `:low` / model Flash/Haiku bila mengutamakan kecepatan & hemat kuota.
- **`judge` (PENTING — JANGAN `:max`)**: dipakai oleh pengecek internal cepat (`find`, `ttsr.judge`, `browser act`) yang punya batas waktu **`judgment.attemptTimeoutMs: 3000` (3 detik)**. Selalu gunakan `:low` atau model *native decisions/fast* agar tidak *timeout*.
- **`vision`**: pastikan diarahkan ke model yang memiliki kapabilitas **`images: yes`** (cek lewat `omp models`), supaya screenshot yang di-paste ke chat dapat dianalisis langsung.

### D. Kualitas Kode, Keamanan & Sesi Panjang
```yaml
bash:
  gitGuard: true          # Menolak git reset --hard / git stash yang bisa menghapus kerjaan di checkout utama
lsp:
  diagnosticsOnEdit: true # Default OMP hanya cek LSP saat write file baru; aktifkan ini agar tiap edit langsung dicek
astGrep:
  enabled: true           # Buka tool ast_grep untuk pencarian pola kode berbasis struktur sintaks (AST)
security:
  enabled: true           # Buka tool security_scan dan namespace security:// untuk audit keamanan terstruktur
checkpoint:
  enabled: true           # Buka tool checkpoint & rewind untuk memutar balik konteks saat eksplorasi panjang
task:
  isolation:
    enabled: true         # Izinkan subagent paralel mengedit kode di worktree terisolasi lalu menggabungkan patch
```

### E. Integrasi Browser Asli, Desktop & GitHub
```yaml
browser:
  relay: true             # Mengemudikan tab Google Chrome asli Anda (sudah login), bukan sekadar browser kosong
computer:
  enabled: true           # Mengontrol aplikasi desktop GUI lewat Accessibility Tree & screenshot
github:
  enabled: true           # Mengaktifkan tool github + URL internal pr://<N> dan issue://<N>
```

---

## 2. Binary & Ekstensi Pendukung di OS

Fitur `lsp.enabled: true`, `browser.relay: true`, dan `github.enabled: true` tidak akan maksimal jika binary pendukungnya belum ada di `PATH`:

### A. Language Server (LSP)
Tanpa binary LSP, agen hanya mengandalkan pencarian teks (`grep`) dan tidak bisa melakukan *go-to-definition*, *find all references*, *rename symbol*, maupun deteksi error tipe otomatis seusai `edit`.

Pasang sesuai bahasa yang Anda gunakan:
```bash
# PHP (Laravel, WordPress, dll.) & JavaScript / TypeScript
npm install -g intelephense typescript typescript-language-server

# Python (opsional)
npm install -g pyright

# Go (opsional)
go install golang.org/x/tools/gopls@latest

# Rust (opsional)
rustup component add rust-analyzer
```
Setelah instalasi, jalankan `lsp reload --file "*"` (atau buka sesi `omp` baru).

### B. Ekstensi Chrome untuk Browser Relay
Jalankan satu kali di terminal:
```bash
omp browser-relay install
```
Perintah ini memasang ekstensi relay dan *native host* ke Google Chrome sehingga agen dapat menguji UI web langsung pada sesi browser Anda.

### C. GitHub CLI (`gh`)
Tool `github` hanya muncul bila binary `gh` ditemukan di `PATH`:
- **macOS**: `brew install gh && gh auth login`
- **Windows**: `winget install --id GitHub.cli` (pastikan masuk `PATH` terminal), lalu `gh auth login`
- **Ubuntu/Debian**: `sudo apt install gh && gh auth login`

### D. Izin Khusus macOS untuk `computer.enabled: true`
Di macOS, buka **System Settings → Privacy & Security** lalu berikan izin **Accessibility** dan **Screen Recording** untuk aplikasi terminal yang menjalankan `omp` (mis. Ghostty, iTerm2, Warp, Terminal, atau Orca). Di Windows (`win32`), izin ini aktif otomatis.

---

## 3. Memaksimalkan Level Proyek (Per-Repo)

Selain setting global, tambahkan 2 hal ini di setiap repositori proyek Anda:

1. **Pasang Static Type Analyzer & Script `check` Cepat**
   Agen bekerja jauh lebih akurat bila repo punya satu perintah verifikasi statis yang selesai dalam hitungan detik:
   - **PHP / Laravel**: pasang `larastan/larastan` (`phpstan.neon` level 5+ dengan `phpstan-baseline.neon` untuk proyek lama) dan sediakan script `composer check`.
   - **TypeScript / Node**: sediakan script `npm run typecheck` (`tsc --noEmit`).
   - **Python**: sediakan `pyright` / `ruff check`.
2. **Tulis Aturan Inti Proyek di `CLAUDE.md` / `AGENTS.md`**
   Cantumkan arsitektur singkat, larangan keras (mis. aturan migrasi, larangan commit secret, penggunaan queue), dan perintah tes standar proyek agar agen tidak pernah menebak-nebak konvensi tim.

---

## 4. Workflow Harian & Kontrol Multi-Worker

### Kapan Pakai Mode Biasa vs `/plan` vs `orchestrate` vs `/vibe`
- **Mode biasa**: untuk bugfix, tanya-jawab kode, atau fitur 1 fokus.
- **`/plan`** (`Alt+Shift+P`): masuk mode *read-only* dengan model `plan` untuk merancang arsitektur sebelum menyentuh kode.
- **Kata kunci `orchestrate` / `ultrathink` / `chillax`**:
  - Selipkan `ultrathink` di prompt untuk memaksa kedalaman reasoning maksimal.
  - Selipkan `orchestrate` untuk meminta agen memecah tugas menjadi beberapa subagent paralel di satu turn.
  - Selipkan `chillax` untuk tugas mekanis ringan.
- **Mode `/vibe`**: mengubah sesi utama menjadi **Director (mandor)** yang tidak mengedit file sendiri, melainkan mengelola beberapa **worker subagent persisten** (`fast` → `sonic`/`@smol`, `good` → `task`/`@task`) untuk mengerjakan beberapa jalur fitur besar secara paralel. Ketik `/vibe` lagi untuk keluar dan menghentikan seluruh worker di scope tersebut.

### Mengontrol Subagent / Worker Lewat Agent Hub (`Alt+A`)
Saat beberapa subagent atau worker `/vibe` berjalan:
1. Tekan **`Alt+A`** (atau `Ctrl+S`) untuk membuka **Agent Hub**.
2. Gunakan **`↑` / `↓`** untuk memilih worker tertentu.
3. Tekan **`x`** untuk **menghentikan satu worker spesifik** tanpa mengganggu worker lain (tekan **`r`** bila ingin menghidupkannya kembali).
4. Tekan **`Enter`** untuk masuk langsung ke ruang chat worker tersebut:
   - Kirim pesan untuk menyetir (*steer*) arah kerjanya secara langsung.
   - Tekan **`Alt+P`** (atau `/switch`) untuk mengganti model/thinking level khusus worker itu saja.
   - Tekan **`Esc`** (saat kotak input kosong) untuk kembali ke sesi utama.

### Commit Selektif (`/commit`)
Saat beberapa agen atau Anda sendiri mengedit repo yang sama bersamaan, gunakan **`/commit`** — fitur ini hanya meng-commit baris yang ditulis oleh agen sesi tersebut beserta subagent-nya, tanpa membawa perubahan lain yang belum siap.

---

## 5. Cara Kerja Global Skills di Repo Ini

Selama `skillful: true` (aktif secara default di `omp`), setiap skill yang terpasang otomatis dibaca metadata-nya oleh agen:
- **Otomatis**: begitu Anda meminta audit keamanan, review bug logika, cek CVE, atau persiapan rilis produksi, agen otomatis memuat `skill://<nama>` yang cocok sebelum bertindak.
- **Manual**: panggil eksplisit kapan saja lewat `/skill:appsec-endpoint-assessment`, `/skill:logic-bug-guard`, `/skill:cve-dependency-shield`, atau `/skill:cyber-hardening-gate`.
