# SPRINT_HANDOFF.md
## SaingLy — Log Kontinuitas Sesi AI Agent

> **Cara Pakai Dokumen Ini**
> Dibaca PERTAMA di awal setiap sesi baru (setelah AGENT_INSTRUCTIONS.md).
> Ditulis TERAKHIR di akhir setiap sesi sebelum percakapan ditutup.
> Entry terbaru selalu di PALING ATAS.
> Simpan minimal 5 entry terakhir. Entry lebih lama bisa diarsipkan.

---

## ═══ STATUS PROYEK SAAT INI ═══

```
Dibaca agent di awal sesi: mulai dari blok ini, baca ke bawah.
```

### 🗓️ Update Terakhir
```
Tanggal     : [belum ada sesi]
Sprint Aktif: Sprint 0 — Foundation
```

### 📊 Progress Sprint Keseluruhan

| Sprint | Nama | Status | Selesai |
|---|---|---|---|
| Sprint 0 | Foundation — Koneksi dasar | ⬜ Belum Mulai | 0% |
| Sprint 1 | Google Sheets CMS | ⬜ Belum Mulai | 0% |
| Sprint 2 | Phaser Arena & Movement | ⬜ Belum Mulai | 0% |
| Sprint 3 | Game State Machine | ⬜ Belum Mulai | 0% |
| Sprint 4 | HP System & Ghost Mode | ⬜ Belum Mulai | 0% |
| Sprint 5 | Pressure Round & Balancing | ⬜ Belum Mulai | 0% |
| Sprint 6 | Post-Game & Analytics | ⬜ Belum Mulai | 0% |
| Sprint 7 | UI Polish & Accessibility | ⬜ Belum Mulai | 0% |
| Sprint 8 | Load Testing & Deploy | ⬜ Belum Mulai | 0% |

```
Legend:
  ⬜ Belum Mulai    🟡 Dalam Progress    ✅ Selesai    🔴 Blocked
```

---

### 🎯 Task Aktif (Yang Harus Dikerjakan Sekarang)

```
Belum ada task aktif.
Mulai dari Sprint 0, Task S0.1:
  Setup monorepo: buat folder /server, /client-host, /client-player
  dengan package.json masing-masing.

Lihat detail task di SAINGLY_MASTER_DOCUMENT.md → Bagian 13 → Sprint 0.
```

### ⚠️ Blocker Aktif

```
Tidak ada blocker. Proyek baru dimulai.

Sebelum Sprint 0 bisa berjalan, pastikan pemilik proyek sudah:
  [ ] Membuat akun Railway.app dan link ke GitHub repo
  [ ] Membuat akun Vercel dan link ke GitHub repo
  [ ] Membuat akun Supabase (free tier)
  [ ] Membuat GitHub repository untuk proyek ini
```

### 🐛 Bug Terbuka (Belum Selesai)

```
Tidak ada bug terbuka. Proyek baru dimulai.
```

### 💡 Keputusan Tertunda (Perlu Dijawab Pemilik Proyek)

```
Tidak ada keputusan tertunda.
```

---

## ═══ LOG SESI ═══

```
Entry sesi ditulis di bawah ini, terbaru di atas.
Salin template dari bagian "TEMPLATE ENTRY" di bawah halaman ini.
```

---

<!-- ================================================================
     ENTRY SESI DITULIS DI SINI — TERBARU DI ATAS
     ================================================================ -->

*(Belum ada sesi yang tercatat. Entry pertama akan muncul di sini.)*

---

## ═══ KONTEKS PERMANEN ═══

```
Bagian ini TIDAK DIUBAH kecuali ada perubahan fundamental pada proyek.
Berisi informasi yang selalu relevan di setiap sesi.
```

### 🔑 Akses & Kredensial (Lokasi, Bukan Nilainya)

```
JANGAN tulis credential asli di sini. Tulis di mana credential disimpan.

Railway.app    → environment variable di Railway dashboard
Supabase       → environment variable di Railway + Vercel dashboard
Vercel         → environment variable di Vercel dashboard

File .env lokal:
  /server/.env          → SUPABASE_URL, SUPABASE_ANON_KEY, CORS_ORIGINS
  /client-host/.env     → VITE_SERVER_URL, VITE_APP_TITLE
  /client-player/.env   → VITE_SERVER_URL, VITE_JOIN_URL

File .env tidak pernah di-commit. Ada di .gitignore.
```

### 🔗 URL Penting

```
Repository GitHub   : [isi setelah repo dibuat]
Railway App (server): [isi setelah deploy pertama]
Vercel Host Display : [isi setelah deploy pertama]
Vercel Player       : [isi setelah deploy pertama]
Supabase Dashboard  : [isi setelah project dibuat]
Google Sheets Template: [isi setelah template dibuat]

Development:
  Server              : http://localhost:3001
  Client-Host         : http://localhost:5173
  Client-Player       : http://localhost:5174
```

### 📦 Versi Library yang Digunakan

