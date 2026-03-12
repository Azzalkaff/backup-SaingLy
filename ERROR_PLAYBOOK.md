# ERROR_PLAYBOOK.md
## SaingLy — Katalog Bug & Solusi

> **Cara Pakai Dokumen Ini**
> Ketika menemukan error: cek di sini dulu sebelum debug dari nol.
> Ketika menyelesaikan error: tambahkan entry baru agar tidak ada bug
> yang menghabiskan waktu dua kali.

---

```
UNTUK AI AGENT

Sebelum mulai debugging:
  1. Baca error message lengkap (termasuk stack trace)
  2. Cari di dokumen ini — apakah error ini pernah terjadi?
  3. Jika ya: ikuti solusi yang sudah ada
  4. Jika tidak: debug, temukan solusi, LALU tambahkan entry baru

Format pencarian cepat: gunakan Ctrl+F dengan kata kunci error message.
```

---

## Daftar Error

| ID | Kategori | Judul Singkat | Status |
|---|---|---|---|
| — | — | Belum ada entry | — |

```
Status legend:
  ✅ Solved     → Solusi sudah ada dan terbukti berhasil
  ⚠️ Workaround → Ada cara mengatasi tapi belum fix proper
  🔄 Recurring  → Error ini muncul berulang kali, perlu solusi permanen
```

---

<!-- ================================================================
     ENTRY ERROR DITULIS DI BAWAH INI — TERBARU DI ATAS
     ================================================================ -->

*(Belum ada error yang tercatat. Entry pertama akan muncul di sini.)*

---

## Template Entry Baru

```
Salin template ini setiap kali menambahkan error baru.
Tambahkan ke tabel di atas dan tulis detail di bawah.
```

---

### ERR-XXX: [Judul Error Singkat]

```
Kategori : [Server / Client-Host / Client-Player / Build / Deploy / Database]
Pertama ditemukan : [tanggal] — Sprint [N]
Status   : ✅ Solved / ⚠️ Workaround / 🔄 Recurring
```

**Error Message:**
```
[Paste error message / stack trace lengkap di sini]
```

**Konteks:**
```
Kapan terjadi: [Saat apa error ini muncul — startup, runtime, build, dll]
File terkait : [file yang menyebabkan error]
Kondisi      : [Langkah untuk mereproduksi error]
```

**Akar Masalah:**
```
[Jelaskan MENGAPA error ini terjadi, bukan hanya APA errornya]
```

**Solusi:**
```
[Langkah-langkah spesifik untuk memperbaiki]
[Sertakan perubahan kode jika relevan]
```

**Pencegahan:**
```
[Bagaimana mencegah error ini muncul lagi di masa depan]
[Contoh: tambah validasi, ubah config, buat test, dll]
```

---

## Kategori Error yang Sering Terjadi

```
Panduan untuk mengisi kategori saat menambah entry baru:

Server:
  - Socket.io connection errors
  - Node.js crashes / unhandled rejections
  - Game state corruption
  - Supabase query failures

Client-Host:
  - Phaser lifecycle issues (double-mount, memory leak)
  - React + Phaser integration conflicts
  - Canvas rendering errors

Client-Player:
  - nipple.js joystick issues
  - Touch event problems on specific devices
  - PWA service worker conflicts

Build:
  - TypeScript compilation errors
  - Vite build failures
  - Module resolution issues

Deploy:
  - Railway.app deployment failures
  - Vercel build errors
  - Environment variable missing

Database:
  - Supabase connection timeouts
  - Migration errors
  - RLS (Row Level Security) blocks
```

---

```
══════════════════════════════════════════════════════════════════
  ATURAN DOKUMEN INI

  1. Setiap error yang memakan waktu >10 menit untuk di-debug
     WAJIB ditambahkan ke sini
  2. Error message harus di-copy verbatim (jangan diringkas)
  3. Solusi harus spesifik dan reproducible
  4. Jika solusi adalah workaround: tandai dengan jelas
  5. Entry lama tidak dihapus — hanya di-update statusnya

  Bug yang sama tidak boleh menghabiskan waktu dua kali.
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  ERROR_PLAYBOOK.md v1.0
```
