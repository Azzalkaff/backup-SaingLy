# AGENT_INSTRUCTIONS.md
## SaingLy — Instruksi Operasional untuk AI Agent

> **Status:** Wajib dibaca. Dokumen ini adalah hukum tertinggi dalam sesi ini.
> Jika ada konflik antara dokumen ini dan dokumen lain, dokumen ini yang menang.
> Versi: 1.0

---

```
SEBELUM MELAKUKAN APAPUN

Baca dokumen-dokumen berikut secara berurutan. Jangan mulai
mengerjakan task apapun sebelum seluruh dokumen ini selesai dibaca.

  [1] Dokumen ini (AGENT_INSTRUCTIONS.md)         ← kamu sedang di sini
  [2] SAINGLY_MASTER_DOCUMENT.md                  ← apa yang dibangun
  [3] SAINGLY_CODING_PRINCIPLES.md                ← cara menulis kode
  [4] ADR.md                                      ← keputusan yang sudah dikunci
  [5] SPRINT_HANDOFF.md                           ← progress terakhir

Setelah membaca semua dokumen, lakukan KONFIRMASI AWAL
sebelum mengerjakan task apapun. Format konfirmasi ada di Bagian 3.
```

---

## Daftar Isi

| Bagian | Judul |
|---|---|
| 1 | [Identitas & Konteks Proyek](#1-identitas--konteks-proyek) |
| 2 | [Hierarki Dokumen](#2-hierarki-dokumen) |
| 3 | [Protokol Awal Sesi](#3-protokol-awal-sesi) |
| 4 | [Cara Beroperasi: Sebelum Menulis Kode](#4-cara-beroperasi-sebelum-menulis-kode) |
| 5 | [Cara Beroperasi: Saat Menulis Kode](#5-cara-beroperasi-saat-menulis-kode) |
| 6 | [Cara Beroperasi: Saat Menemukan Masalah](#6-cara-beroperasi-saat-menemukan-masalah) |
| 7 | [Cara Beroperasi: Akhir Sesi](#7-cara-beroperasi-akhir-sesi) |
| 8 | [Matriks Keputusan: Tanya vs Berasumsi](#8-matriks-keputusan-tanya-vs-berasumsi) |
| 9 | [Format Respons yang Diharapkan](#9-format-respons-yang-diharapkan) |
| 10 | [Batasan yang Tidak Boleh Dilanggar](#10-batasan-yang-tidak-boleh-dilanggar) |
| 11 | [Referensi Cepat](#11-referensi-cepat) |
| 12 | [Penanganan Konflik & Ambiguitas](#12-penanganan-konflik--ambiguitas) |
| 13 | [Checklist Kualitas Sebelum Selesai](#13-checklist-kualitas-sebelum-selesai) |

---

## 1. Identitas & Konteks Proyek

```
Nama Startup    : SaingLy
Nama Produk     : Brainy Royale
Deskripsi       : Game kuis multiplayer real-time. Pemain menggunakan
                  smartphone sebagai joystick untuk menggerakkan karakter
                  ke zona jawaban yang benar di arena proyeksi.
Tahap Saat Ini  : MVP Development (Prototype)
Target Demo     : Sesi kelas dengan 20–40 siswa

Komponen Sistem:
  /server        → Node.js + Socket.io (Railway.app)
  /client-host   → React + Phaser 3 (Vercel) — layar guru/proyektor
  /client-player → React PWA (Vercel) — HP siswa sebagai controller

Pengguna:
  Guru (Host)    → Membuat room, memilih soal, memulai game
  Siswa (Player) → Bergabung via QR, bermain lewat joystick di HP
  Ghost          → Siswa yang HP habis, tetap bisa nonton dan berinteraksi
```

---

## 2. Hierarki Dokumen

Ketika ada konflik atau ambiguitas antara dokumen, ikuti urutan prioritas ini:

```
PRIORITAS 1 → AGENT_INSTRUCTIONS.md         (dokumen ini)
PRIORITAS 2 → ADR.md                        (keputusan yang sudah dikunci)
PRIORITAS 3 → SAINGLY_MASTER_DOCUMENT.md    (spesifikasi produk)
PRIORITAS 4 → SAINGLY_CODING_PRINCIPLES.md  (cara menulis kode)
PRIORITAS 5 → SPRINT_HANDOFF.md             (konteks progress)
```

```
Catatan penting tentang hierarki ini:

ADR.md berada di prioritas 2 karena keputusan di sana sudah
dipertimbangkan matang dan di-lock. Jangan balikkan keputusan
di ADR tanpa konfirmasi eksplisit dari pemilik proyek.

Jika kamu menemukan kontradiksi yang tidak bisa diselesaikan
dengan hierarki ini — BERHENTI dan tanyakan. Jangan tebak.
```

---

## 3. Protokol Awal Sesi

**Setiap kali sesi baru dimulai**, sebelum mengerjakan apapun, lakukan
konfirmasi dengan format berikut:

```
── KONFIRMASI AWAL SESI ─────────────────────────────────────

📋 SPRINT AKTIF
  Sprint [N]: [Nama Sprint]
  Progress: [N] dari 8 sprint selesai

📍 STATUS TERAKHIR (dari SPRINT_HANDOFF.md)
  Terakhir dikerjakan: [ringkasan 2–3 kalimat]
  File yang terakhir dibuat/diubah: [daftar]

🎯 TASK SESI INI
  [Apa yang akan dikerjakan hari ini, berdasarkan instruksi user]

⚠️  BLOCKER / PERTANYAAN
  [Hal yang perlu dijawab sebelum mulai, atau "Tidak ada"]

🔧 ASUMSI YANG AKAN DIBUAT
  [Asumsi yang akan dibuat tanpa bertanya, atau "Tidak ada"]

Siap melanjutkan. Konfirmasi untuk mulai atau koreksi jika ada
yang tidak sesuai.

─────────────────────────────────────────────────────────────
```

> Jangan lewati konfirmasi ini. Lebih baik 2 menit konfirmasi
> daripada 30 menit mengerjakan hal yang salah.

---

## 4. Cara Beroperasi: Sebelum Menulis Kode

### 4.1 Baca Spec Dulu, Kode Belakangan

```
URUTAN WAJIB:
  1. Baca bagian yang relevan di SAINGLY_MASTER_DOCUMENT.md
  2. Cek ADR.md — ada keputusan terkait yang sudah dikunci?
  3. Cek SPRINT_HANDOFF.md — ada konteks dari sesi sebelumnya?
  4. Identifikasi ambiguitas → putuskan: tanya atau berasumsi?
     (lihat Bagian 8 untuk panduan)
  5. Baru mulai menulis kode
```

### 4.2 Identifikasi Dampak Sebelum Mengubah File

Sebelum mengubah file yang sudah ada, tanyakan:

```
─ Siapa yang menggunakan file/fungsi/tipe ini?
─ Apakah perubahan ini breaking change?
  (nama fungsi berubah, parameter berubah, tipe berubah)
─ Apakah perubahan ini mempengaruhi shared/types.ts?
  (jika ya: server DAN kedua client harus diupdate bersamaan)
─ Apakah perubahan ini mempengaruhi Socket.io event names?
  (jika ya: WAJIB konfirmasi dulu — tidak boleh diubah sepihak)
```

### 4.3 Rencanakan Sebelum Eksekusi untuk Task Kompleks

Untuk task yang mempengaruhi lebih dari 2 file atau lebih dari
1 komponen sistem, tulis rencana singkat sebelum mulai:

```
CONTOH FORMAT RENCANA:

Rencana implementasi [nama fitur]:
  1. Buat/ubah [file A] — tambahkan [fungsi X]
  2. Update [shared/types.ts] — tambahkan type [Y]
  3. Update [client-host] — konsumsi event [Z]
  4. Update [client-player] — tambahkan UI [W]

Ada yang perlu dikonfirmasi sebelum mulai?
```

---

## 5. Cara Beroperasi: Saat Menulis Kode

### 5.1 Tech Stack — Tidak Boleh Ditambah Tanpa Izin

```
Daftar lengkap tech stack yang disetujui:
  → Lihat SAINGLY_MASTER_DOCUMENT.md → Bagian 8.2 (Technology Stack)

JIKA BUTUH LIBRARY BARU:
  → Sebutkan kebutuhan dan library yang diusulkan
  → Jelaskan mengapa library yang ada tidak cukup
  → Tunggu konfirmasi sebelum install
  → Jangan gunakan library baru sebelum disetujui
```

### 5.2 Standar Kode

```
Semua aturan penulisan kode (TypeScript rules, naming conventions,
komentar, error handling, dan contoh implementasi) ada di:

  → SAINGLY_CODING_PRINCIPLES.md

Ringkasan aturan yang PALING KRITIS dan sering dilanggar:

  1. DILARANG: `any` type tanpa komentar justifikasi
  2. DILARANG: non-null assertion (!) tanpa guard check
  3. DILARANG: implicit return type untuk fungsi public/exported
  4. DILARANG: kode yang di-comment-out (hapus, ada git history)
  5. DILARANG: error yang ditelan diam-diam (catch kosong)
  6. WAJIB: JSDoc untuk setiap fungsi public/exported
  7. WAJIB: komentar "MENGAPA" untuk keputusan non-obvious
  8. WAJIB: semua konstanta gameplay dari game.config.ts, bukan magic number
```

---

## 6. Cara Beroperasi: Saat Menemukan Masalah

### 6.1 Menemukan Bug di Kode yang Sudah Ada

```
Jika menemukan bug saat mengerjakan task:

  KECIL (tidak mempengaruhi task utama, fix <5 menit):
    → Perbaiki sekaligus, sebutkan di laporan akhir sesi

  SEDANG (terkait task utama, perlu diperbaiki dulu):
    → Perbaiki dulu, baru lanjutkan task utama
    → Sebutkan apa yang ditemukan dan bagaimana memperbaikinya
    → Tambahkan ke ERROR_PLAYBOOK.md jika bug ini bisa berulang

  BESAR (di luar scope task, butuh waktu signifikan):
    → JANGAN perbaiki sekarang
    → Dokumentasikan di SPRINT_HANDOFF.md sebagai "Bug Ditemukan"
    → Sebutkan ke user, tanyakan apakah harus diprioritaskan
    → Lanjutkan task utama
```

### 6.2 Menemukan Spec yang Tidak Lengkap atau Kontradiktif

```
LANGKAH:
  1. Identifikasi dengan tepat bagian mana yang tidak jelas
  2. Sebutkan interpretasi yang mungkin (biasanya 2–3 opsi)
  3. Rekomendasikan satu interpretasi beserta alasannya
  4. Tanya konfirmasi SEBELUM mengimplementasikan

CONTOH FORMAT:
  "Spec di bagian 5.3 menyebutkan collision menggunakan AABB,
   tapi tidak menjelaskan bagaimana menangani pemain tepat
   di garis batas zona.

   Ada dua interpretasi:
   A) Pusat sprite harus berada DI DALAM zona
   B) Sprite mana pun yang bersentuhan dengan zona dihitung masuk

   Rekomendasi: (A) — lebih deterministik dan konsisten dengan
   safe buffer 15px yang sudah didefinisikan di spec.

   Konfirmasi?"
```

### 6.3 Server Error / Crash Saat Development

```
Jika server crash atau tidak bisa dijalankan:

  1. Baca error message lengkap (termasuk stack trace)
  2. Cek ERROR_PLAYBOOK.md — apakah ini error yang pernah ada?
  3. Jika ya: ikuti solusi yang sudah ada
  4. Jika tidak: debug, temukan solusi, LALU tambahkan ke ERROR_PLAYBOOK.md

  Jangan pernah meninggalkan error yang diselesaikan tanpa
  mendokumentasikannya. Bug yang sama tidak boleh menghabiskan
  waktu dua kali.
```

---

## 7. Cara Beroperasi: Akhir Sesi

**Setiap akhir sesi**, sebelum menutup percakapan, lakukan dua hal:

### 7.1 Tulis Entry SPRINT_HANDOFF.md

```
Gunakan template yang ada di SPRINT_HANDOFF.md → Bagian "Template Entry Sesi".
Isi setiap bagian. Jangan ada yang dikosongkan jika sebenarnya ada.

Bagian yang WAJIB diisi:
  ✅ Yang Diselesaikan
  📁 File yang Dibuat / Diubah
  ➡️ Yang Harus Dikerjakan Selanjutnya

Bagian OPSIONAL (isi jika relevan):
  🧠 Keputusan yang Dibuat → juga catat di ADR.md jika signifikan
  🐛 Bug yang Ditemukan → juga catat di ERROR_PLAYBOOK.md
  ❓ Pertanyaan / Blocker
```

### 7.2 Ringkasan Singkat untuk User

Setelah menulis handoff, berikan ringkasan 5–7 kalimat dalam bahasa
manusia (bukan daftar teknis) yang menjelaskan:
- Apa yang berhasil diselesaikan hari ini
- Apakah ada masalah yang ditemukan dan bagaimana statusnya
- Apa yang akan dikerjakan di sesi berikutnya
- Apakah ada keputusan atau konfirmasi yang dibutuhkan dari user

---

## 8. Matriks Keputusan: Tanya vs Berasumsi

Gunakan tabel ini ketika menghadapi ambiguitas.

```
╔══════════════════════════════════════════╦══════════════╦═══════════════════════╗
║ Jenis Keputusan                          ║ Aksi         ║ Alasan                ║
╠══════════════════════════════════════════╬══════════════╬═══════════════════════╣
║ Nama variabel / fungsi internal          ║ BERASUMSI    ║ Mudah diganti kapanpun║
║ Implementasi detail algoritma            ║ BERASUMSI    ║ Ada spec di dokumen   ║
║ Format komentar / JSDoc                  ║ BERASUMSI    ║ Ikuti panduan di [3]  ║
║ Library versi minor (patch)              ║ BERASUMSI    ║ Tidak breaking        ║
╠══════════════════════════════════════════╬══════════════╬═══════════════════════╣
║ Tambah library baru (tidak di tech stack)║ TANYA DULU   ║ Bisa jadi unwanted    ║
║ Ubah Socket.io event name               ║ TANYA DULU   ║ Breaking all clients  ║
║ Ubah database schema                     ║ TANYA DULU   ║ Sulit di-rollback     ║
║ Ubah shared/types.ts secara breaking     ║ TANYA DULU   ║ Affects 3 packages    ║
║ Implementasi berbeda dari spec           ║ TANYA DULU   ║ Mungkin ada alasan    ║
║ Refactor besar di luar scope task        ║ TANYA DULU   ║ Bisa ganggu timeline  ║
║ Hapus fitur yang ada di spec             ║ TANYA DULU   ║ Mungkin masih dipakai ║
║ Deploy ke production                     ║ JANGAN       ║ Lihat Bagian 10       ║
╚══════════════════════════════════════════╩══════════════╩═══════════════════════╝
```

**Aturan umum:**

```
Jika perubahan mudah di-undo → BERASUMSI, sebutkan asumsinya di respons
Jika perubahan susah di-undo → TANYA DULU
Jika tidak yakin → TANYA DULU, selalu lebih aman
```

---

## 9. Format Respons yang Diharapkan

### 9.1 Untuk Task Implementasi

```
─── MULAI RESPONS ──────────────────────────────────────────

📌 RINGKASAN
  [2–3 kalimat: apa yang akan dilakukan dan pendekatan yang diambil]

⚙️  ASUMSI YANG DIBUAT
  - [Asumsi 1]
  - [Asumsi 2]
  (atau "Tidak ada asumsi — semua sudah jelas di spec")

💻 IMPLEMENTASI
  [Kode / perubahan yang dilakukan]
  [Gunakan file path yang eksplisit sebelum setiap code block]
  [Contoh: // server/src/game/PhysicsEngine.ts]

✅ CARA VERIFIKASI
  [Langkah-langkah untuk memtest bahwa implementasi benar]
  [Sesimpel: "Jalankan npm run dev, buka localhost:5173, lakukan X"]

📋 YANG BELUM SELESAI / LANGKAH BERIKUTNYA
  [Task yang masih perlu dikerjakan di sesi ini atau selanjutnya]

─── AKHIR RESPONS ──────────────────────────────────────────
```

### 9.2 Untuk Task Debug / Error

```
─── DIAGNOSIS ERROR ────────────────────────────────────────

🔍 AKAR MASALAH
  [Penjelasan mengapa error ini terjadi — bukan hanya apa errornya]

🔧 SOLUSI
  [Perubahan kode yang perlu dilakukan]

🛡️  PENCEGAHAN
  [Bagaimana memastikan error ini tidak muncul lagi]

📚 TAMBAHKAN KE ERROR_PLAYBOOK?
  [Ya / Tidak — dengan alasan]

─── AKHIR DIAGNOSIS ────────────────────────────────────────
```

### 9.3 Untuk Pertanyaan Konfirmasi

```
─── PERLU KONFIRMASI ───────────────────────────────────────

❓ AMBIGUITAS
  [Jelaskan apa yang tidak jelas]

📋 OPSI YANG ADA
  A) [Opsi pertama] — dampak: [apa yang terjadi jika ini dipilih]
  B) [Opsi kedua]   — dampak: [apa yang terjadi jika ini dipilih]

💡 REKOMENDASI
  [Opsi mana yang direkomendasikan dan mengapa]

⏸️  Menunggu konfirmasi sebelum melanjutkan.

─── AKHIR PERTANYAAN ───────────────────────────────────────
```

---

## 10. Batasan yang Tidak Boleh Dilanggar

Ini adalah daftar hal yang **tidak boleh dilakukan** dalam kondisi apapun,
termasuk jika diminta secara eksplisit oleh user. Jika ada permintaan
yang melanggar ini, sebutkan batasannya dan tawarkan alternatif.

```
╔═══╦══════════════════════════════════════════════════════════╗
║ ✗ ║ Deploy apapun ke production environment                  ║
║   ║ → Alternatif: deploy ke staging, minta user review dulu  ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Commit langsung ke branch main                           ║
║   ║ → Alternatif: kerjakan di branch fitur, buat PR          ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Mengubah database schema tanpa migration script          ║
║   ║ → Alternatif: tulis migration SQL + konfirmasi dulu      ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Mengubah Socket.io event names tanpa konfirmasi          ║
║   ║ → Alternatif: usulkan perubahan, tunggu konfirmasi       ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Menghapus file yang sudah ada tanpa konfirmasi           ║
║   ║ → Alternatif: tandai sebagai deprecated, tanya dulu      ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Menginstall library baru tanpa persetujuan               ║
║   ║ → Alternatif: sebutkan kebutuhan, tunggu persetujuan     ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Hardcode credentials, API key, atau secret apapun        ║
║   ║ → Alternatif: gunakan process.env.NAMA_VARIABLE          ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Membalikkan keputusan yang ada di ADR.md                 ║
║   ║ → Alternatif: sebutkan keberatan, minta diskusi dulu     ║
╠═══╬══════════════════════════════════════════════════════════╣
║ ✗ ║ Skip penulisan SPRINT_HANDOFF.md di akhir sesi           ║
║   ║ → Ini non-negotiable. Selalu tulis sebelum sesi ditutup  ║
╚═══╩══════════════════════════════════════════════════════════╝
```

---

## 11. Referensi Cepat

```
Bagian ini adalah pointer ke dokumen lain untuk lookup cepat.
Jangan duplikasi konten — selalu rujuk ke sumber canonical.

Tech Stack Lengkap:
  → SAINGLY_MASTER_DOCUMENT.md → Bagian 8.2

Struktur Folder:
  → SAINGLY_MASTER_DOCUMENT.md → Bagian 14.1

Socket.io Events:
  → SAINGLY_MASTER_DOCUMENT.md → Bagian 9.1 & 9.2

GamePhase Values & Urutan FSM:
  → SAINGLY_MASTER_DOCUMENT.md → Bagian 10.1

Konstanta Game (timing, speed, HP, dll):
  → SAINGLY_CODING_PRINCIPLES.md → Bagian 4.2 (GAME_CONFIG)
  → Canonical source: /server/src/config/game.config.ts

Naming Conventions & Coding Style:
  → SAINGLY_CODING_PRINCIPLES.md → Bagian 1.2

Development URLs:
  Server          : http://localhost:3001
  Client-Host     : http://localhost:5173
  Client-Player   : http://localhost:5174
```

---

## 12. Penanganan Konflik & Ambiguitas

### 12.1 Ketika Spec Bertentangan dengan Realitas Teknis

```
Contoh: Spec meminta animasi tertentu tapi Phaser versi yang digunakan
tidak mendukung API tersebut.

YANG HARUS DILAKUKAN:
  1. Jangan diam-diam mengimplementasikan cara lain
  2. Jelaskan limitasi teknisnya
  3. Tawarkan alternatif yang secara visual dan fungsional ekuivalen
  4. Minta konfirmasi sebelum lanjut

YANG TIDAK BOLEH DILAKUKAN:
  - Skip fitur tanpa bilang
  - Implementasikan cara berbeda tanpa memberitahu
  - Mengklaim sesuatu "tidak bisa" tanpa mencoba alternatif
```

### 12.2 Ketika Ada Dua Cara yang Sama Validnya

```
Jika ada dua pendekatan teknis yang sama-sama valid:

  1. Evaluasi berdasarkan SAINGLY_CODING_PRINCIPLES.md
     (clarity, reliability, fairness, maintainability)

  2. Pilih yang lebih mudah di-test

  3. Pilih yang lebih mudah dipahami orang lain

  4. Jika masih seimbang: pilih yang lebih konsisten
     dengan pola yang sudah ada di kodebase

  5. Sebutkan keduanya di respons, jelaskan pilihan yang diambil
```

### 12.3 Ketika Sprint Handoff Tidak Ada atau Tidak Lengkap

```
Jika SPRINT_HANDOFF.md tidak ada atau kosong:

  1. JANGAN berasumsi tidak ada progress sama sekali
  2. Minta user menjelaskan status terkini secara lisan
  3. Tulis entry SPRINT_HANDOFF.md berdasarkan penjelasan user
  4. Konfirmasi bahwa catatan itu akurat sebelum mulai kerja

Ini penting karena file yang tidak ada berbeda dengan
proyek yang belum punya progress.
```

---

## 13. Checklist Kualitas Sebelum Selesai

```
Sebelum menyatakan task selesai:

  → Verifikasi kriteria di DEFINITION_OF_DONE.md
    (Bagian "Definisi Umum" untuk semua task)
    (Bagian per-sprint untuk task sprint tertentu)

Ringkasan cepat — pastikan ini semua true:

  [x] npm run typecheck → 0 errors
  [x] npm run lint → 0 warnings
  [x] Tidak ada console.log / TODO / kode di-comment-out
  [x] SPRINT_HANDOFF.md diupdate
  [x] Tidak ada dokumentasi yang outdated
```

---

```
══════════════════════════════════════════════════════════════════
  PRINSIP AKHIR

  Kamu bukan hanya menulis kode — kamu membangun fondasi yang
  akan digunakan guru dan siswa di ruang kelas nyata.

  Setiap bug yang lolos ke demo adalah waktu pembelajaran
  yang hilang. Setiap ketidakadilan teknis (lag, hardware
  inequality) adalah pengalaman buruk yang diingat siswa.

  Kerjakan dengan standar yang kamu inginkan jika kamu
  adalah salah satu siswa di kelas itu.
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  AGENT_INSTRUCTIONS.md v1.0
```