```
Diisi saat pertama kali install. Jangan upgrade tanpa alasan.
Update di sini setiap kali ada perubahan versi.

Node.js         : [isi saat setup]
TypeScript      : [isi saat setup]
React           : [isi saat setup]
Phaser          : [isi saat setup]
Socket.io       : [isi saat setup]
nipple.js       : [isi saat setup]
Zod             : [isi saat setup]
Tailwind CSS    : [isi saat setup]
Framer Motion   : [isi saat setup]
PapaParse       : [isi saat setup]
qrcode.js       : [isi saat setup]
Supabase JS     : [isi saat setup]
```

### 🧱 Keputusan Arsitektur yang Sudah Dikunci

```
Ini adalah ringkasan ADR.md untuk lookup cepat.
Detail lengkap ada di ADR.md.

ADR-001: Server di Railway.app, bukan laptop guru
ADR-002: Tidak menggunakan Playroom Kit — gunakan Socket.io sendiri
ADR-003: Phaser di client-host saja. client-player React murni.
ADR-004: Google Sheets sebagai CMS soal
ADR-005: Monorepo: satu repository, tiga package
ADR-006: Shared types sebagai sumber kebenaran tunggal
ADR-007: Server-authoritative untuk semua logika game
ADR-008: Posisi disinkronisasi 20 Hz, bukan 60 Hz
ADR-009: Zod untuk validasi semua input eksternal
ADR-010: In-memory state untuk game rooms
ADR-011: Supabase hanya untuk analytics, bukan game state
ADR-012: Pressure Round, bukan Sudden Death
ADR-013: Tap Mode sebagai alternatif joystick
ADR-014: Game config terpusat, tidak ada magic numbers
ADR-015: React sebagai shell, Phaser sebagai isolated canvas
ADR-016: EventEmitter sebagai bridge Phaser ↔ React
ADR-017: NPC Decoy sebagai anti-cheat visual
ADR-018: Zona menggunakan warna + simbol, bukan warna saja
ADR-019: Grace period 200ms setelah lockdown
ADR-020: Second Chance mechanic sebagai learning tool

[Tambah ADR baru di sini saat ditambahkan ke ADR.md]
```

### 🚫 Hal yang Sudah Dicoba dan Tidak Berhasil

```
Berbeda dari ERROR_PLAYBOOK (yang berisi bug + solusi),
bagian ini berisi pendekatan teknis yang sudah di-eksplor
dan terbukti tidak cocok untuk SaingLy.

[Belum ada. Isi seiring progress development.]

Contoh format:
  - React state sebagai bridge ke Phaser: TIDAK COCOK
    Menyebabkan re-render yang mengganggu game loop 60fps.
    Solusi: EventEmitter sebagai decoupling layer.
```

---

## ═══ TEMPLATE ENTRY ═══

```
Salin blok di bawah ini ke bagian LOG SESI setiap akhir sesi.\r\n```\r\n\r\n<!-- SALIN MULAI DARI SINI -->

## 📅 SESI: [DD/MM/YYYY] — [HH:MM] s/d [HH:MM]

**Sprint [N] — [Nama Sprint]**

### ✅ Yang Diselesaikan
- [ ] [Task spesifik yang selesai]
- [ ] [Task berikutnya]

### 📁 File yang Dibuat / Diubah
| File | Status | Perubahan |
|---|---|---|
| `path/ke/file.ts` | 🆕 BARU | [deskripsi] |
| `path/ke/file2.ts` | ✏️ DIUBAH | [deskripsi] |

### 🧠 Keputusan Teknis
- [Keputusan] → [Alasan] → Masuk ADR? [Ya/Tidak]

### 🐛 Bug
| Deskripsi | Status | Lokasi |
|---|---|---|
| [bug] | ✅/🔴/⏸️ | `file.ts` |

### ➡️ Selanjutnya
1. **P1 (wajib):** [task]
2. **P2 (jika P1 selesai):** [task]

### ❓ Pertanyaan untuk Pemilik Proyek
- [ ] [Pertanyaan] — Dibutuhkan sebelum: [kapan]
- Tulis "Tidak ada" jika memang tidak ada.

### 📝 Catatan Teknis
- [Hal yang HARUS diingat agent di sesi berikutnya]

<!-- SALIN SAMPAI SINI -->
```

---

## ═══ ARSIP SESI LAMA ═══

```
Sesi yang lebih dari 10 entry ke belakang bisa dipindahkan ke sini
dalam format ringkas untuk menjaga dokumen tetap mudah dibaca.
```

*(Belum ada arsip.)*

---

```
══════════════════════════════════════════════════════════════════
  ATURAN DOKUMEN INI

  1. Entry terbaru selalu di ATAS, di bawah blok STATUS PROYEK
  2. Bagian STATUS PROYEK SAAT INI selalu mencerminkan kondisi
     terkini — update setiap akhir sesi
  3. Jangan hapus entry lama — pindahkan ke ARSIP jika terlalu panjang
  4. Jika sesi tidak menghasilkan progress: tetap tulis entry
     dan jelaskan mengapa (blocker, diskusi, eksplorasi)
  5. Kejujuran lebih penting dari kesan bagus

  Dokumen yang tidak di-maintain adalah dokumen yang berbahaya.
  Lebih baik kosong daripada salah.
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  SPRINT_HANDOFF.md v1.0
```