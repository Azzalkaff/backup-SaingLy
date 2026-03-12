# SAINGLY — MASTER PRODUCT DOCUMENT
> **Dokumen Lengkap untuk AI Agentic Development**
> Versi: 2.0 | Status: Production-Ready Specification
> Startup: **SaingLy** | Produk: **Brainy Royale**

---

## DAFTAR ISI

| No | Bagian | Deskripsi |
|---|---|---|
| 1 | [Brand & Identitas](#1-brand--identitas) | Nama, visi, misi, positioning |
| 2 | [Ringkasan Produk](#2-ringkasan-produk) | Apa itu Brainy Royale |
| 3 | [Target Pengguna](#3-target-pengguna) | Persona dan konteks penggunaan |
| 4 | [Game Design Document](#4-game-design-document-gdd) | Semua aturan gameplay |
| 5 | [Mekanisme Gameplay Detail](#5-mekanisme-gameplay-detail) | Phase-by-phase breakdown |
| 6 | [Sistem Balancing & Fairness](#6-sistem-balancing--fairness) | Anti-cheat, equalizer |
| 7 | [Fitur Edukasi](#7-fitur-edukasi) | Learning loop, analytics |
| 8 | [Arsitektur Teknis](#8-arsitektur-teknis) | Stack, topology, data flow |
| 9 | [Spesifikasi API & Events](#9-spesifikasi-api--events) | Socket events, REST endpoints |
| 10 | [Struktur Database & Data Model](#10-struktur-database--data-model) | Schema lengkap |
| 11 | [Spesifikasi UI/UX](#11-spesifikasi-uiux) | Setiap layar, state, komponen |
| 12 | [Aksesibilitas & Inklusivitas](#12-aksesibilitas--inklusivitas) | Standar minimum |
| 13 | [Roadmap Implementasi](#13-roadmap-implementasi) | Sprint-by-sprint, urutan kode |
| 14 | [Environment & DevOps](#14-environment--devops) | Setup, deploy, CI/CD |
| 15 | [Testing Specification](#15-testing-specification) | Unit, integration, load test |
| 16 | [Risiko & Mitigasi](#16-risiko--mitigasi) | Risk register lengkap |
| 17 | [Glossary](#17-glossary) | Definisi semua istilah |

---

## 1. Brand & Identitas

### 1.1 Identitas Startup

```
Nama Startup  : SaingLy
Tagline       : "Belajar Lebih Seru, Bersaing Lebih Nyata"
Nama Produk   : Brainy Royale (by SaingLy)
Domain Target : saingly.id / saingly.app
Warna Brand   :
  Primary     : #6C3CE1  (Electric Violet)
  Secondary   : #FF4757  (Battle Red)
  Accent      : #FFA502  (Energy Orange)
  Dark BG     : #0F0F1A  (Deep Space)
  Light BG    : #F8F9FF  (Soft White)
Font          :
  Display     : "Syne" (bold, geometric)
  Body        : "Plus Jakarta Sans" (clean, readable)
  Monospace   : "JetBrains Mono" (code/score displays)
```

### 1.2 Visi & Misi

```
VISI:
Menjadi platform gamifikasi edukasi #1 di Asia Tenggara yang menggunakan
ruang fisik sebagai media pembelajaran interaktif.

MISI:
1. Mengubah setiap sesi belajar menjadi pengalaman yang diingat seumur hidup.
2. Memberikan guru data pembelajaran yang actionable, bukan hanya hiburan.
3. Memastikan teknologi tidak menciptakan ketidakadilan di ruang kelas.
```

### 1.3 Unique Value Proposition

```
SaingLy adalah satu-satunya platform edukasi yang mengubah ruang fisik kelas
menjadi arena permainan — di mana pergerakan tubuh adalah mekanisme berpikir.

BUKAN sekadar kuis digital (≠ Kahoot, Quizizz).
BUKAN sekadar polling (≠ Mentimeter, Wooclap).
Ini adalah pengalaman embodied learning yang menciptakan memori episodik
kuat melalui gerakan fisik, ketegangan sosial, dan umpan balik instan.
```

---

## 2. Ringkasan Produk

### 2.1 Deskripsi Satu Kalimat

> Brainy Royale adalah game kuis multiplayer real-time di mana pemain menggunakan
> smartphone sebagai joystick untuk menggerakkan karakter virtual ke zona jawaban
> yang benar di arena proyeksi, bersaing agar tidak tereliminasi.

### 2.2 Platform

| Komponen | Platform | Keterangan |
|---|---|---|
| Host Display | Web Browser (Desktop/Laptop) | Diproyeksikan ke layar besar |
| Player Controller | Web Browser (Smartphone) | PWA, tidak perlu install |
| Game Server | Node.js di Railway.app | Cloud, bukan laptop guru |
| CMS Soal | Google Sheets | Dapat diedit guru tanpa developer |

### 2.3 Kapasitas

```
Minimum pemain per sesi  : 2
Maksimum pemain per sesi : 50 (soft limit, dapat dinaikkan)
Durasi sesi typical      : 15–30 menit
Jumlah soal per sesi     : 5–20 soal (dikonfigurasi host)
```

---

## 3. Target Pengguna

### 3.1 Primary Persona: Guru (Host)

```
Nama Persona  : Pak Andi / Bu Sari
Usia          : 25–45 tahun
Konteks       : Guru SMP/SMA/SMK, Dosen, Trainer Corporate
Perangkat     : Laptop Windows/Mac, proyektor atau smart TV
Kebutuhan     :
  - Membuat sesi kuis tanpa perlu coding
  - Melihat hasil belajar siswa per soal
  - Mengelola soal bank mandiri tanpa bergantung developer
Pain Point    :
  - Kahoot terlalu pasif (hanya tombol)
  - Siswa mudah bosan
  - Tidak ada data yang actionable setelah kuis
```

### 3.2 Secondary Persona: Siswa (Player)

```
Nama Persona  : Budi / Siti
Usia          : 12–22 tahun
Perangkat     : Smartphone Android/iOS, koneksi WiFi sekolah
Kebutuhan     :
  - Pengalaman yang menyenangkan dan tidak membosankan
  - Kontrol yang intuitif tanpa tutorial panjang
  - Tidak merasa dihukum secara tidak adil
Pain Point    :
  - Smartphone low-end sering lag di aplikasi berat
  - Mati gaya kalau kalah di ronde awal
  - Tidak tahu kenapa jawaban mereka salah
```

### 3.3 Tertiary Persona: Penonton (Ghost/Spectator)

```
Deskripsi     : Pemain yang sudah tereliminasi atau terlambat bergabung
Kebutuhan     :
  - Tetap engage meskipun sudah kalah
  - Ada tujuan atau mini-game selagi menunggu
  - Tidak merasa dibuang begitu saja
```

---

## 4. Game Design Document (GDD)

### 4.1 Konsep Inti

```
Genre         : Massively Multiplayer Spatial Trivia / Quiz Survival
Core Loop     : Baca Soal → Berlari ke Zona Jawaban → Tunggu Hasil → Ulangi
Win Condition : Last One Standing ATAU Nyawa terbanyak saat soal habis
Lose Condition: Nyawa habis (0 HP) → Jadi Ghost
```

### 4.2 Struktur Satu Ronde

Setiap ronde terdiri dari 5 fase berurutan:

```
┌────────────────────────────────────────────────────────────────┐
│  FASE 1: READ PHASE          [5 detik]                         │
│  Soal ditampilkan. Zona terkunci. Semua pemain terlihat.       │
├────────────────────────────────────────────────────────────────┤
│  FASE 2: COMMITMENT LOCK     [3 detik]                         │
│  Zona terbuka, TAPI pemain belum bisa masuk zona.              │
│  Tujuan: memaksa pemain membaca soal dulu, bukan langsung lari │
├────────────────────────────────────────────────────────────────┤
│  FASE 3: SCRAMBLE (BLIND)    [12 detik default, 5 di Pressure]    │
│  Pemain boleh masuk zona. Karakter musuh INVISIBLE.            │
│  NPC Decoy muncul bergerak acak (anti-contek).                 │
├────────────────────────────────────────────────────────────────┤
│  FASE 4: LOCKDOWN & REVEAL   [2 detik]                         │
│  Zona dikunci. Semua karakter VISIBLE kembali.                 │
│  Momen dramatik: lihat siapa ada di mana.                      │
├────────────────────────────────────────────────────────────────┤
│  FASE 5: JUDGMENT            [3 detik]                         │
│  Zona salah meledak/gelap. Pemain di zona salah: -1 HP.        │
│  Zona benar: aman. Di luar zona: -1 HP.                        │
│  POST-ROUND: Tampilkan jawaban benar + penjelasan [5 detik]    │
└────────────────────────────────────────────────────────────────┘
```

### 4.3 Sistem Nyawa

```
Initial HP    : 3 nyawa per pemain (ditampilkan sebagai ❤️ ❤️ ❤️)
HP Loss       : -1 HP jika salah menjawab atau tidak masuk zona
HP Loss (Pressure Round): -2 HP jika salah menjawab
Ghost State   : Pemain dengan 0 HP menjadi Ghost (semi-transparent)
```

### 4.4 Mode Ghost

```
STATUS GHOST:
  - Karakter menjadi transparan (alpha: 0.4, warna abu-abu)
  - Bebas bergerak di arena
  - TIDAK BISA masuk zona jawaban
  - Tidak dihitung dalam win condition

GHOST AGENCY SYSTEM:
  1. Ghost Leaderboard  : Kompetisi kecepatan lari antar ghost. Skor = total
                          distance travelled selama ghost state.
  2. Haunt Vote         : Sekali per 2 ronde, ghost bisa "memilih" zona yang
                          menurut mereka benar (divisualisasikan sebagai
                          floating emoji di atas zona, tidak mempengaruhi
                          gameplay).
  3. Interference Aura  : Sekali per 3 ronde, ghost bisa menyentuh 1 karakter
                          hidup untuk memberikan efek visual ringan (bintang
                          melayang di HP target selama 2 detik). TIDAK
                          mempengaruhi movement atau gameplay.
```

### 4.5 Kondisi Kemenangan

```
KONDISI 1 — LAST ONE STANDING:
  Jika hanya tersisa 1 pemain dengan HP > 0 → pemain tersebut menang.
  Berlaku mulai dari ronde berapapun.

KONDISI 2 — SOAL HABIS:
  Jika bank soal habis namun masih ada banyak pemain hidup:
  Pemenang = pemain dengan HP tertinggi.
  Jika seri HP → pemenang = waktu rata-rata paling cepat masuk zona benar
  (dihitung dari timestamp SCRAMBLE dimulai hingga masuk zona).

KONDISI 3 — HOST FORCE END:
  Host bisa mengakhiri game kapan saja. Pemenang ditentukan oleh HP tertinggi.
```

### 4.6 Pressure Round (Pengganti Sudden Death)

```
TRIGGER:
  Aktif otomatis saat salah satu kondisi terpenuhi:
  - Sisa pemain hidup ≤ 5
  - Soal tersisa ≤ 3
  - Host mengaktifkan manual

ATURAN PRESSURE ROUND:
  - Waktu SCRAMBLE dipersingkat: 5 detik (dari 10–15 detik)
  - Jawaban BENAR: tetap aman (TIDAK dihukum karena lambat)
  - Jawaban SALAH: -2 HP (bukan -1 HP)
  - Tidak masuk zona: -1 HP
  - Visual: Border arena berubah merah, musik lebih intens

PRINSIP: Tekanan datang dari konsekuensi yang lebih besar, BUKAN dari
hukuman terhadap jawaban yang benar.
```

### 4.7 Peta Arena

```
BENTUK      : Persegi 1200x900 px (16:9 ratio)
TIPE SOAL   : 4 Opsi → 4 Zona Kuadran
              Benar/Salah → 2 Belahan (kiri/kanan)
ZONA LAYOUT :
  ┌──────────────┬──────────────┐
  │   ZONA A     │   ZONA B     │
  │   (Merah ▲)  │   (Biru ■)   │
  ├──────────────┼──────────────┤
  │   ZONA C     │   ZONA D     │
  │  (Hijau ●)   │ (Kuning ◆)   │
  └──────────────┴──────────────┘

PENTING: Setiap zona memiliki:
  1. Warna fill (background)
  2. Simbol geometrik unik (▲ ■ ● ◆) — untuk color blindness
  3. Label teks jawaban di tengah zona
  4. Border glow saat zona aktif
  5. Border merah berkedip saat zona salah
  6. Border hijau meledak saat zona benar

ZONA ASSIGNMENT: Diacak setiap ronde (zona A tidak selalu pilihan A).
```

---

## 5. Mekanisme Gameplay Detail

### 5.1 Alur Lengkap Satu Sesi

```
START
  │
  ▼
[LOBBY STATE]
  Host buka game → QR Code + Room Code muncul
  Pemain scan QR → Input nama → Pilih warna avatar
  Karakter muncul di lobby area
  Host menekan "Start Game"
  │
  ▼
[TUTORIAL ROUND] — 30 detik, mandatory
  Instruksi: "Gerakkan karakter kamu ke zona HIJAU (●)!"
  Satu zona aktif, tidak ada eliminasi
  Selesai saat semua masuk atau timer habis
  │
  ▼
┌─[ROUND LOOP]──────────────────────────────────────────────────┐
│                                                               │
│  [READ PHASE]      → 5 detik                                  │
│  [COMMIT LOCK]     → 3 detik                                  │
│  [SCRAMBLE BLIND]  → 10–15 detik (5 detik di Pressure Round) │
│  [LOCKDOWN REVEAL] → 2 detik                                  │
│  [JUDGMENT]        → 3 detik                                  │
│  [POST EXPLANATION]→ 5 detik                                  │
│                                                               │
│  Cek win condition → jika terpenuhi: ke [END GAME]            │
│  Jika tidak: ronde berikutnya                                 │
│                                                               │
└───────────────────────────────────────────────────────────────┘
  │
  ▼
[END GAME STATE]
  Animasi kemenangan
  Podium 1st/2nd/3rd
  Post-game report untuk host
  Option: Play Again / Exit
```

### 5.2 Input System (Controller - HP)

```
MODE 1 — JOYSTICK (default):
  Library      : nipple.js
  Output       : { angle: float (0–360°), force: float (0–1.0) }
  Update rate  : 20 Hz (setiap 50ms)
  Dead zone    : force < 0.1 diabaikan (prevent drift)

MODE 2 — TAP MODE (accessibility fallback):
  4 tombol besar (atau 2 tombol untuk Benar/Salah)
  Tap zona = bergerak otomatis ke tengah zona tersebut
  Kecepatan gerakan: sama dengan joystick force = 0.8

DATA YANG DIKIRIM KE SERVER:
  {
    playerId  : string,
    angle     : number,   // derajat, 0 = kanan, 90 = atas
    force     : number,   // 0.0 – 1.0
    timestamp : number    // Date.now()
  }

TIDAK ADA kalkulasi posisi di sisi HP. HP hanya mengirim intent.
```

### 5.3 Movement System (Server-Side)

```
KECEPATAN DASAR    : 200 px/detik (pada force = 1.0)
KECEPATAN AKTUAL   : baseSpeed × force
CAP                : Tidak bisa melebihi 200 px/detik (unfair prevention)
UPDATE RATE SERVER  : 20 Hz
BATAS ARENA        : Karakter tidak bisa keluar batas 1200×900 px

ALGORITMA UPDATE POSISI (setiap tick server @ 50ms):
  dx = cos(angle_in_radians) × speed × force × 0.05
  dy = -sin(angle_in_radians) × speed × force × 0.05
  newX = clamp(player.x + dx, margin, arenaWidth - margin)
  newY = clamp(player.y + dy, margin, arenaHeight - margin)
  player.x = newX
  player.y = newY

INPUT SMOOTHING (anti-jitter untuk HP low-end):
  Gunakan rata-rata bergerak 3 sample terakhir sebelum apply:
  smoothedAngle = average(last3Angles)
  smoothedForce = average(last3Forces)
```

### 5.4 Collision Detection (Server-Side)

```
TIPE COLLISION    : AABB (Axis-Aligned Bounding Box) — cukup untuk grid zona
ZONA RECTANGLE    : { x, y, width, height } per zona
PLAYER HITBOX     : Lingkaran radius 20px dari pusat sprite

COLLISION CHECK (pada akhir SCRAMBLE phase):
  untuk setiap player:
    zonaYangDitempati = null
    untuk setiap zona:
      jika titik tengah player berada dalam zona rectangle:
        zonaYangDitempati = zona.id
        break
    
    jika zonaYangDitempati == null:
      player.hp -= 1  // Tidak masuk zona manapun
    jika zonaYangDitempati == zonaJawabanSalah:
      player.hp -= 1
    jika zonaYangDitempati == zonaJawabanBenar:
      // Aman, tidak ada perubahan HP

SAFE ZONE BUFFER  : Pemain dianggap "dalam zona" jika center point berada
                    dalam rectangle zona + buffer 15px di semua sisi.
                    (Mengurangi edge case ketidakadilan)
```

---

## 6. Sistem Balancing & Fairness

### 6.1 Anti-Cheat Mechanism

```
MEKANISME 1 — BLIND PHASE:
  Saat SCRAMBLE dimulai: semua sprite musuh di-hide (visibility: hidden)
  Pemain hanya melihat karakternya sendiri
  Tujuan: mencegah contek via layar digital

MEKANISME 2 — NPC DECOY:
  Saat SCRAMBLE dimulai: 4–8 NPC decoy muncul di arena
  NPC bergerak ke zona acak dengan kecepatan acak (50–150% kecepatan player)
  NPC visible bagi semua (berbeda dari invisible player sprites)
  Tujuan: mengaburkan "kerumunan" di zona tertentu di layar proyektor

MEKANISME 3 — ZONE SHUFFLE:
  Posisi zona diacak setiap ronde
  Pilihan A tidak selalu di kuadran kiri-atas
  Mencegah muscle memory / posisi favorit tanpa membaca soal

MEKANISME 4 — COMMITMENT LOCK (3 detik):
  Zona terbuka tapi karakter tidak bisa masuk 3 detik pertama SCRAMBLE
  Memaksa pemain untuk orientasi sebelum berlari
  Menghilangkan keuntungan "pre-run ke zona favorit"
```

### 6.2 Hardware Equalizer

```
MASALAH: Smartphone berbeda memiliki latency input berbeda.

SOLUSI 1 — SERVER-SIDE SPEED CAP:
  Kecepatan karakter di-cap oleh server (200 px/detik)
  Tidak peduli seberapa cepat HP mengirim update

SOLUSI 2 — POSITION INTERPOLATION:
  Client display melakukan lerp antara posisi lama dan baru
  Pergerakan terlihat smooth untuk semua pemain di host display
  Tidak ada hubungan langsung antara kecepatan HP dan smooth-ness display

SOLUSI 3 — INPUT BUFFERING:
  Server mengambil input terakhir yang diterima dalam window 50ms terakhir
  Jika tidak ada input: gunakan last known input (karakter lanjut bergerak)
  Jika input datang terlambat <100ms: tetap diproses (graceful degradation)
  Jika terlambat >100ms: diabaikan (terlalu stale)
```

### 6.3 Network Fairness

```
LATENCY TOLERANCE: Input diterima hingga 200ms setelah LOCKDOWN timestamp.
  Pemain dengan koneksi lambat masih mendapat grace period ini.
  
AUTHORITATIVE TIMESTAMP: Server menggunakan server-timestamp untuk semua
  event penting (kapan LOCKDOWN terjadi), bukan timestamp dari client.

POSITION CORRECTION:
  Jika posisi client berbeda >50px dari posisi server: lakukan smooth correction.
  Correction menggunakan lerp 200ms (bukan hard snap) untuk UX yang baik.
```

---

## 7. Fitur Edukasi

### 7.1 Post-Round Explanation

```
TRIGGER  : Setelah JUDGMENT phase, sebelum ronde berikutnya
DURASI   : 5 detik (dapat diatur host: 3–10 detik)
KONTEN   :
  - Highlight zona jawaban benar dengan efek glow
  - Teks besar: "JAWABAN BENAR: [Teks Jawaban]"
  - Teks kecil: penjelasan 1–2 kalimat (diambil dari kolom "explanation"
    di Google Sheets soal)
  - Statistik: "X dari Y pemain menjawab benar (Z%)"
  - Emoji reaksi: jika >70% benar = 🎉, jika <30% benar = 🤔

DATA SCHEMA SOAL (Google Sheets):
  question    | Teks soal (string)
  optionA     | Teks pilihan A (string)
  optionB     | Teks pilihan B (string)
  optionC     | Teks pilihan C (string)
  optionD     | Teks pilihan D (string)
  correct     | "A" atau "B" atau "C" atau "D" (string)
  explanation | Penjelasan jawaban (string, max 150 karakter)
  difficulty  | "easy" | "medium" | "hard" (string)
  category    | Kategori topik bebas (string)
  timeLimit   | Override waktu scramble (number, opsional)
```

### 7.2 Second Chance Mechanic

```
TRIGGER  : Pemain dengan HP = 0 (baru saja jadi ghost)
FLOW     :
  1. HP pemain yang baru ghost menerima notifikasi: "Kesempatan terakhir!"
  2. Soal yang baru saja dijawab salah ditampilkan ulang di HP mereka.
  3. Pemain memilih jawaban A/B/C/D (bukan bergerak, tapi tap).
  4. Timer: 8 detik.
  5. JIKA BENAR: +1 HP, kembali hidup dengan HP = 1. Karakter respawn di
     tengah arena.
  6. JIKA SALAH/TIMEOUT: Tetap ghost.
  
DAPAT DIMATIKAN host via settings sebelum game dimulai.
Satu pemain hanya bisa mendapat Second Chance 1x per game.
```

### 7.3 Post-Game Teacher Report

```
TAMPIL: Setelah game berakhir, di layar host.
FORMAT: Tabel interaktif (dapat di-screenshot atau di-export CSV)

KONTEN REPORT:
  ┌─────────────────────────────────────────────────────┐
  │  LAPORAN SESI — [Tanggal] [Waktu] — [Nama Kelas]   │
  │  Dibuat oleh: SaingLy                               │
  ├────────┬──────────────────┬───────┬───────┬─────────┤
  │  No    │  Soal (ringkas)  │ Benar │ Salah │ Kosong  │
  ├────────┼──────────────────┼───────┼───────┼─────────┤
  │   1    │ Ibukota Jawa...  │  28   │  12   │   0     │
  │   2    │ Rumus air ada... │  38   │   2   │   0     │
  │   3    │ Siapa presiden.. │  15   │  25   │   0  ⚠️ │
  └────────┴──────────────────┴───────┴───────┴─────────┘
  
  SOAL BERMASALAH (< 40% benar): Soal 3, Soal 7
  → Rekomendasi: Review topik ini di pertemuan berikutnya.
  
  LEADERBOARD AKHIR:
  🥇 [Nama]  HP: 3  Waktu rata-rata: 3.2 detik
  🥈 [Nama]  HP: 3  Waktu rata-rata: 4.1 detik
  🥉 [Nama]  HP: 2  ...

EXPORT: Tombol "Export CSV" yang men-download file:
  saingly_report_[tanggal]_[kode_ruangan].csv
```

### 7.4 Analytics Data yang Dikumpulkan

```
PER RONDE (disimpan di Supabase setelah sesi):
  - roundNumber, questionId, correctAnswer
  - playerAnswers: [{ playerId, zoneChosen, timeToZone, wasCorrect }]
  - correctCount, incorrectCount, noAnswerCount

PER SESI:
  - sessionId, hostId, roomCode, startTime, endTime
  - totalPlayers, totalRounds
  - winnerId, winnerHp

PRIVASI: Tidak menyimpan nama asli, hanya nickname yang dipilih saat join.
```

---

## 8. Arsitektur Teknis

### 8.1 Topology Lengkap

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SAINGLY ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────────┘

                        ┌──────────────────────┐
                        │   GAME SERVER         │
                        │   Node.js + Socket.io │
                        │   Railway.app (Cloud) │
                        │                       │
                        │  ┌─────────────────┐  │
                        │  │  Game State     │  │
                        │  │  Engine         │  │
                        │  │  - Position     │  │
                        │  │  - Timer        │  │
                        │  │  - HP System    │  │
                        │  │  - Phase FSM    │  │
                        │  └────────┬────────┘  │
                        │           │            │
                        │  ┌────────▼────────┐  │
                        │  │  Supabase       │  │
                        │  │  - Sessions     │  │
                        │  │  - Analytics    │  │
                        │  └─────────────────┘  │
                        └──────┬────────┬────────┘
                               │        │
              WebSocket         │        │  WebSocket
              (display data)    │        │  (input data)
                               │        │
       ┌───────────────────────▼┐     ┌─▼───────────────────────┐
       │    HOST DISPLAY         │     │   PLAYER CLIENT          │
       │    Laptop/PC Guru       │     │   Smartphone Siswa       │
       │                         │     │                          │
       │    React + Phaser 3     │     │   React PWA              │
       │    Vercel (Static)      │     │   Vercel (Static)        │
       │                         │     │                          │
       │  MENAMPILKAN:           │     │  MENGIRIMKAN:            │
       │  - Arena 2D             │     │  - Joystick input        │
       │  - Semua karakter       │     │  - Tap zone input        │
       │  - Timer                │     │                          │
       │  - Soal & pilihan       │     │  MENERIMA:               │
       │  - Leaderboard          │     │  - Status HP (hidup/mati)│
       │  - Post-game report     │     │  - Haptic trigger        │
       └─────────────────────────┘     │  - Ghost ability status  │
                                       └──────────────────────────┘
                        │
                        │  REST API (HTTPS)
                        ▼
              ┌──────────────────────┐
              │   GOOGLE SHEETS CMS  │
              │   (Published as CSV) │
              │   Soal Bank Guru     │
              └──────────────────────┘
```

### 8.2 Technology Stack

```yaml
# FRONTEND (Host Display + Player Client)
framework: React 18
bundler: Vite 5
language: TypeScript 5
game_engine: Phaser 3 (latest)
joystick_lib: nipple.js
styling: Tailwind CSS + CSS Modules
animation: Framer Motion (UI) + Phaser Tweens (game)
qr_code: qrcode.js
csv_parser: PapaParse
deployment: Vercel (free tier)

# BACKEND (Game Server)
runtime: Node.js 20 LTS
framework: Express.js
realtime: Socket.io 4
language: TypeScript 5
deployment: Railway.app (free tier, 500 jam/bulan)

# DATABASE
provider: Supabase (free tier)
type: PostgreSQL
orm: Supabase JS Client

# CMS
provider: Google Sheets (published CSV)
parser: PapaParse (client-side fetch & parse)

# DEVOPS
repository: GitHub
ci_cd: GitHub Actions → Vercel + Railway auto-deploy
monitoring: Railway built-in logs
```

### 8.3 Network Protocol Specification

```
TRANSPORT    : WebSocket (via Socket.io)
FALLBACK     : HTTP Long-polling (Socket.io auto-fallback)
COMPRESSION  : Socket.io perMessage deflate (aktifkan untuk efficiency)
TICK RATE    : 20 Hz (server position broadcast setiap 50ms)
MAX PAYLOAD  : ~2 KB per broadcast (40 pemain × 30 bytes = 1.2 KB)

BANDWIDTH ESTIMASI:
  Upload per player (HP → Server)  : ~800 B/s
  Download per player (Server → HP): ~2 KB/s
  Download host display             : ~16 KB/s
  Total untuk 40 pemain            : ~82 KB/s upstream = sangat ringan
```

---

## 9. Spesifikasi API & Events

### 9.1 Socket.io Events — Client to Server

```typescript
// ── JOIN & LOBBY ──────────────────────────────────────────────────
socket.emit('player:join', {
  roomCode: string,          // 6-digit kode ruangan
  playerName: string,        // max 20 karakter
  avatarColor: string,       // hex color
})

socket.emit('host:create', {
  hostName: string,
  questionSheetUrl: string,  // Google Sheets published CSV URL
  settings: GameSettings,
})

socket.emit('host:startGame')
socket.emit('host:forceEnd')
socket.emit('host:nextRound')  // skip ke ronde berikutnya (opsional)

// ── GAMEPLAY ───────────────────────────────────────────────────────
socket.emit('player:input', {
  angle: number,    // 0–360 derajat
  force: number,    // 0.0–1.0
  ts: number,       // Date.now() di client
})

socket.emit('player:tapZone', {
  zoneId: 'A' | 'B' | 'C' | 'D',  // untuk tap mode
})

// ── GHOST ABILITIES ───────────────────────────────────────────────
socket.emit('ghost:hauntVote', {
  zoneId: 'A' | 'B' | 'C' | 'D',
})

socket.emit('ghost:interferenceTarget', {
  targetPlayerId: string,
})

// ── SECOND CHANCE ─────────────────────────────────────────────────
socket.emit('player:secondChanceAnswer', {
  answer: 'A' | 'B' | 'C' | 'D',
})
```

### 9.2 Socket.io Events — Server to Client

```typescript
// ── JOIN & LOBBY ──────────────────────────────────────────────────
socket.on('room:created', {
  roomCode: string,
  qrCodeData: string,        // URL untuk QR
})

socket.on('lobby:update', {
  players: Player[],         // semua pemain di lobby
})

socket.on('player:joined', {
  player: Player,            // konfirmasi sukses join
})

socket.on('player:joinError', {
  message: string,
})

// ── GAME STATE ────────────────────────────────────────────────────
socket.on('game:phaseChange', {
  phase: GamePhase,          // enum, lihat bagian 10
  duration: number,          // durasi fase dalam ms
  serverTimestamp: number,
})

socket.on('game:questionReveal', {
  roundNumber: number,
  question: string,
  options: { A: string, B: string, C: string, D: string },
  zoneAssignment: { A: ZoneId, B: ZoneId, C: ZoneId, D: ZoneId },
  timeLimit: number,
})

// ── REAL-TIME POSITION ────────────────────────────────────────────
// Dikirim ke HOST DISPLAY setiap 50ms
socket.on('game:positionUpdate', {
  ts: number,
  players: Array<{
    id: string,
    x: number,
    y: number,
    hp: number,
    isGhost: boolean,
    isVisible: boolean,    // false selama BLIND phase
  }>,
  decoys: Array<{
    id: string,
    x: number,
    y: number,
  }>,
})

// ── JUDGMENT ─────────────────────────────────────────────────────
socket.on('game:judgment', {
  correctZone: ZoneId,
  correctAnswer: 'A' | 'B' | 'C' | 'D',
  explanation: string,
  results: Array<{
    playerId: string,
    zoneChosen: ZoneId | null,
    wasCorrect: boolean,
    hpChange: number,
    newHp: number,
  }>,
  stats: {
    correctCount: number,
    incorrectCount: number,
    noAnswerCount: number,
  }
})

// ── HP UPDATE ─────────────────────────────────────────────────────
// Dikirim ke masing-masing HP pemain
socket.on('player:statusUpdate', {
  hp: number,
  isGhost: boolean,
  vibrate: boolean,          // true jika HP berkurang
  secondChanceAvailable: boolean,
})

// ── GHOST ────────────────────────────────────────────────────────
socket.on('ghost:interferenceReceived', {
  fromPlayerId: string,      // untuk efek visual di HP target
})

// ── END GAME ─────────────────────────────────────────────────────
socket.on('game:end', {
  reason: 'lastStanding' | 'questionsExhausted' | 'hostForceEnd',
  winner: Player,
  leaderboard: LeaderboardEntry[],
  report: GameReport,
})
```

### 9.3 REST Endpoints (Express.js)

```typescript
// Tidak banyak REST karena mayoritas via Socket.io
// REST digunakan untuk operasi stateless

GET  /health
// Response: { status: 'ok', uptime: number }

GET  /api/rooms/:roomCode/exists
// Response: { exists: boolean }

POST /api/questions/validate
// Body: { sheetUrl: string }
// Response: { valid: boolean, questionCount: number, errors: string[] }

GET  /api/sessions/:sessionId/report
// Response: GameReport (untuk link share laporan)
```

---

## 10. Struktur Database & Data Model

### 10.1 TypeScript Type Definitions

```typescript
// ── ENUMS ────────────────────────────────────────────────────────
type GamePhase =
  | 'LOBBY'
  | 'TUTORIAL'
  | 'READ_QUESTION'
  | 'COMMITMENT_LOCK'
  | 'SCRAMBLE_BLIND'
  | 'LOCKDOWN_REVEAL'
  | 'JUDGMENT'
  | 'POST_EXPLANATION'
  | 'END_GAME'

type ZoneId = 'NW' | 'NE' | 'SW' | 'SE'  // North-West, dll

type ZoneLabel = 'A' | 'B' | 'C' | 'D'

// ── CORE ENTITIES ─────────────────────────────────────────────────
interface Player {
  id: string                  // socket.id
  name: string                // max 20 chars
  avatarColor: string         // hex, misal "#FF4757"
  hp: number                  // 0–3
  isGhost: boolean
  isVisible: boolean          // false selama blind phase
  position: { x: number; y: number }
  lastInput: PlayerInput
  secondChanceUsed: boolean
  stats: PlayerStats
}

interface PlayerInput {
  angle: number
  force: number
  ts: number
}

interface PlayerStats {
  correctAnswers: number
  incorrectAnswers: number
  noAnswers: number
  averageTimeToZone: number   // rata-rata ms dari SCRAMBLE hingga zona
  ghostDistance: number       // total pixel saat ghost
}

interface Question {
  id: string
  question: string
  options: { A: string; B: string; C: string; D: string }
  correct: ZoneLabel
  explanation: string
  difficulty: 'easy' | 'medium' | 'hard'
  category: string
  timeLimit?: number          // override default 10–15 detik
}

interface Zone {
  id: ZoneId
  label: ZoneLabel            // acak tiap ronde
  rect: { x: number; y: number; width: number; height: number }
  color: string
  symbol: '▲' | '■' | '●' | '◆'
}

interface GameSettings {
  maxPlayers: number          // default: 50
  startingHp: number          // default: 3
  scrambleTime: number        // default: 12 (detik)
  pressureRoundTrigger: number // default: 5 (sisa pemain)
  secondChanceEnabled: boolean // default: true
  tutorialEnabled: boolean    // default: true
  postExplanationTime: number // default: 5 (detik)
  questionSheetUrl: string
}

interface GameState {
  roomCode: string
  phase: GamePhase
  currentRound: number
  totalRounds: number
  currentQuestion: Question | null
  zoneAssignment: Record<ZoneLabel, ZoneId>
  players: Map<string, Player>
  decoys: Decoy[]
  phaseEndTime: number        // unix timestamp kapan fase berakhir
  isPressureRound: boolean
  settings: GameSettings
}

interface Decoy {
  id: string
  position: { x: number; y: number }
  targetZone: ZoneId
  speed: number               // px/detik
}

interface LeaderboardEntry {
  rank: number
  player: Player
  finalHp: number
  correctAnswers: number
  averageTimeToZone: number
}

interface GameReport {
  sessionId: string
  date: string
  duration: number            // menit
  totalPlayers: number
  roundResults: RoundResult[]
  leaderboard: LeaderboardEntry[]
  problematicQuestions: Question[]  // yang dijawab salah >60%
}

interface RoundResult {
  roundNumber: number
  questionId: string
  questionText: string
  correctAnswer: ZoneLabel
  correctCount: number
  incorrectCount: number
  noAnswerCount: number
  percentCorrect: number
}
```

### 10.2 Supabase Schema (SQL)

```sql
-- Sessions table
CREATE TABLE sessions (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  room_code   VARCHAR(6) NOT NULL,
  host_name   VARCHAR(50),
  started_at  TIMESTAMPTZ DEFAULT NOW(),
  ended_at    TIMESTAMPTZ,
  total_players INT,
  total_rounds  INT,
  winner_name   VARCHAR(50),
  winner_hp     INT,
  sheet_url     TEXT
);

-- Round results table
CREATE TABLE round_results (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id      UUID REFERENCES sessions(id),
  round_number    INT NOT NULL,
  question_text   TEXT,
  correct_answer  VARCHAR(1),
  correct_count   INT,
  incorrect_count INT,
  no_answer_count INT,
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Player results table
CREATE TABLE player_results (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id      UUID REFERENCES sessions(id),
  player_name     VARCHAR(50),
  final_hp        INT,
  correct_answers INT,
  incorrect_answers INT,
  avg_time_to_zone FLOAT,
  final_rank      INT
);

-- Indexes
CREATE INDEX idx_sessions_room_code ON sessions(room_code);
CREATE INDEX idx_round_results_session ON round_results(session_id);
CREATE INDEX idx_player_results_session ON player_results(session_id);
```

---

## 11. Spesifikasi UI/UX

### 11.1 Host Display Screens

#### Screen 1: Home / Create Room

```
ROUTE   : /host
LAYOUT  :
  ┌────────────────────────────────────────────────────────┐
  │  🎮 BRAINY ROYALE by SaingLy         [Settings ⚙️]    │
  ├────────────────────────────────────────────────────────┤
  │                                                        │
  │           URL Google Sheets Soal:                      │
  │  ┌──────────────────────────────────────────────────┐  │
  │  │  https://docs.google.com/spreadsheets/...        │  │
  │  └──────────────────────────────────────────────────┘  │
  │         [Validasi & Buat Room →]                        │
  │                                                        │
  └────────────────────────────────────────────────────────┘

STATE MANAGEMENT:
  - Input URL
  - Loading (validating sheet)
  - Error (sheet tidak valid / tidak bisa diakses)
  - Success → redirect ke /host/lobby/:roomCode
```

#### Screen 2: Lobby (Host View)

```
ROUTE   : /host/lobby/:roomCode
LAYOUT  :
  ┌────────────────────────────────────────────────────────┐
  │  BRAINY ROYALE  │  ROOM: ABC123                        │
  ├────────────────────────────┬───────────────────────────┤
  │                            │  ┌─────────────────────┐  │
  │  [QR CODE BESAR]           │  │  Scan QR atau ketik │  │
  │                            │  │  saingly.id/join    │  │
  │                            │  │  Kode: ABC123       │  │
  │  Pemain bergabung: 12      │  └─────────────────────┘  │
  │  ●●●●●●●●●●●●             │                           │
  │  (avatar grid)             │  [▶ Mulai Game]           │
  └────────────────────────────┴───────────────────────────┘

BEHAVIOR:
  - Avatar muncul secara real-time saat pemain join
  - Tombol "Mulai Game" aktif jika pemain ≥ 2
  - Animasi avatar: bounce saat baru join
```

#### Screen 3: Arena (Game View)

```
ROUTE   : /host/game/:roomCode
LAYOUT  :
  ┌────────────────────────────────────────────────────────┐
  │ [TIMER ⏱ 08]  Ronde 3/10  │  Pemain Hidup: 28/35     │
  ├────────────────────────────────────────────────────────┤
  │         PERTANYAAN:                                     │
  │   "Siapakah presiden pertama Indonesia?"                │
  ├────────────────────────────────────────────────────────┤
  │  ┌──────────────────────┬─────────────────────────┐   │
  │  │  ▲  A. Soekarno     │  ■  B. Soeharto          │   │
  │  │  (Merah - NW)       │  (Biru - NE)             │   │
  │  │                     │                          │   │
  │  │   [sprites pemain]  │   [sprites pemain]       │   │
  │  ├─────────────────────┼──────────────────────────┤   │
  │  │  ●  C. Habibie      │  ◆  D. Gus Dur           │   │
  │  │  (Hijau - SW)       │  (Kuning - SE)           │   │
  │  │                     │                          │   │
  │  └─────────────────────┴──────────────────────────┘   │
  └────────────────────────────────────────────────────────┘

VISUAL STATES PER FASE:
  READ_QUESTION     : Zona ada border putih, soal ditampilkan
  COMMITMENT_LOCK   : "SIAP..." countdown kecil, zona masih tertutup
  SCRAMBLE_BLIND    : Timer besar merah, NPC decoy bergerak, player sprites hidden
  LOCKDOWN_REVEAL   : Semua sprite muncul tiba-tiba, "freeze" effect
  JUDGMENT          : Zona salah: animasi explode/darken, zona benar: glow
  POST_EXPLANATION  : Overlay semi-transparan dengan jawaban & penjelasan
```

#### Screen 4: End Game

```
ROUTE   : /host/endgame/:roomCode
LAYOUT  :
  ┌────────────────────────────────────────────────────────┐
  │  🎉 GAME SELESAI!                                      │
  ├────────────────────────────────────────────────────────┤
  │           🥇  [Nama Pemenang]                          │
  │                ❤️ ❤️ ❤️  HP tersisa                   │
  ├────────────────────────────────────────────────────────┤
  │  🥇 Rank 1  │  🥈 Rank 2  │  🥉 Rank 3               │
  ├────────────────────────────────────────────────────────┤
  │  [📊 Lihat Laporan Lengkap]  [🔄 Main Lagi]           │
  └────────────────────────────────────────────────────────┘
```

### 11.2 Player Controller Screens

#### Screen P1: Join Room

```
ROUTE   : /join  atau  saingly.id/join
LAYOUT  :
  ┌──────────────────────────┐
  │ 🎮 SAINGLY               │
  │                          │
  │  Kode Ruangan:           │
  │  ┌──────────────────────┐│
  │  │   ABC123             ││
  │  └──────────────────────┘│
  │                          │
  │  Nama Kamu:              │
  │  ┌──────────────────────┐│
  │  │   Budi               ││
  │  └──────────────────────┘│
  │                          │
  │  Pilih Warna:            │
  │  🔴🔵🟢🟡🟠🟣          │
  │                          │
  │  [🚪 Masuk Arena]        │
  └──────────────────────────┘
```

#### Screen P2: Waiting Lobby (Player)

```
LAYOUT  :
  ┌──────────────────────────┐
  │  Halo, [Nama]! 👋        │
  │                          │
  │  [Avatar Preview]        │
  │                          │
  │  Pemain bergabung: 12    │
  │                          │
  │  Menunggu host           │
  │  memulai game...         │
  │  ████░░░░░░  (loading)   │
  └──────────────────────────┘
```

#### Screen P3: Game Controller (JOYSTICK MODE)

```
LAYOUT  :
  ┌──────────────────────────┐
  │ HP: ❤️ ❤️ ❤️  [Nama]   │
  │ ─────────────────────── │
  │                          │
  │                          │
  │                          │
  │       [  JOYSTICK  ]     │
  │     (nipple.js area)     │
  │                          │
  │                          │
  │                          │
  │ ─────────────────────── │
  │ Phase: SCRAMBLE  ⏱ 08   │
  └──────────────────────────┘

BACKGROUND COLOR PER STATUS:
  HP > 0, SCRAMBLE aktif  : #1A1A2E (gelap, intens)
  HP > 0, non-scramble    : #0F3460 (biru gelap, tenang)
  HP = 0 (GHOST)          : #2D2D2D (abu-abu, redup)
  Baru kehilangan HP      : FLASH #FF4757 → kembali normal (0.5 detik)
```

#### Screen P4: Game Controller (TAP MODE)

```
LAYOUT (4 opsi):
  ┌──────────────────────────┐
  │ HP: ❤️ ❤️ ❤️  ⏱ 08    │
  ├────────────┬─────────────┤
  │  ▲  A      │  ■  B      │
  │ (Merah)    │ (Biru)     │
  ├────────────┼─────────────┤
  │  ●  C      │  ◆  D      │
  │ (Hijau)    │ (Kuning)   │
  └────────────┴─────────────┘

BEHAVIOR: Tap zona = karakter bergerak otomatis ke tengah zona tersebut.
Tombol aktif hanya saat SCRAMBLE phase.
```

#### Screen P5: Ghost Mode (Player)

```
LAYOUT  :
  ┌──────────────────────────┐
  │  👻 KAMU ADALAH HANTU    │
  │                          │
  │  [Joystick - tetap bisa  │
  │   gerak tapi sebagai     │
  │   ghost]                 │
  │                          │
  │ ─────────────────────── │
  │  GHOST LEADERBOARD:      │
  │  Jarak kamu: 1,234 px   │
  │  Rank ghost: #2          │
  │ ─────────────────────── │
  │  [👻 HAUNT VOTE]         │
  │  (aktif tiap 2 ronde)    │
  └──────────────────────────┘
```

#### Screen P6: Second Chance

```
LAYOUT  :
  ┌──────────────────────────┐
  │  ⚡ KESEMPATAN TERAKHIR! │
  │                          │
  │  "[Teks soal ulang]"    │
  │                          │
  │  ⏱ 08 detik             │
  │                          │
  │  [A. Pilihan A]          │
  │  [B. Pilihan B]          │
  │  [C. Pilihan C]          │
  │  [D. Pilihan D]          │
  └──────────────────────────┘
```

---

## 12. Aksesibilitas & Inklusivitas

### 12.1 Visual Accessibility

```
COLOR BLINDNESS:
  ✓ Setiap zona memiliki SIMBOL unik (▲ ■ ● ◆) SELAIN warna
  ✓ Teks label jawaban selalu ada di dalam zona
  ✓ Tidak ada informasi yang disampaikan HANYA melalui warna
  
CONTRAST RATIO:
  ✓ Teks pada zona: minimum 4.5:1 (WCAG AA)
  ✓ Teks soal pada layar host: minimum 7:1 (WCAG AAA)
  
FONT SIZE:
  ✓ Soal di host display: minimum 28px
  ✓ Label zona di host display: minimum 24px
  ✓ Teks di HP player: minimum 16px
```

### 12.2 Motor Accessibility

```
TAP MODE:
  ✓ Alternatif joystick untuk pemain dengan keterbatasan motorik
  ✓ Target tap area minimum 60x60px (WCAG touch target guideline)
  ✓ Tidak ada gesture kompleks yang diperlukan

KEYBOARD MODE (fallback untuk tanpa HP):
  ✓ 1–2 pemain bisa menggunakan laptop dengan keyboard
  ✓ Arrow keys = movement
  ✓ Space = lock/confirm
```

### 12.3 Device Inclusivity

```
LATE JOIN:
  ✓ Pemain yang join setelah game mulai: masuk sebagai Ghost
  ✓ Bisa bergabung sebagai pemain penuh di ronde berikutnya (jika HP masih ada)
  
NO SMARTPHONE:
  ✓ Keyboard Controller mode untuk 1–2 pemain (lihat di atas)
  ✓ Host bisa menambahkan "bot" sebagai placeholder jika ada pemain yang tidak
    bisa bergabung (opsional, V1.0+)

LOW-END DEVICE:
  ✓ Tap Mode tidak memerlukan touch drag
  ✓ Rendering HP tidak bergantung pada animasi berat
  ✓ Opsi "Low Graphics Mode" di settings: kurangi partikel dan animasi
```

---

## 13. Roadmap Implementasi

> **Untuk AI Agent:** Ikuti urutan sprint ini PERSIS. Jangan melompat sprint.
> Setiap sprint memiliki definisi "Done" yang harus dipenuhi sebelum lanjut.

### Sprint 0: Foundation (Hari 1–3)

```
TUJUAN: Koneksi dasar HP ↔ Server ↔ Host Display berjalan.

TASKS:
  [ ] S0.1  Setup monorepo: /server, /client-host, /client-player
  [ ] S0.2  Setup Railway.app project, link ke GitHub
  [ ] S0.3  Setup Vercel, link ke GitHub (auto-deploy on push)
  [ ] S0.4  Inisialisasi Node.js + Express + Socket.io di /server
  [ ] S0.5  Inisialisasi Vite + React + TypeScript di /client-host
  [ ] S0.6  Inisialisasi Vite + React + TypeScript di /client-player
  [ ] S0.7  Implementasi Socket event: host:create → room:created
  [ ] S0.8  Implementasi Socket event: player:join → lobby:update
  [ ] S0.9  QR Code generation dengan qrcode.js (dari roomCode)
  [ ] S0.10 Halaman Join di client-player (input nama, warna, roomCode)
  [ ] S0.11 Halaman Lobby di client-host (tampilkan QR + daftar pemain)
  [ ] S0.12 Test: 5 HP bisa join secara bersamaan ke 1 room

DEFINITION OF DONE:
  ✓ Scan QR → masuk nama → karakter nama muncul di layar host
  ✓ Deploy berjalan otomatis setiap git push
```

### Sprint 1: Google Sheets CMS (Hari 4–5)

```
TUJUAN: Guru bisa memasukkan URL Sheets, soal berhasil di-load.

TASKS:
  [ ] S1.1  Buat endpoint POST /api/questions/validate di server
  [ ] S1.2  Server fetch CSV dari Google Sheets URL yang diberikan
  [ ] S1.3  Parse CSV dengan PapaParse, validasi kolom wajib ada
  [ ] S1.4  Return: { valid, questionCount, errors }
  [ ] S1.5  Simpan questions array di server memory (untuk sesi ini)
  [ ] S1.6  UI di client-host: input URL + tombol validasi + feedback
  [ ] S1.7  Contoh Google Sheets template (buat dan dokumentasikan URL)
  [ ] S1.8  Handle error: sheet private, URL salah, kolom hilang

DEFINITION OF DONE:
  ✓ Masukkan URL Sheets valid → "12 soal berhasil dimuat"
  ✓ Masukkan URL invalid → pesan error yang jelas
```

### Sprint 2: Phaser Arena & Movement (Hari 6–10)

```
TUJUAN: Karakter bisa bergerak di arena menggunakan joystick HP.

TASKS:
  [ ] S2.1  Integrasi Phaser 3 ke client-host (pola isolated canvas)
  [ ] S2.2  Render arena 1200×900 px dengan 4 zona berwarna + simbol
  [ ] S2.3  Render sprite karakter per pemain (lingkaran berwarna + nama)
  [ ] S2.4  Implementasi nipple.js di client-player
  [ ] S2.5  Implementasi Socket event: player:input → server
  [ ] S2.6  Implementasi position update algorithm di server (20 Hz)
  [ ] S2.7  Broadcast game:positionUpdate ke host display setiap 50ms
  [ ] S2.8  Implementasi linear interpolation (lerp) di client-host
  [ ] S2.9  Implementasi arena boundary (karakter tidak bisa keluar)
  [ ] S2.10 Implementasi Tap Mode di client-player
  [ ] S2.11 Test lag: 20 HP joystick bersamaan, pastikan <200ms latency

DEFINITION OF DONE:
  ✓ Joystick di HP → karakter bergerak smooth di host display
  ✓ 20 pemain bersamaan: tidak ada lag terlihat
  ✓ Karakter tidak bisa keluar batas arena
```

### Sprint 3: Game State Machine (Hari 11–14)

```
TUJUAN: 5 fase per ronde berjalan otomatis dengan timing yang benar.

TASKS:
  [ ] S3.1  Implementasi GamePhase FSM di server
  [ ] S3.2  Phase: LOBBY → (host:startGame) → TUTORIAL
  [ ] S3.3  Phase: TUTORIAL → (timer 30s) → READ_QUESTION
  [ ] S3.4  Phase: READ_QUESTION → (5s) → COMMITMENT_LOCK
  [ ] S3.5  Phase: COMMITMENT_LOCK → (3s) → SCRAMBLE_BLIND
  [ ] S3.6  Blind Phase: set isVisible=false pada semua player kecuali self
  [ ] S3.7  Spawn NPC Decoys (4–8 unit, gerak acak ke zona random)
  [ ] S3.8  Phase: SCRAMBLE_BLIND → (timeLimit) → LOCKDOWN_REVEAL
  [ ] S3.9  Lockdown: set isVisible=true semua player
  [ ] S3.10 Phase: LOCKDOWN_REVEAL → (2s) → JUDGMENT
  [ ] S3.11 Judgment: jalankan collision detection, update HP
  [ ] S3.12 Broadcast game:judgment ke semua client
  [ ] S3.13 Phase: JUDGMENT → (3s) → POST_EXPLANATION → (5s) → READ_QUESTION
  [ ] S3.14 Cek win condition setelah setiap JUDGMENT
  [ ] S3.15 Phase transition ke END_GAME jika win condition terpenuhi
  [ ] S3.16 client-host: visual per phase (timer, soal, zona state)
  [ ] S3.17 client-player: background color berubah per phase

DEFINITION OF DONE:
  ✓ 1 ronde penuh berjalan otomatis dari READ hingga POST_EXPLANATION
  ✓ Pemain yang salah kehilangan HP
  ✓ Blind phase berfungsi (sprite hidden di host)
```

### Sprint 4: HP System & Ghost Mode (Hari 15–17)

```
TUJUAN: Sistem nyawa dan ghost mode berfungsi.

TASKS:
  [ ] S4.1  Inisialisasi HP = 3 per pemain saat game start
  [ ] S4.2  HP display di client-player (❤️ ❤️ ❤️)
  [ ] S4.3  HP display mini per karakter di arena host display
  [ ] S4.4  Trigger vibrate pada HP saat HP berkurang
  [ ] S4.5  Saat HP = 0: set isGhost=true, ubah sprite ke ghost visual
  [ ] S4.6  Ghost: tidak bisa masuk zona (server-side enforcement)
  [ ] S4.7  Ghost Leaderboard: track ghostDistance per ghost player
  [ ] S4.8  Ghost Haunt Vote: UI di client-player, display emoji di host
  [ ] S4.9  Ghost Interference: UI di client-player, efek di target HP
  [ ] S4.10 Second Chance: trigger saat HP baru jadi 0
  [ ] S4.11 Second Chance: tampil soal di HP, 8 detik timer
  [ ] S4.12 Second Chance: jika benar → HP = 1, respawn ke tengah arena

DEFINITION OF DONE:
  ✓ Pemain dengan 0 HP menjadi ghost visual
  ✓ Ghost tidak bisa masuk zona
  ✓ Ghost Leaderboard menampilkan jarak
  ✓ Second Chance berfungsi (respawn setelah jawab benar)
```

### Sprint 5: Pressure Round & Balancing (Hari 18–19)

```
TUJUAN: Semua mekanisme fairness berjalan.

TASKS:
  [ ] S5.1  Pressure Round auto-trigger saat pemain ≤ 5 atau soal ≤ 3
  [ ] S5.2  Pressure Round: SCRAMBLE time = 5 detik
  [ ] S5.3  Pressure Round: salah = -2 HP
  [ ] S5.4  Pressure Round: visual cue (border arena merah, audio intens)
  [ ] S5.5  Zone Shuffle: assign ZoneId ke ZoneLabel acak tiap ronde
  [ ] S5.6  Commitment Lock: enforce 3 detik block masuk zona
  [ ] S5.7  Speed cap: server reject posisi jika movement >200px/tick
  [ ] S5.8  Input smoothing: rata-rata 3 sample terakhir
  [ ] S5.9  Safe zone buffer: 15px tolerance

DEFINITION OF DONE:
  ✓ Pressure Round aktif otomatis dengan visual yang benar
  ✓ Zona posisi berbeda tiap ronde
  ✓ Tidak bisa masuk zona dalam 3 detik pertama SCRAMBLE
```

### Sprint 6: Post-Game & Analytics (Hari 20–21)

```
TUJUAN: Laporan guru dan data tersimpan.

TASKS:
  [ ] S6.1  Supabase project setup, tabel sessions/round_results/player_results
  [ ] S6.2  Server: simpan session data ke Supabase setelah END_GAME
  [ ] S6.3  Host display: End Game screen dengan leaderboard
  [ ] S6.4  Host display: Post-game report table (soal vs. persentase benar)
  [ ] S6.5  Flag soal bermasalah (<40% benar)
  [ ] S6.6  Export CSV button (generate dan download di browser)
  [ ] S6.7  Post-explanation overlay di arena (5 detik per ronde)

DEFINITION OF DONE:
  ✓ Data sesi tersimpan di Supabase
  ✓ Laporan tampil setelah game selesai
  ✓ CSV berhasil di-download
```

### Sprint 7: UI Polish & Accessibility (Hari 22–25)

```
TUJUAN: Produk terasa professional, inklusif, dan siap demo.

TASKS:
  [ ] S7.1  Implementasi design system SaingLy (warna, font, komponen)
  [ ] S7.2  Animasi zona (explode effect saat zona salah, glow saat benar)
  [ ] S7.3  Animasi karakter (bounce saat bergabung, flash saat HP turun)
  [ ] S7.4  Sound effects: countdown beep, explosion, victory fanfare
  [ ] S7.5  Tutorial round dengan instruksi visual di HP
  [ ] S7.6  Tap Mode UI yang polished
  [ ] S7.7  Simbol zona (▲ ■ ● ◆) visible dan jelas di semua ukuran layar
  [ ] S7.8  Responsive layout untuk berbagai ukuran HP
  [ ] S7.9  Low Graphics Mode (toggle di settings)
  [ ] S7.10 Late-join sebagai spectator (masuk tanpa HP > 0)
  [ ] S7.11 Host settings panel (atur waktu, HP awal, fitur on/off)

DEFINITION OF DONE:
  ✓ Demo-able dengan 10 pemain, tidak ada crash
  ✓ Color blind test: zona tetap bisa dibedakan
  ✓ Tap Mode berfungsi sebagai alternatif
```

### Sprint 8: Load Testing & Deploy (Hari 26–28)

```
TUJUAN: Siap untuk sesi nyata dengan 30–40 pemain.

TASKS:
  [ ] S8.1  Load test: simulasikan 40 koneksi WebSocket bersamaan
  [ ] S8.2  Profiling: CPU/memory server selama 40-player game
  [ ] S8.3  Network test: simulasikan packet loss 5%, latency 200ms
  [ ] S8.4  Fix bottleneck yang ditemukan
  [ ] S8.5  Environment variables: pisahkan dev/staging/production
  [ ] S8.6  GitHub Actions: auto-deploy ke Railway (server) + Vercel (client)
  [ ] S8.7  Dokumentasi untuk guru: cara membuat Google Sheets soal
  [ ] S8.8  README.md lengkap di repository

DEFINITION OF DONE:
  ✓ 40 pemain bersamaan: latency <300ms, no crash dalam 20 menit
  ✓ Deployment pipeline berjalan otomatis
  ✓ Guru bisa memahami cara setup tanpa bantuan developer
```

---

## 14. Environment & DevOps

### 14.1 Struktur Folder

```
saingly/
├── server/
│   ├── src/
│   │   ├── index.ts           # Entry point Express + Socket.io
│   │   ├── game/
│   │   │   ├── GameRoom.ts    # Kelas utama satu room
│   │   │   ├── GameState.ts   # FSM phase management
│   │   │   ├── PhysicsEngine.ts # Position update loop
│   │   │   ├── CollisionSystem.ts
│   │   │   ├── QuestionManager.ts # Fetch & parse Google Sheets
│   │   │   └── types.ts       # Shared TypeScript types
│   │   ├── api/
│   │   │   └── routes.ts      # REST endpoints
│   │   └── db/
│   │       └── supabase.ts    # Supabase client & queries
│   ├── package.json
│   └── tsconfig.json
│
├── client-host/
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── Home.tsx       # URL input + create room
│   │   │   ├── Lobby.tsx      # QR + waiting
│   │   │   ├── Game.tsx       # Phaser wrapper
│   │   │   └── EndGame.tsx    # Results + report
│   │   ├── game/
│   │   │   ├── PhaserGame.ts  # Phaser instance
│   │   │   ├── ArenaScene.ts  # Main game scene
│   │   │   └── sprites/
│   │   │       ├── PlayerSprite.ts
│   │   │       ├── ZoneSprite.ts
│   │   │       └── DecoySprite.ts
│   │   ├── components/
│   │   │   ├── QRCodeDisplay.tsx
│   │   │   ├── PlayerGrid.tsx
│   │   │   ├── QuestionOverlay.tsx
│   │   │   └── GameReport.tsx
│   │   └── hooks/
│   │       └── useSocket.ts
│   ├── package.json
│   └── vite.config.ts
│
├── client-player/
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── Join.tsx
│   │   │   ├── Lobby.tsx
│   │   │   ├── Controller.tsx  # Joystick + Tap Mode
│   │   │   ├── Ghost.tsx
│   │   │   └── SecondChance.tsx
│   │   ├── components/
│   │   │   ├── VirtualJoystick.tsx
│   │   │   ├── TapZones.tsx
│   │   │   └── HpDisplay.tsx
│   │   └── hooks/
│   │       └── useSocket.ts
│   ├── package.json
│   └── vite.config.ts
│
├── shared/
│   └── types.ts               # Types yang dipakai server dan client
│
├── .github/
│   └── workflows/
│       ├── deploy-server.yml  # Push → Railway deploy
│       └── deploy-client.yml  # Push → Vercel deploy
│
└── README.md
```

### 14.2 Environment Variables

```bash
# server/.env
NODE_ENV=production
PORT=3001
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=eyJxxx...
CORS_ORIGINS=https://host.saingly.id,https://play.saingly.id
MAX_PLAYERS_PER_ROOM=50
POSITION_TICK_RATE=20

# client-host/.env
VITE_SERVER_URL=https://server.saingly.railway.app
VITE_APP_TITLE=Brainy Royale by SaingLy

# client-player/.env
VITE_SERVER_URL=https://server.saingly.railway.app
VITE_JOIN_URL=https://play.saingly.id
```

### 14.3 GitHub Actions CI/CD

```yaml
# .github/workflows/deploy-server.yml
name: Deploy Server to Railway
on:
  push:
    branches: [main]
    paths: ['server/**']
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: bervProject/railway-deploy@main
        with:
          railway_token: ${{ secrets.RAILWAY_TOKEN }}
          service: saingly-server

# .github/workflows/deploy-client.yml
name: Deploy Clients to Vercel
on:
  push:
    branches: [main]
    paths: ['client-host/**', 'client-player/**']
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

---

## 15. Testing Specification

### 15.1 Unit Tests (Prioritas Tinggi)

```typescript
// server/src/game/__tests__/

// PhysicsEngine.test.ts
describe('Position Update', () => {
  it('should cap speed at 200 px/s')
  it('should clamp position to arena bounds')
  it('should apply input smoothing over 3 samples')
  it('should continue last movement if no new input within 50ms')
})

// CollisionSystem.test.ts
describe('Zone Collision', () => {
  it('should detect player inside correct zone')
  it('should detect player inside incorrect zone')
  it('should detect player outside all zones')
  it('should apply 15px safe buffer')
  it('should not count ghost players in collision check')
})

// GameState.test.ts
describe('Phase Transitions', () => {
  it('should transition LOBBY → TUTORIAL on host:startGame')
  it('should transition SCRAMBLE → LOCKDOWN after timeLimit ms')
  it('should trigger win condition when 1 player remains')
  it('should trigger Pressure Round when ≤5 players remain')
  it('should increment round number after each cycle')
})
```

### 15.2 Integration Tests

```typescript
// Test Socket.io flow end-to-end
describe('Full Round Integration', () => {
  it('should complete a full round with 5 players')
  it('should correctly eliminate players with 0 HP')
  it('should handle player disconnect gracefully')
  it('should handle all players answering correctly')
  it('should trigger Second Chance for newly ghosted player')
})
```

### 15.3 Load Testing

```bash
# Gunakan artillery.io untuk load test
# artillery.yml
config:
  target: 'wss://server.saingly.railway.app'
  phases:
    - duration: 60
      arrivalRate: 2    # 2 pemain baru per detik
      maxVusers: 40     # maksimal 40 concurrent
scenarios:
  - engine: socketio
    flow:
      - emit: ['player:join', { roomCode: 'TEST01', playerName: 'Bot' }]
      - loop:
          - emit: ['player:input', { angle: 45, force: 0.8, ts: '{{ $timestamp }}' }]
          - think: 0.05   # 50ms = 20 Hz
        count: 400        # 20 detik simulasi
```

### 15.4 Manual Test Checklist

```
PRE-DEMO CHECKLIST:
  [ ] QR Code bisa discan dengan 5 model HP berbeda
  [ ] Joystick berfungsi di iOS Safari dan Android Chrome
  [ ] Tap Mode berfungsi tanpa lag
  [ ] 20 pemain bersamaan: karakter bergerak smooth
  [ ] Blind Phase: sprite benar-benar hilang di host display
  [ ] NPC Decoy muncul dan bergerak acak
  [ ] Zona explode dengan benar saat jawaban salah
  [ ] HP berkurang dengan visual feedback
  [ ] Ghost state: tidak bisa masuk zona
  [ ] Second Chance muncul di HP yang baru jadi ghost
  [ ] Post-explanation tampil setelah setiap ronde
  [ ] End game report tampil dan bisa di-download CSV
  [ ] WiFi loss HP selama 3 detik: game tetap berjalan
```

---

## 16. Risiko & Mitigasi

| ID | Risiko | Prob | Impact | Mitigasi | Fallback |
|---|---|---|---|---|---|
| R01 | WiFi sekolah blokir WebSocket | Tinggi | Kritis | Test H-1, cek dengan IT sekolah | Socket.io HTTP long-polling auto-fallback |
| R02 | Railway.app downtime | Rendah | Kritis | Monitor uptime, alert via Railway | Pre-cache last game state, graceful reconnect |
| R03 | Google Sheets tidak bisa diakses | Sedang | Tinggi | Cache soal di server memory saat load awal | Backup questions.json hardcoded sebagai fallback |
| R04 | Laptop guru tidak kuat proyektor + browser | Sedang | Sedang | Test H-1, Low Graphics Mode | Minimalkan animasi, kurangi partikel |
| R05 | 40 HP connect bersamaan → server overload | Rendah | Tinggi | Load test sebelum live, Railway auto-scale | Limit 30 pemain di settings jika needed |
| R06 | Phaser + React lifecycle conflict | Tinggi | Sedang | Ikuti pola isolated canvas, test di dev mode | Fallback ke Vanilla TS tanpa React wrapper |
| R07 | Siswa contek via physical proximity | Pasti | Rendah | Ini by design tidak bisa dihilangkan 100% | NPC Decoy + Zone Shuffle mengurangi efektivitas contek |
| R08 | HP pemain tidak support touch events | Rendah | Sedang | Test di Android 7+ dan iOS 12+ | Tap Mode sebagai default untuk HP lama |

---

## 17. Glossary

| Istilah | Definisi |
|---|---|
| **Arena** | Layar permainan 2D (1200×900px) yang ditampilkan di host display |
| **Blind Phase** | Periode dalam SCRAMBLE di mana sprite pemain lain tidak terlihat |
| **Commitment Lock** | 3 detik awal SCRAMBLE di mana pemain belum bisa masuk zona |
| **Decoy NPC** | Karakter palsu yang bergerak acak saat Blind Phase untuk mengaburkan informasi |
| **Ghost Mode** | Status pemain dengan 0 HP: masih ada di arena tapi tidak bisa masuk zona |
| **Ghost Leaderboard** | Kompetisi kecepatan lari antar pemain yang sudah menjadi ghost |
| **Haunt Vote** | Kemampuan ghost untuk memilih zona (non-binding, hanya visual) |
| **Host** | Guru/admin yang menjalankan layar utama dan mengontrol sesi |
| **HP (Health Points)** | Nyawa pemain, dimulai dari 3, game over saat 0 |
| **Interference Aura** | Kemampuan ghost menyentuh pemain hidup untuk efek visual ringan |
| **JUDGMENT** | Fase eksekusi di mana zona salah meledak dan HP dikurangi |
| **LOCKDOWN REVEAL** | Fase 2 detik di mana semua karakter muncul kembali setelah Blind Phase |
| **Player** | Siswa yang menggunakan HP sebagai controller |
| **POST_EXPLANATION** | Overlay 5 detik yang menampilkan jawaban benar dan penjelasan |
| **Pressure Round** | Mode round dengan waktu singkat dan konsekuensi lebih besar (bukan Sudden Death) |
| **Room Code** | Kode 6 karakter unik per sesi, digunakan untuk join |
| **SCRAMBLE** | Fase utama di mana pemain berlari ke zona jawaban |
| **Second Chance** | Kesempatan menjawab ulang soal untuk pemain yang baru saja jadi ghost |
| **Zone** | Salah satu dari 4 kuadran arena yang mewakili satu pilihan jawaban |
| **Zone Shuffle** | Pengacakan penempatan zona setiap ronde |

---

```
═══════════════════════════════════════════════════════════════════
  AKHIR DOKUMEN — SAINGLY MASTER PRODUCT DOCUMENT v2.0
  Startup: SaingLy | Produk: Brainy Royale
  
  Dokumen ini adalah living document. Semua keputusan desain dan
  teknis yang tidak tercakup di sini harus mengutamakan:
  1. Fairness antar pemain
  2. Nilai edukasi yang terukur
  3. Kemudahan guru (non-developer) untuk mengoperasikan
═══════════════════════════════════════════════════════════════════
```