# Panduan Setup 9router di Oh My Pi (OMP)

Panduan ini menjelaskan cara menghubungkan **9router** sebagai AI gateway utama di **Oh My Pi (`omp`)**, lengkap dengan auto-discovery model/Combo, pembagian `modelRoles`, fallback otomatis, dan dukungan paste gambar (*vision*).

> **Keamanan:** Seluruh URL dan API key pada panduan ini adalah **contoh placeholder**. Jangan pernah meng-commit `~/.omp/agent/models.yml` yang berisi domain internal atau `sk-...` asli Anda ke Git.

---

## 1. Ambil Konfigurasi dari Dashboard 9router

1. Buka dashboard **9router** Anda.
2. Buat minimal **2 Combo** (opsional namun sangat disarankan):
   - **`combo-utama`** — untuk eksekusi koding harian (`default`, `task`, `slow`, `smol`).
   - **`combo-reviewer`** — untuk perencanaan arsitektur (`/plan`), *second-model review* (`advisor`), dan cadangan saat *rate-limit* (`fallbackChains`).
3. Masuk ke menu **CLI Tools → Oh My Pi**, lalu salin konfigurasi YAML yang ditampilkan (atau buat API Key khusus untuk OMP).

---

## 2. Simpan ke `~/.omp/agent/models.yml`

Buat atau buka file `~/.omp/agent/models.yml` (di macOS, Linux, maupun Windows `C:\Users\<User>\.omp\agent\models.yml`), lalu isi dengan struktur berikut:

```yaml
providers:
  9router:
    baseUrl: https://9router.contoh-domain.com/v1   # atau http://127.0.0.1:20128/v1 bila lokal
    apiKey: sk-contoh-apikey-9router-anda           # atau isi NINEROUTER_API_KEY (nama env var)
    api: openai-completions
    authHeader: true
    disableStrictTools: true
    discovery:
      type: proxy
```

### Fungsi Tiap Pengaturan Penting
| Key | Kenapa Diperlukan di 9router |
|---|---|
| `api: openai-completions` | Menggunakan jalur standar `/v1/chat/completions` milik 9router. |
| `authHeader: true` | Mengirimkan header `Authorization: Bearer <apiKey>`. |
| `disableStrictTools: true` | **Sangat penting:** mencegah error skema tool `strict: true` ketika Combo 9router meneruskan request ke upstream Anthropic/Claude atau Gemini. |
| `discovery.type: proxy` | Meminta OMP membaca daftar model & custom Combo secara otomatis dari endpoint `/v1/models` 9router beserta dukungan *wire* masing-masing model. |

### Tips: Menyimpan API Key Lewat Environment Variable (Lebih Aman)
Daripada menulis `sk-...` mentah di dalam `models.yml`, Anda bisa menuliskan nama environment variable:
```yaml
    apiKey: NINEROUTER_API_KEY
```
Lalu set `export NINEROUTER_API_KEY="sk-..."` di `~/.zshrc` / `~/.bashrc` (macOS/Linux) atau Environment Variables Windows.

### Tips: Mengaktifkan Paste Gambar (Vision) pada Custom Combo 9router
Karena nama Combo custom (seperti `combo-utama`) bukan ID model bawaan pabrik, hasil auto-discovery awalnya menandai `images: no`. Jika model di dalam Combo Anda mendukung gambar (Claude Sonnet/Opus, GPT-4o/5, Gemini), tambahkan `modelOverrides` di bawah `9router:`:

```yaml
providers:
  9router:
    baseUrl: https://9router.contoh-domain.com/v1
    apiKey: sk-contoh-apikey-9router-anda
    api: openai-completions
    authHeader: true
    disableStrictTools: true
    discovery:
      type: proxy
    modelOverrides:
      combo-utama:
        input: [text, image]
      combo-reviewer:
        input: [text, image]
```

---

## 3. Verifikasi Auto-Discovery di Terminal

Jalankan perintah berikut untuk memastikan OMP berhasil menarik seluruh model dan Combo dari 9router:

```bash
omp models
```

Pastikan muncul tabel `9router (...)` yang memuat nama Combo Anda beserta kolom `thinking` (`minimal,low,medium,high,xhigh,max`) dan `images` (`yes` jika sudah di-override atau memakai ID model vision bawaan).

---

## 4. Pasangkan `modelRoles` di `~/.omp/agent/config.yml`

Setelah `9router` terbaca di `omp models`, arahkan seluruh role di `~/.omp/agent/config.yml` ke Combo 9router Anda:

```yaml
modelRoles:
  default: 9router/combo-utama:max
  slow: 9router/combo-utama:max
  task: 9router/combo-utama:max
  smol: 9router/combo-utama:max       # Gunakan :low bila ingin subagent pencari file (scout) lebih cepat/hemat
  commit: 9router/combo-utama:max
  memory: 9router/combo-utama:max
  vision: 9router/combo-utama:max     # Pastikan model ini berstatus images: yes di `omp models`
  plan: 9router/combo-reviewer:max
  advisor: 9router/combo-reviewer:max
  widget: 9router/combo-reviewer:xhigh
  judge: 9router/combo-utama:low      # WAJIB :low agar tidak kena timeout judgment 3 detik!

retry:
  fallbackChains:
    default:
      - 9router/combo-reviewer
```

### Catatan Penting Pemilihan Thinking Suffix (`:max` vs `:low`)
1. **Jangan set `judge` ke `:max`!**  
   Role `judge` dipakai oleh classifier cepat internal (`find`, `ttsr.judge`, `browser act`) dengan batas waktu **3 detik** (`judgment.attemptTimeoutMs: 3000`). Menyetel `judge` ke `:max` akan membuat waktu berpikirnya melewati 3 detik dan menyebabkan *timeout*. Tetap gunakan `:low`.
2. **Mengubah `smol` saat memakai `/vibe`**:  
   Worker `/vibe` tier `fast` (`sonic`) mengambil model dari `modelRoles.smol`. Jika Anda ingin baik tier `fast` maupun `good` berpikir maksimal, biarkan `smol` di `:max`. Perlu diingat: worker lama yang sudah berstatus `parked` di Agent Hub (`Alt+A`) tetap menampilkan label histori saat ia dibuat — perubahan role langsung berlaku pada setiap worker baru berikutnya.

---

## 5. Checklist Sinkronisasi ke Mesin Kedua (Mis. Windows ↔ MacBook)

Saat memindahkan setup OMP + 9router ke laptop/OS lain:
1. Salin `~/.omp/agent/models.yml` (pastikan `baseUrl` dapat diakses dari mesin tersebut).
2. Salin `~/.omp/agent/config.yml` (**hapus baris `shellPath: C:\Program Files\Git\bin\bash.exe`** jika pindah dari Windows ke macOS/Linux).
3. Jalankan `omp models` untuk memastikan koneksi ke 9router sukses.
4. Pasang binary global pendukung (`npm install -g intelephense typescript typescript-language-server` dan `omp browser-relay install`) sesuai [`PANDUAN-OMP-MAKSIMAL.md`](PANDUAN-OMP-MAKSIMAL.md).
