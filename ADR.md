# ADR.md
## SaingLy — Architecture Decision Records

> **Cara Pakai Dokumen Ini**
> Setiap keputusan arsitektur besar yang sudah dibuat dicatat di sini.
> Dibaca agent di awal sesi untuk memahami *mengapa* sesuatu dibangun
> dengan cara tertentu — bukan hanya *apa* yang dibangun.
> Jangan balikkan keputusan di sini tanpa konfirmasi eksplisit pemilik proyek.

---

```
UNTUK AI AGENT

Sebelum membuat keputusan teknis baru, cek dokumen ini terlebih dahulu.
Mungkin keputusan yang ingin kamu buat sudah pernah dipertimbangkan
dan ada alasan mengapa hasilnya berbeda dari yang kamu bayangkan.

Jika kamu ingin mengusulkan perubahan atas keputusan yang ada:
  1. Sebutkan nomor ADR yang ingin diubah
  2. Jelaskan mengapa keputusan lama perlu ditinjau ulang
  3. Tunggu konfirmasi pemilik proyek
  4. Jangan implementasikan perubahan sebelum dikonfirmasi
```

---

## Daftar ADR

| ID | Judul | Status | Tanggal |
|---|---|---|---|
| [ADR-001](#adr-001-server-di-railwayapp-bukan-laptop-guru) | Server di Railway.app, bukan laptop guru | ✅ Accepted | — |
| [ADR-002](#adr-002-tidak-menggunakan-playroom-kit) | Tidak menggunakan Playroom Kit | ✅ Accepted | — |
| [ADR-003](#adr-003-phaser-3-hanya-di-client-host) | Phaser 3 hanya di client-host | ✅ Accepted | — |
| [ADR-004](#adr-004-google-sheets-sebagai-cms-soal) | Google Sheets sebagai CMS soal | ✅ Accepted | — |
| [ADR-005](#adr-005-monorepo-satu-repository-tiga-package) | Monorepo: satu repository, tiga package | ✅ Accepted | — |
| [ADR-006](#adr-006-shared-types-sebagai-sumber-kebenaran-tunggal) | Shared types sebagai sumber kebenaran tunggal | ✅ Accepted | — |
| [ADR-007](#adr-007-server-authoritative-untuk-semua-logika-game) | Server-authoritative untuk semua logika game | ✅ Accepted | — |
| [ADR-008](#adr-008-posisi-disinkronisasi-20-hz-bukan-60-hz) | Posisi disinkronisasi 20 Hz, bukan 60 Hz | ✅ Accepted | — |
| [ADR-009](#adr-009-zod-untuk-validasi-semua-input-eksternal) | Zod untuk validasi semua input eksternal | ✅ Accepted | — |
| [ADR-010](#adr-010-in-memory-state-untuk-game-rooms) | In-memory state untuk game rooms | ✅ Accepted | — |
| [ADR-011](#adr-011-supabase-hanya-untuk-analytics-bukan-game-state) | Supabase hanya untuk analytics, bukan game state | ✅ Accepted | — |
| [ADR-012](#adr-012-pressure-round-bukan-sudden-death) | Pressure Round, bukan Sudden Death | ✅ Accepted | — |
| [ADR-013](#adr-013-tap-mode-sebagai-alternatif-joystick) | Tap Mode sebagai alternatif joystick | ✅ Accepted | — |
| [ADR-014](#adr-014-game-config-terpusat-tidak-ada-magic-numbers) | Game config terpusat, tidak ada magic numbers | ✅ Accepted | — |
| [ADR-015](#adr-015-react-sebagai-shell-phaser-sebagai-isolated-canvas) | React sebagai shell, Phaser sebagai isolated canvas | ✅ Accepted | — |
| [ADR-016](#adr-016-eventemitter-sebagai-bridge-phaser--react) | EventEmitter sebagai bridge Phaser ↔ React | ✅ Accepted | — |
| [ADR-017](#adr-017-npc-decoy-sebagai-anti-cheat-visual) | NPC Decoy sebagai anti-cheat visual | ✅ Accepted | — |
| [ADR-018](#adr-018-zona-menggunakan-warna--simbol-bukan-warna-saja) | Zona menggunakan warna + simbol, bukan warna saja | ✅ Accepted | — |
| [ADR-019](#adr-019-grace-period-200ms-setelah-lockdown) | Grace period 200ms setelah lockdown | ✅ Accepted | — |
| [ADR-020](#adr-020-second-chance-mechanic-sebagai-learning-tool) | Second Chance mechanic sebagai learning tool | ✅ Accepted | — |
| [ADR-XXX](#template-adr-baru) | Template untuk ADR baru | 📋 Template | — |

```
Status legend:
  ✅ Accepted    → Berlaku, jangan balikkan tanpa konfirmasi
  ⚠️ Deprecated  → Tidak lagi berlaku, digantikan ADR lain
  🔄 Superseded  → Digantikan oleh ADR-XXX
  💬 Proposed    → Masih dalam diskusi, belum dikunci
  📋 Template    → Bukan ADR nyata
```

---

## ADR-001: Server di Railway.app, Bukan Laptop Guru

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
Diusulkan oleh: Tim Desain Awal
```

### Konteks

Desain awal Brainy Royale menggunakan laptop guru sebagai "Host Authoritative Server" —
laptop yang menjalankan game sekaligus menampilkan arena di proyektor. Dalam model ini,
laptop guru menangani semua logika game (posisi, timer, scoring, collision) sekaligus
menerima WebSocket dari 30–40 smartphone siswa.

Setelah analisis mendalam, model ini mengandung risiko fundamental yang tidak bisa
dimitigasi tanpa mengubah arsitektur secara mendasar.

### Masalah dengan Desain Awal

```
1. SINGLE POINT OF FAILURE
   Laptop guru = server + display + input device
   Jika laptop hang, overheat, atau koneksi WiFi guru putus
   → seluruh game mati untuk semua pemain secara bersamaan

2. HARDWARE TIDAK TERJAMIN
   Laptop guru adalah perangkat consumer, bukan server
   Menjalankan bersamaan:
     - Browser dengan Phaser 3 (game loop 60fps)
     - HDMI output ke proyektor (tambahan GPU load)
     - Socket.io server menerima 40 koneksi simultan
     - Position update loop 20Hz untuk 40 pemain
   Pada laptop entry-level: potensi frame drop dan lag signifikan

3. FAIRNESS JARINGAN
   Pemain yang duduk dekat router WiFi guru mendapat latency lebih rendah
   dibanding pemain di sudut ruangan. Dalam game yang mengandalkan kecepatan
   berlari ke zona, ini adalah ketidakadilan sistemik yang tidak bisa dihindari
   jika server ada di laptop guru.

4. PORTABILITAS TERBATAS
   Game hanya bisa dijalankan di lokasi yang sama dengan laptop guru.
   Tidak bisa digunakan guru lain secara bersamaan di kelas berbeda.
```

### Keputusan

Deploy game server (Node.js + Socket.io + seluruh logika game) ke **Railway.app**
menggunakan free tier. Laptop guru hanya berfungsi sebagai **display client** —
ia menerima state dari server dan merender arena, tidak lagi memproses logika apapun.

```
SEBELUM:
  Laptop Guru = Server + Display
  HP Siswa → Laptop Guru → Proyektor

SESUDAH:
  HP Siswa ──────────────── Railway Server ────────────── Laptop Guru (display)
                              (logika game)                (hanya render)
```

### Alternatif yang Ditolak

```
Laptop guru sebagai server (desain awal)
  DITOLAK — alasan di atas. Single point of failure + hardware tidak terjamin.

Render.com
  DITOLAK — Railway memiliki DX yang lebih baik untuk Node.js.
  Auto-deploy dari GitHub lebih simpel. Free tier lebih generous untuk
  use case real-time (tidak sleep setelah idle seperti Render free tier).

Fly.io
  DITOLAK — Konfigurasi lebih kompleks (Dockerfile required).
  Untuk tim kecil dan MVP, kompleksitas ini tidak sebanding manfaatnya.

AWS / GCP / Azure
  DITOLAK — Berbayar dan terlalu kompleks untuk stage ini.
  Bisa dipertimbangkan jika SaingLy sudah terbukti ada market-fit.

Self-hosted VPS
  DITOLAK — Memerlukan pengelolaan infrastructure yang tidak perlu
  di tahap MVP. Railway menangani ini semua secara otomatis.
```

### Konsekuensi

```
POSITIF:
  + Game berjalan meski laptop guru kehilangan koneksi internet
  + Performa konsisten untuk semua pemain terlepas dari posisi duduk
  + Laptop guru tidak terbebani — hanya menjalankan display client
  + Bisa diakses beberapa guru secara bersamaan (room berbeda)
  + Deployment otomatis via GitHub Actions

NEGATIF / TRADE-OFF:
  - Memerlukan internet aktif untuk server (tapi ini sudah diasumsikan
    karena game multiplayer pada dasarnya butuh internet)
  - Railway free tier: 500 jam/bulan. Perlu monitor usage.
  - Jika Railway berubah pricing: perlu migrasi (ada exit plan di ADR-002)
```

### Kondisi Tinjauan Ulang

```
Tinjau ulang jika:
  - Railway mengubah atau menghapus free tier
  - Proyek butuh >500 jam uptime per bulan
  - Dibutuhkan horizontal scaling (multiple server instances)
```

---

## ADR-002: Tidak Menggunakan Playroom Kit

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Desain awal menggunakan Playroom Kit (joinplayroom.com) sebagai multiplayer backbone —
menggantikan seluruh layer networking termasuk room management, QR code generation,
dan sinkronisasi state pemain.

### Masalah dengan Playroom Kit

```
1. VENDOR LOCK-IN TANPA EXIT PLAN
   Seluruh arsitektur multiplayer bergantung pada satu layanan eksternal.
   Jika Playroom mengubah pricing, mengubah API, atau tutup
   → seluruh networking layer harus dibangun ulang dari awal.
   Preseden: Heroku (2022), Parse (2017), berbagai BaaS lain.

2. FREE TIER TIDAK TRANSPARAN
   Dokumen Playroom tidak mendefinisikan batas konkret free tier:
   - Berapa maksimal concurrent rooms?
   - Berapa maksimal players per room?
   - Berapa bandwidth limit?
   Tanpa angka ini, tidak bisa diestimasi kapan akan kena limit.

3. KONTROL DATA TERBATAS
   Data pemain (nickname, pergerakan, jawaban) melewati server Playroom.
   Tidak ada kontrol penuh atas di mana data disimpan dan bagaimana diproses.
   Ini bermasalah untuk konteks pendidikan yang melibatkan data siswa.

4. DEBUGGING LEBIH SULIT
   Ketika ada bug di layer networking, sulit dibedakan apakah bug ada
   di kode sendiri atau di Playroom SDK. Black box yang tidak bisa diinspeksi.
```

### Keputusan

Implementasi multiplayer layer sendiri menggunakan **Socket.io 4** di atas Express.js.
QR Code generation menggunakan **qrcode.js** (library open source, berjalan lokal).
Room management dihandle oleh **RoomRegistry** class di server sendiri.

```
YANG DIGANTIKAN:
  Playroom Kit (room, QR, state sync) → Socket.io + qrcode.js + RoomRegistry

YANG TIDAK BERUBAH:
  Konsep room code, QR scan join, real-time sync
  (hanya implementasinya yang berbeda)
```

### Alternatif yang Ditolak

```
Playroom Kit (desain awal)
  DITOLAK — vendor lock-in, free tier tidak transparan, kontrol data terbatas.

Liveblocks
  DITOLAK — pricing berbasis seat, tidak cocok untuk sesi kelas dengan
  puluhan siswa. Mahal untuk scale.

Partykit
  DITOLAK — terlalu baru saat keputusan dibuat. Ekosistem dan dokumentasi
  belum matang. Risiko breaking change tinggi.

Firebase Realtime Database
  DITOLAK — vendor lock-in ke Google, pricing bisa tidak terduga saat scale.
  Juga tidak dirancang khusus untuk game, latency lebih tinggi dari Socket.io.

PeerJS / WebRTC Mesh
  DITOLAK — P2P tidak cocok untuk arsitektur server-authoritative.
  Dengan 40 pemain, mesh network menciptakan O(n²) connections.
```

### Konsekuensi

```
POSITIF:
  + Kontrol penuh atas networking layer
  + Tidak ada vendor lock-in
  + Data pemain tidak melewati pihak ketiga
  + Debugging lebih mudah (kode sendiri, bisa diinspeksi penuh)
  + Socket.io adalah library mature dengan dokumentasi lengkap

NEGATIF / TRADE-OFF:
  - Harus implement room management sendiri (~2 hari extra di Sprint 0)
  - QR code generation harus diimplementasikan sendiri (tapi simple)
  - Lebih banyak kode yang harus di-maintain
```

### Exit Plan jika Railway Bermasalah

```
Karena networking layer adalah Socket.io standar:
  1. Export kode server
  2. Deploy ke Fly.io / Render.com / VPS manapun
  3. Update environment variable RAILWAY_URL di client
  4. Tidak ada perubahan kode yang diperlukan
```

---

## ADR-003: Phaser 3 Hanya di client-host

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Phaser 3 adalah game engine dengan ukuran ~1MB (gzipped). Pertanyaan awal:
apakah Phaser digunakan di kedua client (host display + player controller)
atau hanya di salah satu?

### Analisis Kebutuhan per Client

```
CLIENT-HOST (layar guru / proyektor):
  Perlu: Render 40+ sprite bergerak real-time, animasi zona, collision visual
  Kesimpulan: BUTUH Phaser 3

CLIENT-PLAYER (HP siswa sebagai controller):
  Perlu: Virtual joystick, tombol tap, status HP, background color change
  Kesimpulan: TIDAK butuh Phaser 3 — React murni cukup
```

### Keputusan

Phaser 3 **hanya di-install dan di-load di client-host**. client-player menggunakan
React murni dengan nipple.js untuk joystick. Tidak ada Phaser di HP siswa.

### Alasan Teknis

```
1. BUNDLE SIZE
   Phaser 3 ~1MB gzipped. Untuk controller yang hanya menampilkan joystick,
   ini adalah overhead yang sangat tidak perlu.
   Bundle size HP siswa yang ditargetkan: <200KB gzipped.
   Dengan Phaser: langsung >1MB, tidak bisa dicapai.

2. PERFORMANCE DI LOW-END DEVICE
   Phaser membuat WebGL context bahkan jika tidak digunakan untuk game.
   Pada Android entry-level, ini memakan RAM dan GPU yang tidak perlu.

3. FUNGSI BERBEDA
   HP siswa bukan game client — ia adalah game controller.
   Tidak ada sprite, tidak ada scene, tidak ada physics.
   React + nipple.js adalah tool yang tepat untuk UI controller sederhana.
```

### Alternatif yang Ditolak

```
Phaser di kedua client
  DITOLAK — bundle size HP terlalu besar, performa buruk di device murah,
  dan HP siswa tidak memerlukan fitur game engine apapun.

Three.js sebagai alternatif Phaser di client-host
  DITOLAK — Three.js adalah 3D engine. SaingLy adalah game 2D top-down.
  Phaser 3 dirancang khusus untuk use case ini dan lebih appropriate.

Canvas API murni (tanpa Phaser)
  DITOLAK — Sprite management, tweens, collision detection semuanya harus
  diimplementasikan dari scratch. Phaser menyelesaikan semua ini dengan API
  yang sudah teruji. Tidak ada alasan untuk re-invent.

PixiJS sebagai alternatif Phaser
  DITOLAK — PixiJS adalah rendering engine saja, tidak ada physics/collision
  built-in. Phaser lebih lengkap untuk kebutuhan SaingLy.
```

### Konsekuensi

```
POSITIF:
  + Bundle size client-player <200KB (target tercapai)
  + Performa optimal di HP entry-level
  + Separation of concerns yang jelas: host = game display, player = controller
  + Kedua client bisa di-develop dan di-deploy secara independen

NEGATIF / TRADE-OFF:
  - Dua tech stack yang berbeda untuk dua client (React+Phaser vs React murni)
  - Developer harus memahami dua cara kerja yang berbeda
```

---

## ADR-004: Google Sheets sebagai CMS Soal

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Guru perlu cara untuk memasukkan dan mengelola bank soal tanpa bergantung
pada developer. Desain awal menggunakan file `questions.json` yang hardcoded
di dalam kode — artinya setiap update soal memerlukan code change dan deploy ulang.

### Masalah dengan JSON Hardcoded

```
1. GURU TIDAK BISA MANDIRI
   Guru tidak bisa mengubah soal tanpa akses ke repository dan kemampuan deploy.
   Ini membuat product adoption sangat tergantung pada availability developer.

2. TECHNICAL DEBT TERSTRUKTUR
   File JSON hardcoded hampir selalu berakhir sebagai permanent solution
   meski niatnya sementara. "Nanti saja diperbaiki" jarang terjadi.

3. TIDAK ADA VERSION HISTORY SOAL
   Tidak ada cara untuk melacak soal mana yang berhasil, mana yang perlu
   diperbaiki, atau mengembalikan versi sebelumnya.
```

### Keputusan

Gunakan **Google Sheets yang di-publish sebagai CSV** sebagai CMS soal.
Server mem-fetch dan mem-parse CSV saat game dimulai menggunakan **PapaParse**.

```
FLOW:
  1. Guru buat/edit Google Sheets dengan format kolom yang ditentukan
  2. Publish sheet sebagai CSV (File → Share → Publish to web → CSV)
  3. Masukkan URL CSV ke form SaingLy saat create room
  4. Server fetch + parse CSV → game siap
```

### Mengapa Google Sheets

```
1. GURU SUDAH FAMILIAR
   Google Sheets adalah tool yang sudah digunakan guru sehari-hari.
   Tidak ada learning curve baru.

2. BENAR-BENAR GRATIS
   Google Account = akses. Tidak ada tier berbayar untuk use case ini.

3. KOLABORASI BUILT-IN
   Guru bisa berbagi Sheets dengan guru lain untuk co-edit bank soal.
   Version history otomatis ada di Google Sheets.

4. ZERO INFRASTRUCTURE
   Tidak perlu setup CMS server, tidak perlu admin panel, tidak perlu
   authentication system untuk konten management.
```

### Alternatif yang Ditolak

```
JSON hardcoded (desain awal)
  DITOLAK — guru tidak bisa mandiri, technical debt, tidak ada version history.

Custom admin panel di SaingLy
  DITOLAK — memerlukan authentication system, UI yang kompleks, dan backend
  tambahan. Menambah scope yang jauh melebihi kebutuhan MVP.
  Bisa dipertimbangkan untuk V2.0+ setelah product-market fit terbukti.

Airtable sebagai CMS
  DITOLAK — free tier terbatas. Pricing tidak transparan untuk scale.
  Google Sheets lebih familiar dan lebih gratis.

Notion database
  DITOLAK — API Notion memerlukan auth token dan setup yang lebih kompleks.
  CSV export Notion tidak se-simple Google Sheets.

Supabase sebagai CMS soal
  DITOLAK — memerlukan interface untuk input data. Guru tidak bisa langsung
  edit database. Butuh admin panel yang belum ada.
```

### Konsekuensi

```
POSITIF:
  + Guru bisa edit soal kapanpun tanpa bergantung developer
  + Zero additional infrastructure cost
  + Version history otomatis
  + Bisa di-share antar guru

NEGATIF / TRADE-OFF:
  - Harus online saat fetch soal di awal sesi
    (mitigasi: cache soal di server memory setelah fetch pertama)
  - Format kolom Sheets harus persis benar — user error mungkin terjadi
    (mitigasi: validasi + error message yang jelas di UI)
  - Tidak bisa bekerja offline sama sekali
    (acceptable: game multiplayer pada dasarnya memerlukan internet)
```

### Schema Kolom yang Dikunci

```
Nama kolom ini TIDAK BOLEH diubah tanpa pertimbangan matang
karena akan breaking semua Sheets yang sudah dibuat guru:

  question | optionA | optionB | optionC | optionD |
  correct | explanation | difficulty | category | timeLimit
```

---

## ADR-005: Monorepo — Satu Repository, Tiga Package

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Proyek terdiri dari tiga komponen: server, client-host, client-player.
Pertanyaan: satu repository atau tiga repository terpisah?

### Keputusan

**Monorepo** — satu GitHub repository dengan tiga folder package terpisah
(`/server`, `/client-host`, `/client-player`) plus satu `/shared` folder.

### Alasan

```
1. SHARED TYPES MUDAH DIKELOLA
   Package /shared/types.ts diimport oleh ketiga komponen.
   Dalam monorepo: import langsung dengan relative path atau workspace alias.
   Dalam polyrepo: harus publish sebagai npm package atau gunakan git submodule.

2. ATOMIC COMMITS LINTAS KOMPONEN
   Satu perubahan yang mempengaruhi server + client bisa masuk dalam satu commit.
   Reviewer bisa melihat dampak perubahan secara keseluruhan dalam satu PR.

3. SATU CI/CD PIPELINE
   GitHub Actions bisa detect file yang berubah dan deploy hanya komponen
   yang relevan (deploy server jika /server berubah, deploy client jika
   /client-host atau /client-player berubah).

4. OVERHEAD MINIMAL
   Untuk tim kecil (1–3 developer), monorepo lebih sederhana dari polyrepo.
   Tidak perlu sync versi, tidak perlu manage multiple repo access.
```

### Alternatif yang Ditolak

```
Tiga repository terpisah
  DITOLAK — shared types menjadi masalah, atomic commits tidak mungkin,
  overhead pengelolaan lebih tinggi untuk tim kecil.

Nx / Turborepo monorepo tools
  DITOLAK — terlalu kompleks untuk scale proyek ini. Plain npm workspaces
  atau bahkan struktur folder sederhana sudah cukup untuk MVP.
```

---

## ADR-006: Shared Types sebagai Sumber Kebenaran Tunggal

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Server dan kedua client harus setuju tentang bentuk data yang dikirim
via Socket.io. Jika definisi tipe tidak sinkron, runtime mismatch terjadi
dan sangat sulit di-debug karena TypeScript tidak bisa cek lintas proses.

### Keputusan

Semua TypeScript types yang digunakan lintas komponen (Socket event payloads,
game entities, enums) didefinisikan di satu file: **`/shared/types.ts`**.
File ini di-import oleh server, client-host, dan client-player.

```
ATURAN:
  Jika tipe hanya dipakai di server → definisikan di server/src/types.ts
  Jika tipe dipakai lintas komponen → definisikan di shared/types.ts
  Jangan duplikasi definisi tipe di tempat berbeda
```

### Konsekuensi

```
POSITIF:
  + Perubahan tipe di shared/types.ts langsung menunjukkan semua
    tempat yang perlu diupdate (TypeScript compiler error)
  + Tidak ada runtime mismatch yang tersembunyi
  + Single source of truth yang mudah diaudit

NEGATIF / TRADE-OFF:
  - Perubahan di shared/types.ts adalah breaking change untuk semua komponen
  - Harus update server + kedua client secara bersamaan
  - (ini adalah trade-off yang dapat diterima)
```

---

## ADR-007: Server-Authoritative untuk Semua Logika Game

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Dalam game multiplayer, ada dua pilihan ekstrem: client-authoritative
(client memutuskan segalanya) atau server-authoritative (server memutuskan
segalanya). Sebagian besar game menggunakan pendekatan hybrid.

### Keputusan

SaingLy menggunakan **server-authoritative penuh** untuk semua keputusan
yang mempengaruhi outcome game.

```
SERVER YANG MEMUTUSKAN (semua ini):
  - Posisi semua pemain (server update 20Hz, broadcast ke display)
  - Kapan fase berubah (timer ada di server)
  - Apakah pemain ada di zona atau tidak (collision di server)
  - Berapa HP setiap pemain
  - Siapa yang menang
  - Kapan Pressure Round aktif

CLIENT HANYA BOLEH:
  - Mengirim input (joystick angle + force) ke server
  - Menampilkan state yang diterima dari server
  - Melakukan interpolasi visual (lerp) untuk smoothness display
  - Memberikan feedback UI lokal (joystick animasi, HP display)
```

### Mengapa Bukan Hybrid

```
KONTEKS PENDIDIKAN:
  Dalam kelas dengan 40 siswa, ada insentif yang nyata untuk cheating.
  Siswa yang tech-savvy bisa membuka browser console dan memodifikasi
  JavaScript yang berjalan di HP mereka.

  Jika posisi atau collision detection ada di client:
    → Siswa bisa teleport ke zona benar via console
    → Siswa bisa memalsukan waktu masuk zona
    → Integritas game runtuh

  Server-authoritative mencegah semua ini secara fundamental karena
  HP siswa tidak pernah dipercaya untuk kalkulasi apapun yang
  mempengaruhi outcome.

FAIRNESS:
  Dengan server sebagai satu-satunya hakim, semua pemain bermain dengan
  aturan yang sama persis. Tidak ada keuntungan dari HP yang lebih cepat
  atau koneksi yang lebih baik dalam hal validasi jawaban.
```

### Konsekuensi

```
POSITIF:
  + Cheat-resistant secara fundamental
  + Fairness terjamin: satu aturan untuk semua
  + Debugging lebih mudah: satu tempat untuk semua state

NEGATIF / TRADE-OFF:
  - Input lag terasa lebih tinggi (perlu round-trip ke server)
    Mitigasi: client-side prediction untuk visual feedback instan,
    tapi server tetap authority untuk keputusan final
  - Network dependency lebih tinggi
    Mitigasi: grace period 200ms (lihat ADR-019)
```

---

## ADR-008: Posisi Disinkronisasi 20 Hz, Bukan 60 Hz

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Seberapa sering server harus broadcast posisi semua pemain ke host display?
Trade-off: semakin tinggi frekuensi, semakin smooth visual, semakin besar
bandwidth dan CPU usage.

### Analisis

```
60 Hz (setiap 16ms):
  Bandwidth: 40 pemain × 30 bytes × 60 Hz = ~72 KB/s hanya untuk posisi
  CPU server: 60 kalkulasi physics per detik
  Visual: sangat smooth, setara game konsol
  Verdict: Overkill untuk game kuis. Bandwidth tidak perlu sebesar ini.

30 Hz (setiap 33ms):
  Bandwidth: ~36 KB/s
  Visual: smooth, hampir tidak ada perbedaan dengan 60Hz untuk game bertempo ini
  Verdict: Baik, tapi 20Hz sudah cukup untuk use case ini.

20 Hz (setiap 50ms):
  Bandwidth: ~24 KB/s — sangat ringan untuk WiFi sekolah
  CPU server: 20 kalkulasi per detik
  Visual: dengan interpolasi (lerp), pergerakan tetap terlihat smooth
  Verdict: OPTIMAL untuk SaingLy

10 Hz (setiap 100ms):
  Visual: mulai terlihat "choppy" bahkan dengan interpolasi
  Verdict: Terlalu rendah, pengalaman buruk.
```

### Keputusan

**20 Hz** (update setiap 50ms) dengan **linear interpolation (lerp)** di client-host
untuk menghaluskan pergerakan antar update.

### Konsekuensi

```
POSITIF:
  + Bandwidth sangat ringan (<30 KB/s untuk 40 pemain)
  + CPU server tidak terbebani
  + Dengan lerp: visual tetap smooth untuk pemain

NEGATIF / TRADE-OFF:
  - Ada delay maksimal 50ms antara input dan visual response
    (dapat diterima untuk game bertempo "berlari ke zona")
  - Implementasi lerp wajib di client-host, tidak boleh skip
```

---

## ADR-009: Zod untuk Validasi Semua Input Eksternal

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Server menerima data dari sumber eksternal yang tidak bisa dipercaya:
Socket.io events dari HP siswa, REST API calls, CSV dari Google Sheets.
Semua data ini berpotensi malformed, hilang, atau dimanipulasi.

### Keputusan

Gunakan **Zod** untuk mendefinisikan schema dan memvalidasi semua data
yang masuk ke server dari sumber eksternal.

```typescript
// PRINSIP: Setiap data yang masuk dari luar divalidasi dengan Zod
// sebelum digunakan oleh logika game.

// Contoh:
const PlayerInputSchema = z.object({
  angle: z.number().min(0).max(360),
  force: z.number().min(0).max(1.0),
  ts:    z.number().int().positive(),
})
```

### Mengapa Zod dan Bukan Alternatif Lain

```
Zod vs Joi:
  Zod adalah TypeScript-native, menghasilkan types secara otomatis dari schema.
  Dengan Zod, tidak perlu mendefinisikan interface dan schema secara terpisah.
  Joi adalah JavaScript-first dan tidak se-ergonomis untuk TypeScript codebase.

Zod vs io-ts:
  io-ts memiliki kurva belajar yang lebih curam.
  Zod memiliki API yang lebih intuitif dan dokumentasi yang lebih baik.

Zod vs manual validation:
  Manual validation rentan terhadap edge case yang terlewat.
  Zod memastikan setiap field divalidasi secara konsisten.
```

### Konsekuensi

```
POSITIF:
  + Type-safe secara otomatis (schema = type definition)
  + Error message yang jelas saat validasi gagal
  + Toleransi terhadap input yang slightly out of range
    (gunakan .min(-0.01).max(1.01) untuk float precision tolerance)

NEGATIF / TRADE-OFF:
  - Satu dependency tambahan (tapi ringan: ~10KB gzipped)
  - Setiap Socket event perlu schema definition
```

---

## ADR-010: In-Memory State untuk Game Rooms

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Di mana state game rooms (posisi pemain, HP, phase, dll) disimpan?
Opsi utama: in-memory (RAM server) atau database (Supabase/Redis).

### Keputusan

Game room state disimpan **in-memory** menggunakan `Map<string, GameRoom>`
di server Node.js. Tidak ada database yang terlibat untuk game state aktif.

### Alasan

```
1. LATENCY
   Akses database menambahkan latency yang tidak bisa diterima untuk
   game yang update state 20 kali per detik. In-memory: <1ms akses.

2. SIMPLICITY
   Tidak perlu ORM, tidak perlu migration, tidak perlu query optimization.
   Kompleksitas yang dihilangkan adalah kompleksitas yang tidak bisa error.

3. ACCEPTABLE RISK
   Jika server restart, game aktif hilang.
   TAPI: satu sesi game berlangsung 15–30 menit.
   Railway.app memiliki uptime >99.9%.
   Probabilitas restart saat sesi aktif: sangat rendah.
   Dampak jika terjadi: guru restart sesi baru (5 menit).
   Ini adalah trade-off yang dapat diterima untuk MVP.
```

### Batasan yang Harus Didokumentasikan di Kode

```typescript
class RoomRegistry {
  // ⚠️ IN-MEMORY ONLY
  // Semua rooms hilang saat server restart.
  // Ini adalah keputusan sadar (lihat ADR-010).
  //
  // Jika dibutuhkan persistence atau horizontal scaling:
  // → Ganti implementasi ini dengan Redis adapter
  // → Interface public (get/set/delete/list) tidak berubah
  private rooms = new Map<string, GameRoom>()
}
```

### Kondisi Migrasi ke Redis

```
Pertimbangkan migrasi ke Redis jika:
  - Perlu horizontal scaling (multiple server instances)
  - Sesi game berlangsung >1 jam (memori server terlalu lama digunakan)
  - SLA uptime sangat ketat (>99.99%)

Interface RoomRegistry sudah dirancang agar mudah diganti implementasinya
tanpa mengubah kode yang memanggilnya.
```

---

## ADR-011: Supabase Hanya untuk Analytics, Bukan Game State

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Supabase (PostgreSQL) tersedia di stack. Pertanyaan: apa yang disimpan di sana?

### Keputusan

Supabase **hanya** menyimpan data analytics pasca-sesi:
- Hasil sesi (siapa menang, berapa HP)
- Hasil per ronde (berapa yang benar/salah per soal)
- Hasil per pemain (untuk leaderboard post-game)

Supabase **tidak** digunakan untuk:
- Game state aktif (sudah diputuskan di ADR-010: in-memory)
- Session management (Socket.io menangani ini)
- Authentication (tidak ada user account di MVP)

### Alasan

```
Pemisahan ini mengikuti prinsip: tools yang tepat untuk job yang tepat.

Game state aktif:
  - Harus diakses <1ms → In-memory (ADR-010)
  - Berubah 20 kali per detik → Database terlalu lambat dan mahal

Analytics:
  - Hanya ditulis sekali (di akhir sesi)
  - Tidak perlu real-time access
  - Perlu persistence (tidak boleh hilang saat server restart)
  → Supabase adalah pilihan tepat
```

### Konsekuensi

```
POSITIF:
  + Game tidak bergantung pada availability Supabase saat bermain
  + Jika Supabase down: game tetap berjalan, hanya laporan yang tidak tersimpan
  + Query analytics sederhana dan tidak perlu optimasi kompleks

NEGATIF / TRADE-OFF:
  - Data analytics bisa hilang jika server restart SEBELUM sesi selesai
    (mitigasi: tulis ke Supabase secara incremental per ronde, bukan hanya
    di akhir sesi)
```

---

## ADR-012: Pressure Round, Bukan Sudden Death

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Desain awal menggunakan "Sudden Death Mode" untuk mencegah game berlangsung
terlalu lama: pemain kehilangan nyawa meskipun jawabannya benar jika tidak
cukup cepat berlari ke zona.

### Masalah Fundamental dengan Sudden Death

```
Sudden Death secara eksplisit menghukum jawaban yang BENAR.
Dalam konteks pendidikan, ini adalah kontradiksi yang tidak bisa diterima:

  Siswa A tahu jawaban yang benar.
  Siswa A sudah di zona yang benar.
  Tapi HP Siswa A lag 100ms lebih lambat dari HP Siswa B.
  Siswa A kehilangan nyawa.

  Ini bukan game yang adil. Ini menghukum kondisi hardware, bukan pengetahuan.

Dampak per dimensi:
  Pedagogis  → Memutus koneksi antara "tahu" dan "reward"
  Keadilan   → Siswa dengan HP murah dihukum dua kali
  Inklusif   → Siswa dengan gangguan motorik dihukum tidak proporsional
  Motivasi   → Frustrasi karena kalah meski benar merusak motivasi belajar
```

### Keputusan

Ganti Sudden Death dengan **Pressure Round**:

```
PRESSURE ROUND RULES:
  - Waktu Scramble: 5 detik (dipersingkat dari 12 detik)
  - Jawaban BENAR: tetap aman, tidak ada hukuman kecepatan
  - Jawaban SALAH: -2 HP (bukan -1 HP seperti ronde biasa)
  - Tidak masuk zona: -1 HP
  - Visual: border arena berubah merah, efek audio lebih intens

PRINSIP: Tekanan datang dari konsekuensi yang lebih besar atas kesalahan,
BUKAN dari hukuman atas jawaban yang benar.
```

### Konsekuensi

```
POSITIF:
  + Pengetahuan yang benar selalu di-reward
  + Tetap menciptakan tekanan dan urgency (waktu lebih singkat)
  + Fair untuk semua perangkat dan kemampuan motorik
  + Secara pedagogis integritas terjaga

NEGATIF / TRADE-OFF:
  - Sedikit kurang "extreme" dari Sudden Death dari perspektif entertainment
    (tapi ini trade-off yang dengan senang hati diterima)
```

---

## ADR-013: Tap Mode sebagai Alternatif Joystick

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Virtual joystick (nipple.js) mengharuskan pemain melakukan drag gesture.
Ini berpotensi bermasalah untuk:
- Siswa dengan keterbatasan motorik
- HP dengan touchscreen yang tidak responsif
- Preferensi personal

### Keputusan

Sediakan **Tap Mode** sebagai mode alternatif yang bisa diaktifkan pemain:

```
TAP MODE:
  4 tombol besar (atau 2 untuk Benar/Salah) yang menampilkan pilihan jawaban
  Tap zona = karakter bergerak otomatis ke tengah zona tersebut
  Kecepatan gerakan: identik dengan joystick force = 0.8
  Target ukuran minimum: 60×60px (WCAG touch target)
```

### Konsekuensi

```
POSITIF:
  + Inklusif untuk berbagai kemampuan motorik
  + Fallback untuk HP dengan touchscreen kurang responsif
  + Pilihan lebih mudah untuk siswa yang tidak familiar dengan joystick

NEGATIF / TRADE-OFF:
  - Lebih sedikit kontrol posisi yang presisi dibanding joystick
    (tapi cukup untuk kebutuhan game: berlari ke salah satu dari 4 zona)
  - Sedikit lebih banyak implementasi UI
```

---

## ADR-014: Game Config Terpusat, Tidak Ada Magic Numbers

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Game memiliki banyak konstanta yang bisa berubah: durasi timer, kecepatan
pemain, jumlah HP, threshold Pressure Round, dll. Di mana konstanta ini
harus didefinisikan?

### Keputusan

Semua konstanta game yang bisa berubah atau yang mempengaruhi gameplay
didefinisikan di satu file: **`/server/src/config/game.config.ts`**.

```
ATURAN:
  Tidak ada angka literal yang terkait gameplay di luar file ini.
  Contoh yang DILARANG di luar game.config.ts:
    if (room.players.size <= 5)          ← magic number
    setTimeout(callback, 12000)          ← magic number
    player.speed = 200 * force * 0.05   ← magic numbers

  Contoh yang BENAR:
    if (room.players.size <= GAME_CONFIG.PRESSURE_ROUND_TRIGGER_HP)
    setTimeout(callback, GAME_CONFIG.SCRAMBLE_DEFAULT_DURATION)
```

### Konsekuensi

```
POSITIF:
  + Balancing mudah: ubah satu file, semua berubah
  + Mudah di-audit: semua tuning parameters ada di satu tempat
  + Tidak ada "magic number" yang tersembunyi di tengah logika

NEGATIF / TRADE-OFF:
  - Satu file tambahan yang harus di-import di mana-mana
  - Perlu disiplin untuk tidak hardcode di tempat lain
```

---

## ADR-015: React sebagai Shell, Phaser sebagai Isolated Canvas

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

client-host menggunakan React untuk UI (menu, lobby, leaderboard) dan Phaser
untuk game arena. Kedua sistem punya cara kerja yang berbeda fundamental:
React menggunakan Virtual DOM + state, Phaser menggunakan imperative canvas
+ game loop. Mengintegrasikan keduanya memerlukan strategi yang hati-hati.

### Keputusan

**React sebagai shell, Phaser sebagai isolated canvas.**

```
POLA IMPLEMENTASI:

React bertanggung jawab untuk:
  - Routing antar halaman (Lobby, Game, EndGame)
  - UI di luar canvas (timer overlay, soal text, HP display di header)
  - State management aplikasi (current page, session info)

Phaser bertanggung jawab untuk:
  - Semua yang terjadi di dalam canvas (sprite, animasi, zona)
  - Game loop 60fps
  - Input dari dalam arena (tidak ada di SaingLy karena input dari HP)

Komunikasi React ↔ Phaser:
  - Melalui EventEmitter (bukan React state atau props)
  - React emit event ke Phaser saat ada data baru dari server
  - Phaser emit event ke React saat ada interaksi di canvas yang perlu
    mempengaruhi UI luar (misal: animasi selesai)
```

### Mengapa EventEmitter, Bukan React State

```
Jika Phaser dipanggil dari React state/props:
  → React re-render bisa terjadi di tengah Phaser game loop
  → Phaser game instance bisa ter-unmount dan remount
  → Memory leak jika destroy tidak dipanggil dengan benar

EventEmitter adalah decoupling layer yang bersih:
  → Phaser tidak tahu tentang React
  → React tidak tahu tentang internals Phaser
  → Komunikasi satu arah yang predictable
```

### Konsekuensi

```
POSITIF:
  + Tidak ada konflik React lifecycle vs Phaser game loop
  + Masing-masing sistem bekerja dalam domain-nya
  + Phaser instance stabil sepanjang sesi game

NEGATIF / TRADE-OFF:
  - Pattern ini tidak standard, perlu dokumentasi yang baik
  - Developer baru mungkin butuh waktu memahami cara kerjanya
  - Lihat juga ADR-016 untuk detail EventEmitter bridge
```

---

## ADR-016: EventEmitter sebagai Bridge Phaser ↔ React

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Keputusan

Buat satu instance `EventEmitter` yang di-inject ke Phaser scene
dan tersedia di React context. Ini adalah satu-satunya channel komunikasi
antara Phaser dan React.

```typescript
// Contoh penggunaan:

// Di React (saat menerima data dari server):
eventBus.emit('game:judgment', judgmentData)

// Di Phaser Scene (menerima event dari React):
this.eventBus.on('game:judgment', (data: JudgmentResult) => {
  this.playExplosionAnimation(data.wrongZone)
})

// Phaser → React (untuk update UI luar arena):
this.eventBus.emit('animation:explosionComplete')
// React mendengarkan ini untuk menampilkan post-explanation overlay
```

---

## ADR-017: NPC Decoy sebagai Anti-Cheat Visual

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Blind Phase (menyembunyikan sprite pemain lain) adalah anti-cheat utama
untuk mencegah pemain mengikuti kerumunan di layar digital.
Namun Blind Phase tidak efektif untuk contek fisik (menoleh ke teman).
Selain itu, layar proyektor tetap menampilkan zona mana yang mulai ramai
di frame pertama sebelum sprite di-invisible-kan.

### Keputusan

Tambahkan **4–8 NPC Decoy** yang muncul saat Blind Phase dimulai.
NPC bergerak ke zona acak dengan kecepatan acak, terlihat oleh semua orang.

```
EFEK ANTI-CHEAT:
  1. Pemain yang melihat layar proyektor tidak bisa membedakan mana
     karakter manusia dan mana NPC palsu
  2. Bahkan jika ada karakter yang bergerak ke zona tertentu, mungkin
     itu adalah NPC bukan pemain yang tahu jawabannya
  3. Mengurangi nilai informasi dari "melihat kerumunan di proyektor"
     dari ~70% ke ~30% (karena setengah atau lebih bisa jadi NPC)
```

### Alternatif yang Ditolak

```
Blind Phase saja (tanpa NPC)
  TIDAK CUKUP — layar proyektor masih menampilkan pergerakan karakter
  di frame pertama. Informasi posisi awal tetap bocor.

Zone randomization saja
  TIDAK CUKUP — pemain masih bisa melihat ke mana teman mereka berlari
  secara fisik (menoleh ke samping).

Lock semua karakter selama Scramble
  DITOLAK — menghilangkan elemen pergerakan yang merupakan core mechanic.
```

### Konsekuensi

```
POSITIF:
  + Mengurangi efektivitas contek via proyektor
  + Menambah elemen ketidakpastian yang menarik secara visual
  + Mudah diimplementasikan (NPC adalah Phaser sprite sederhana)

NEGATIF / TRADE-OFF:
  - Contek fisik (menoleh ke teman) tetap tidak bisa dicegah 100%
    (ini adalah keterbatasan fundamental yang diterima)
  - 4–8 sprite tambahan per ronde (dampak performa: dapat diabaikan)
```

---

## ADR-018: Zona Menggunakan Warna + Simbol, Bukan Warna Saja

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Zona jawaban awalnya dibedakan hanya berdasarkan warna (Merah, Biru, Hijau, Kuning).
Ini bermasalah untuk pemain dengan color blindness — terutama red-green color blindness
yang merupakan jenis paling umum (~8% laki-laki).

### Keputusan

Setiap zona memiliki **dua identifier visual**: warna + simbol geometrik unik.

```
ZONA A (NW): Warna Merah   + Simbol ▲ (segitiga)
ZONA B (NE): Warna Biru    + Simbol ■ (kotak)
ZONA C (SW): Warna Hijau   + Simbol ● (lingkaran)
ZONA D (SE): Warna Kuning  + Simbol ◆ (berlian)

ATURAN: Tidak ada informasi yang disampaikan HANYA melalui warna.
Simbol harus selalu visible dan cukup besar untuk dibaca dari jauh.
```

### Konsekuensi

```
POSITIF:
  + Accessible untuk pemain dengan color blindness
  + Memenuhi WCAG guideline "don't use color as the only visual means"
  + Simbol juga membantu pembedaan di proyektor dengan kualitas warna rendah

NEGATIF / TRADE-OFF:
  - UI sedikit lebih padat (teks + simbol + warna)
  - Perlu pastikan simbol cukup besar untuk terlihat dari tempat duduk belakang
```

---

## ADR-019: Grace Period 200ms Setelah Lockdown

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Saat LOCKDOWN terjadi (Scramble phase berakhir), server harus memutuskan
posisi final setiap pemain. Masalah: pemain dengan koneksi lambat mungkin
mengirim input terakhir yang tiba di server setelah timestamp LOCKDOWN.

### Keputusan

Server menerima input pemain hingga **200ms setelah timestamp LOCKDOWN** sebelum
melakukan collision detection final.

```
ALASAN:
  Input yang "terlambat" 200ms hampir selalu bukan karena pemain curang,
  tapi karena latency jaringan yang di luar kendali mereka.

  Hukuman untuk input yang terlambat karena koneksi buruk adalah
  ketidakadilan teknis yang bertentangan dengan prinsip fairness SaingLy.

  200ms adalah nilai yang:
  - Cukup untuk mengakomodasi latency jaringan wajar di sekolah
  - Tidak cukup besar untuk memberikan keuntungan yang berarti
    (gerakan 200ms = 40px pada kecepatan maximum, tidak mengubah zona)
```

### Konsekuensi

```
POSITIF:
  + Pemain dengan koneksi lambat tidak dihukum secara tidak adil
  + Gameplay lebih fair untuk semua kondisi jaringan

NEGATIF / TRADE-OFF:
  - Ada "jendela" 200ms di mana game secara teknis sudah lockdown
    tapi masih menerima input
  - Sedikit mengurangi presisi timing (dapat diterima)
```

---

## ADR-020: Second Chance Mechanic sebagai Learning Tool

```
Status  : ✅ Accepted
Tanggal : Pre-MVP (dibuat saat desain awal)
```

### Konteks

Pemain yang HP-nya habis menjadi Ghost dan tidak bisa lagi mempengaruhi game.
Tanpa mekanisme khusus, mereka memiliki zero incentive untuk tetap engage
dengan materi soal.

### Keputusan

Implementasikan **Second Chance**: pemain yang baru saja menjadi Ghost
mendapat kesempatan menjawab soal yang sama langsung di HP mereka.

```
FLOW:
  1. HP pemain baru mencapai 0 → menjadi Ghost
  2. Soal yang baru saja salah dijawab muncul di HP mereka
  3. Pemain menjawab dengan tap A/B/C/D (8 detik)
  4. BENAR → HP = 1, respawn di tengah arena
  5. SALAH / TIMEOUT → tetap Ghost

BATASAN:
  - Hanya bisa digunakan 1x per game per pemain
  - Tidak bisa digunakan di Pressure Round (terlalu singkat)
  - Bisa dimatikan host via settings
```

### Nilai Pedagogis

```
Second Chance menciptakan kondisi pembelajaran optimal:
  - Pemain yang salah mendapat koreksi langsung
  - Mereka termotivasi untuk berpikir ulang karena ada reward nyata
  - Spaced repetition effect: soal yang sama muncul dua kali
    dengan jeda singkat → konsolidasi memori lebih baik

Ini bukan hanya mechanic entertainment — ini adalah
intentional learning design.
```

### Konsekuensi

```
POSITIF:
  + Comeback mechanic yang membuat game tetap exciting
  + Pemain eliminasi tetap engage dengan materi
  + Nilai edukatif yang terukur
  + Ghost mode lebih bermakna

NEGATIF / TRADE-OFF:
  - Sedikit lebih kompleks untuk diimplementasikan
  - Edge case: bagaimana jika server sudah lanjut ke ronde berikutnya?
    (solusi: Second Chance hanya valid selama POST_EXPLANATION phase)
```

---

## Template ADR Baru

```
Salin template ini setiap kali membuat ADR baru.
Beri nomor ADR secara berurutan.
Tambahkan ke tabel di bagian atas dokumen.
```

---

## ADR-XXX: [Judul Keputusan]

```
Status  : 💬 Proposed / ✅ Accepted
Tanggal : [DD/MM/YYYY]
Diusulkan oleh: [nama / "AI Agent sesi [tanggal]"]
```

### Konteks

*Jelaskan situasi yang membutuhkan keputusan ini.
Apa yang sedang dicoba diselesaikan? Mengapa ini menjadi pertanyaan?*

### Masalah / Driving Force

```
*Apa yang tidak bekerja atau tidak optimal dengan kondisi saat ini?
Sertakan data atau observasi konkret jika ada.*
```

### Keputusan

*Apa yang diputuskan? Sesimpel dan sejelas mungkin.*

### Alternatif yang Ditolak

```
[Alternatif 1]
  DITOLAK — [alasan spesifik]

[Alternatif 2]
  DITOLAK — [alasan spesifik]
```

### Konsekuensi

```
POSITIF:
  + [manfaat yang diharapkan]

NEGATIF / TRADE-OFF:
  - [biaya atau risiko yang diterima]
```

### Kondisi Tinjauan Ulang

```
Tinjau ulang keputusan ini jika:
  - [kondisi yang akan membuat keputusan ini tidak lagi optimal]
```

---

```
══════════════════════════════════════════════════════════════════
  TENTANG DOKUMEN INI

  ADR bukan tentang keputusan yang sempurna.
  ADR adalah tentang keputusan yang sadar — yang dibuat dengan
  mempertimbangkan alternatif dan menerima trade-off-nya.

  Keputusan yang tidak terdokumentasikan adalah utang pengetahuan
  yang akan dibayar mahal ketika seseorang (atau AI agent) mencoba
  memahami mengapa sesuatu dibangun dengan cara tertentu.

  Setiap keputusan besar yang dibuat selama development
  wajib ditambahkan ke dokumen ini.
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  ADR.md v1.0
```