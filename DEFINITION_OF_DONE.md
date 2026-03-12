# DEFINITION_OF_DONE.md
## SaingLy — Kriteria "Selesai" per Sprint & per Fitur

> **Cara Pakai Dokumen Ini**
> Sebelum menyatakan task atau sprint "selesai", cek dokumen ini.
> Setiap item harus terpenuhi. Tidak ada pengecualian tanpa konfirmasi pemilik proyek.

---

## Definisi Umum: Kapan Sebuah Task "Selesai"?

```
Sebuah task dianggap SELESAI jika memenuhi SEMUA kriteria berikut:

KODE:
  [x] TypeScript: tidak ada error saat `npm run typecheck`
  [x] ESLint: tidak ada warning saat `npm run lint`
  [x] Tidak ada console.log debugging yang tertinggal
  [x] Tidak ada TODO/FIXME yang belum diselesaikan dalam scope task
  [x] Tidak ada kode yang di-comment-out
  [x] Semua konstanta gameplay dari game.config.ts (bukan magic number)
  [x] Semua input dari luar divalidasi dengan Zod
  [x] Setiap fungsi public/exported memiliki JSDoc

ARSITEKTUR:
  [x] Tidak ada circular dependency baru
  [x] Server tidak mempercayai kalkulasi dari client
  [x] Types lintas komponen ada di shared/types.ts
  [x] Socket event names konsisten dengan spec
  [x] Tidak ada credentials/API key yang hardcoded

DOKUMENTASI:
  [x] SPRINT_HANDOFF.md diupdate
  [x] ADR.md diupdate jika ada keputusan arsitektur baru
  [x] ERROR_PLAYBOOK.md diupdate jika ada bug yang ditemukan

Jika ada kriteria yang TIDAK bisa dipenuhi dengan alasan valid,
dokumentasikan alasannya di SPRINT_HANDOFF.md dan konfirmasi ke pemilik proyek.
```

---

## Definition of Done per Sprint

> Detail task per sprint ada di SAINGLY_MASTER_DOCUMENT.md → Bagian 13.
> Di bawah ini hanya kriteria "selesai" yang harus terpenuhi.

---

### Sprint 0: Foundation — Koneksi Dasar

```
SELESAI jika:
  [ ] Scan QR → masuk nama → nama muncul di layar host
  [ ] Deploy berjalan otomatis setiap git push
  [ ] 5 HP bisa join bersamaan ke 1 room tanpa error
  [ ] Server, client-host, dan client-player bisa dijalankan lokal secara bersamaan
  [ ] shared/types.ts sudah di-import oleh ketiga package
```

### Sprint 1: Google Sheets CMS

```
SELESAI jika:
  [ ] Masukkan URL Sheets valid → "X soal berhasil dimuat"
  [ ] Masukkan URL invalid → pesan error yang jelas dan user-friendly
  [ ] Kolom yang hilang di Sheets → pesan error spesifik (kolom mana yang hilang)
  [ ] Sheets yang private → pesan error yang menjelaskan cara mempublikasikan
```

### Sprint 2: Phaser Arena & Movement

```
SELESAI jika:
  [ ] Joystick di HP → karakter bergerak smooth di host display
  [ ] 20 pemain bersamaan: tidak ada lag terlihat
  [ ] Karakter tidak bisa keluar batas arena
  [ ] Tap Mode berfungsi sebagai alternatif joystick
  [ ] Lerp interpolation aktif (pergerakan smooth antara position updates)
```

### Sprint 3: Game State Machine

```
SELESAI jika:
  [ ] 1 ronde penuh berjalan otomatis: READ → COMMIT → SCRAMBLE → LOCKDOWN → JUDGMENT → POST
  [ ] Pemain yang salah/tidak masuk zona kehilangan HP
  [ ] Blind phase berfungsi (sprite hidden di host display)
  [ ] NPC Decoy muncul dan bergerak acak saat Scramble
  [ ] Timer countdown visible di host display dan client-player
  [ ] Phase change di-broadcast ke semua client
```

### Sprint 4: HP System & Ghost Mode

```
SELESAI jika:
  [ ] Pemain dengan 0 HP menjadi ghost visual (transparan)
  [ ] Ghost tidak bisa masuk zona (server-side enforcement)
  [ ] Ghost Leaderboard menampilkan jarak
  [ ] Second Chance berfungsi (respawn setelah jawab benar)
  [ ] HP display di client-player update real-time
  [ ] Vibrate trigger saat HP berkurang
```

### Sprint 5: Pressure Round & Balancing

```
SELESAI jika:
  [ ] Pressure Round aktif otomatis saat pemain ≤5 atau soal ≤3
  [ ] Visual cue Pressure Round visible (border merah)
  [ ] Zona posisi berbeda tiap ronde (Zone Shuffle)
  [ ] Commitment Lock 3 detik berfungsi (tidak bisa masuk zona)
  [ ] Speed cap 200px/detik enforced oleh server
  [ ] Safe zone buffer 15px aktif
```

### Sprint 6: Post-Game & Analytics

```
SELESAI jika:
  [ ] Data sesi tersimpan di Supabase setelah game berakhir
  [ ] Laporan tampil di host display setelah game selesai
  [ ] Soal bermasalah (<40% benar) di-flag di laporan
  [ ] CSV berhasil di-download dengan format yang benar
  [ ] Post-explanation overlay tampil setelah setiap ronde (5 detik)
```

### Sprint 7: UI Polish & Accessibility

```
SELESAI jika:
  [ ] Design system SaingLy diterapkan (warna brand, font)
  [ ] Animasi zona (explode/glow) berfungsi
  [ ] Sound effects aktif (countdown, explosion, victory)
  [ ] Simbol zona (▲ ■ ● ◆) visible dan jelas
  [ ] Color blindness test: zona bisa dibedakan tanpa warna
  [ ] Responsive di berbagai ukuran HP (320px - 428px width)
  [ ] Demo-able dengan 10 pemain tanpa crash
```

### Sprint 8: Load Testing & Deploy

```
SELESAI jika:
  [ ] 40 pemain bersamaan: latency <300ms, no crash dalam 20 menit
  [ ] Deployment pipeline auto (push → deploy) berfungsi
  [ ] Environment variables terpisah: dev / staging / production
  [ ] README.md lengkap di repository
  [ ] Dokumentasi guru tersedia: cara membuat Google Sheets soal
  [ ] Pre-demo checklist (Bagian 15 Master Doc) semua terpenuhi
```

---

## Kapan Sprint Dianggap "Selesai"?

```
Sprint SELESAI jika:
  1. SEMUA task di sprint tersebut memenuhi Definition of Done
  2. Entry SPRINT_HANDOFF.md ditulis untuk sprint tersebut
  3. Tidak ada bug TERBUKA (🔴) yang terkait sprint ini
     (bug bisa di-defer ke sprint berikutnya HANYA dengan konfirmasi)
  4. Pemilik proyek sudah mereview dan menyetujui output sprint

Sprint yang dideklarasikan "selesai" tapi gagal di review
harus kembali ke status 🟡 (dalam progress).
```

---

```
══════════════════════════════════════════════════════════════════
  PRINSIP

  "Selesai" bukan berarti "berjalan". "Selesai" berarti:
  - Berjalan
  - Ditest
  - Didokumentasikan
  - Siap di-deploy

  Setengah selesai = belum selesai.
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  DEFINITION_OF_DONE.md v1.0
```
