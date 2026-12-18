# ai_skill_kangoprek

Koleksi **Global Skills** universal (AppSec, Pencegahan Bug Logika, Audit CVE, dan Cyber Hardening) beserta **Panduan Konfigurasi Maksimal OMP (`oh-my-pi`)** untuk developer di macOS, Linux, dan Windows.

Seluruh skill di repo ini dirancang **lintas bahasa & framework** (PHP/Laravel, JavaScript/TypeScript, Python, Go, Rust, API, maupun sistem lisensi/desktop) dan otomatis dipanggil oleh agen saat relevan.

---

## Daftar Skill di Repo Ini

| Skill | Slash Command | Fungsi Utama |
|---|---|---|
| [`appsec-endpoint-assessment`](skills/appsec-endpoint-assessment/SKILL.md) | `/skill:appsec-endpoint-assessment` | Audit keamanan aplikasi, endpoint API, dan alur autentikasi (OWASP Top 10 & ASVS: BOLA/IDOR, mass assignment, OAuth PKCE/JWT, SQL/XSS/SSRF/CSV injection, rate limit, secret hygiene). |
| [`logic-bug-guard`](skills/logic-bug-guard/SKILL.md) | `/skill:logic-bug-guard` | Pencegahan bug logika bisnis: *race condition* (TOCTOU, transaksi + row/CAS lock), idempotency & anti-replay, state machine, aritmetika uang non-float, boundary timezone/tanggal, dan verifikasi `lsp references`. |
| [`cve-dependency-shield`](skills/cve-dependency-shield/SKILL.md) | `/skill:cve-dependency-shield` | Audit CVE dependensi & *supply-chain* (`composer audit`, `npm/pnpm audit`, `pip-audit`, `cargo audit`, `govulncheck` + `security_scan`), analisis keterjangkauan (*reachability*) di kode, dan upgrade aman tanpa regresi. |
| [`cyber-hardening-gate`](skills/cyber-hardening-gate/SKILL.md) | `/skill:cyber-hardening-gate` | Hardening siber & gerbang pra-rilis: kebersihan secret/CSPRNG, keamanan reverse-proxy/Nginx/dotfiles/container, tanda tangan kriptografi sisi server, dan verifikasi akhir + tes negatif. |

---

## Cara Pasang Cepat

### 1. Clone Repo
```bash
git clone https://github.com/devlhi/ai_skill_kangoprek.git ~/ai_skill_kangoprek
```

### 2. Aktifkan Skill Secara Global di OMP (Pilih Salah Satu)

**Cara A — Kaitkan langsung ke folder repo (mudah di-update lewat `git pull`):**

Tambahkan ke `~/.omp/agent/config.yml`:
```yaml
skills:
  customDirectories:
    - ~/ai_skill_kangoprek/skills
```

**Cara B — Salin ke folder skill global OMP:**
```bash
# macOS / Linux / Git Bash (Windows)
mkdir -p ~/.omp/agent/skills
cp -R ~/ai_skill_kangoprek/skills/* ~/.omp/agent/skills/
```

Verifikasi skill sudah terbaca:
```bash
omp skill list
```

### 3. Terapkan Setting Maksimal OMP (+ Integrasi 9router)
- Pengguna **9router**: ikuti panduan langkah demi langkah di **[`PANDUAN-9ROUTER-OMP.md`](PANDUAN-9ROUTER-OMP.md)** dan template [`config/models.9router.example.yml`](config/models.9router.example.yml).
- Template setting global OMP: [`config/config.example.yml`](config/config.example.yml).
- Panduan lengkap seluruh fitur, binary LSP, Browser Relay, `/vibe`, dan Agent Hub: **[`PANDUAN-OMP-MAKSIMAL.md`](PANDUAN-OMP-MAKSIMAL.md)**.

---

## Struktur Repo

```text
ai_skill_kangoprek/
├── README.md                        # Ringkasan & instalasi cepat
├── PANDUAN-OMP-MAKSIMAL.md          # Panduan lengkap setup & workflow OMP untuk developer
├── PANDUAN-9ROUTER-OMP.md           # Panduan khusus koneksi 9router + Combo + Vision di OMP
├── config/
│   ├── config.example.yml           # Template ~/.omp/agent/config.yml beserta penjelasan
│   └── models.9router.example.yml   # Template ~/.omp/agent/models.yml khusus 9router (placeholder aman)
└── skills/
    ├── appsec-endpoint-assessment/SKILL.md
    ├── cve-dependency-shield/SKILL.md
    ├── cyber-hardening-gate/SKILL.md
    └── logic-bug-guard/SKILL.md
```
