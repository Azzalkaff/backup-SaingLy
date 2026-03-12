# CONTENT_GUIDE.md
## SaingLy — Panduan Membuat Bank Soal untuk Guru

> **Untuk Siapa Dokumen Ini?**
> Guru, dosen, atau trainer yang ingin membuat bank soal untuk Brainy Royale.
> Tidak perlu kemampuan teknis. Cukup bisa menggunakan Google Sheets.

---

## Langkah Cepat (5 Menit)

```
1. Buka Google Sheets (sheets.google.com)
2. Buat spreadsheet baru
3. Buat header di baris pertama (lihat format di bawah)
4. Isi soal mulai dari baris kedua
5. Publish sebagai CSV:
     File → Share → Publish to web → Pilih "Sheet1" → Format: CSV → Publish
6. Copy URL yang muncul
7. Paste URL tersebut di SaingLy saat membuat room
```

---

## Format Kolom (WAJIB)

Header di baris pertama harus **persis** seperti ini (case-sensitive):

| Kolom | Nama Header | Wajib? | Contoh Isi |
|---|---|---|---|
| A | `question` | ✅ Wajib | Siapa presiden pertama Indonesia? |
| B | `optionA` | ✅ Wajib | Soekarno |
| C | `optionB` | ✅ Wajib | Soeharto |
| D | `optionC` | ✅ Wajib | Habibie |
| E | `optionD` | ✅ Wajib | Megawati |
| F | `correct` | ✅ Wajib | A |
| G | `explanation` | ✅ Wajib | Ir. Soekarno memproklamasikan kemerdekaan pada 17 Agustus 1945 |
| H | `difficulty` | ⭐ Opsional | easy / medium / hard |
| I | `category` | ⭐ Opsional | Sejarah |
| J | `timeLimit` | ⭐ Opsional | 15 (dalam detik, override default 12 detik) |

---

## Contoh Isi Spreadsheet

```
| question                              | optionA    | optionB   | optionC   | optionD   | correct | explanation                          | difficulty | category |
|---------------------------------------|------------|-----------|-----------|-----------|---------|--------------------------------------|-----------|----------|
| Siapa presiden pertama Indonesia?     | Soekarno   | Soeharto  | Habibie   | Megawati  | A       | Soekarno memproklamasikan kemerdekaan| easy      | Sejarah  |
| Rumus luas lingkaran?                 | πr         | πr²       | 2πr       | πd        | B       | Luas = π × r² (r = jari-jari)       | medium    | Matematika|
| Organ manusia yang memproduksi insulin| Hati       | Ginjal    | Pankreas  | Lambung   | C       | Sel beta di pankreas memproduksi insulin | medium | Biologi  |
| H2O adalah rumus kimia dari...        | Garam      | Gula      | Cuka      | Air       | D       | H2O = 2 atom Hidrogen + 1 atom Oksigen | easy   | Kimia    |
```

---

## Aturan Pengisian

### Kolom `correct`

```
Isi dengan SATU huruf kapital: A, B, C, atau D
Huruf ini menunjukkan pilihan jawaban yang BENAR.

✅ BENAR: A, B, C, D
❌ SALAH: a, b, c, d, "A", Soekarno, 1, benar
```

### Kolom `explanation`

```
Penjelasan singkat MENGAPA jawaban tersebut benar.
Maksimal 150 karakter (agar muat di layar)

✅ BAIK: "Soekarno memproklamasikan kemerdekaan pada 17 Agustus 1945"
❌ TERLALU PANJANG: "Ir. Soekarno, lahir di Blitar pada tanggal 6 Juni 1901, adalah..."
❌ TIDAK MEMBANTU: "Karena jawabannya A"
```

### Kolom `difficulty`

```
Isi dengan salah satu: easy, medium, hard
Huruf kecil semua.

Panduan:
  easy   → >70% siswa bisa menjawab benar
  medium → 40-70% siswa bisa menjawab benar
  hard   → <40% siswa bisa menjawab benar

Jika tidak diisi, default: medium
```

### Kolom `timeLimit`

```
Isi dengan angka (dalam detik). Override waktu scramble default (12 detik).

Panduan:
  Soal mudah     → 8-10 detik (lebih cepat, lebih seru)
  Soal standar   → 12 detik (default)
  Soal sulit     → 15-20 detik (beri waktu berpikir)

Jika tidak diisi, default: 12 detik
```

---

## Soal Benar/Salah (2 Opsi)

Untuk soal Benar/Salah, tetap isi 4 kolom option tapi **kosongkan C dan D**:

```
| question                        | optionA | optionB | optionC | optionD | correct |
|---------------------------------|---------|---------|---------|---------|---------|
| Matahari berputar mengelilingi bumi | Benar  | Salah   |         |         | B       |
```

Saat game berjalan, arena akan otomatis menggunakan layout 2 zona (kiri/kanan)
bukan 4 kuadran jika optionC dan optionD kosong.

---

## Kesalahan Umum & Cara Menghindari

### ❌ Sheet Tidak Bisa Diakses

```
MASALAH: Muncul error "Tidak bisa mengakses Google Sheets"
SOLUSI:
  1. Pastikan sheet sudah di-Publish (bukan hanya di-Share)
     File → Share → Publish to web → Publish
  2. Pastikan format output = CSV (bukan HTML)
  3. Pastikan URL yang di-copy adalah URL *Publish*, bukan URL biasa
     
     URL PUBLISH (BENAR):
     https://docs.google.com/spreadsheets/d/e/2PACX.../pub?output=csv
     
     URL BIASA (SALAH):
     https://docs.google.com/spreadsheets/d/1AbC.../edit?usp=sharing
```

### ❌ Nama Kolom Salah

```
MASALAH: Muncul error "Kolom X tidak ditemukan"
SOLUSI: Pastikan header PERSIS seperti format di atas
  ✅ question (huruf kecil semua)
  ❌ Question, QUESTION, Pertanyaan, soal
```

### ❌ Jawaban Tidak Valid

```
MASALAH: Muncul error "Kolom 'correct' harus berisi A, B, C, atau D"
SOLUSI: Pastikan isi kolom correct HANYA huruf kapital A/B/C/D
  ✅ A
  ❌ a, "A", Soekarno, 1, correct
```

### ❌ Soal Kosong / Baris Kosong

```
MASALAH: Game memuat lebih banyak/sedikit soal dari yang diharapkan
SOLUSI:
  - Hapus baris kosong di tengah spreadsheet
  - Pastikan tidak ada baris yang hanya berisi spasi
  - Hitung: jumlah soal = jumlah baris data (tidak termasuk header)
```

---

## Tips Membuat Soal yang Bagus untuk Brainy Royale

```
1. VARIASI DIFFICULTY
   Campurkan easy/medium/hard agar game tidak terlalu mudah atau frustrating.
   Rasio yang direkomendasikan: 30% easy, 50% medium, 20% hard

2. PENJELASAN YANG EDUKATIF
   Kolom explanation adalah momen belajar. Manfaatkan.
   Jangan hanya tulis "Jawaban benar: A" — jelaskan MENGAPA.

3. DISTRACTOR YANG MASUK AKAL
   Pilihan jawaban salah harus terlihat meyakinkan.
   ✅ BAGUS: "Siapa penemu telepon? Bell / Edison / Tesla / Marconi"
   ❌ BURUK: "Siapa penemu telepon? Bell / Kucing / Meja / 42"

4. JUMLAH SOAL
   Minimum: 5 soal (untuk sesi pendek ~10 menit)
   Ideal: 10-15 soal (untuk sesi standar 20-30 menit)
   Maksimum: 20 soal (perhatikan durasi total)
   
5. UJI COBA SENDIRI
   Sebelum digunakan di kelas, baca semua soal dan pastikan:
   - Tidak ada typo
   - Jawaban benar memang benar
   - Penjelasan membantu memahami konsep
```

---

```
══════════════════════════════════════════════════════════════════
  DOKUMEN INI UNTUK GURU

  Jika ada kesulitan dalam membuat bank soal,
  hubungi tim SaingLy untuk bantuan.

  Template Google Sheets yang sudah siap pakai:
  → [URL akan ditambahkan setelah template dibuat]
══════════════════════════════════════════════════════════════════

  SaingLy — "Belajar Lebih Seru, Bersaing Lebih Nyata"
  CONTENT_GUIDE.md v1.0
```
