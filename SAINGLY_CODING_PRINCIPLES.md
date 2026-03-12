# SAINGLY — PRINSIP PENGEMBANGAN KODE
> **Lampiran Teknis: Coding Principles & Engineering Philosophy**
> Dokumen ini adalah kelanjutan dari SAINGLY_MASTER_DOCUMENT.md
> Dibaca bersama dokumen master sebelum menulis satu baris kode pun.

---

```
⚠️  CATATAN KRITIS
Prinsip di dokumen ini bukan dogma. Setiap prinsip disertai:
  [✓] Mengapa prinsip ini penting untuk SaingLy secara spesifik
  [⚠] Di mana prinsip ini bisa menjadi kontraproduktif jika diterapkan buta
  [→] Cara penerapan yang kontekstual dan proporsional

Tujuannya bukan kesempurnaan teoritis — tujuannya adalah
kode yang bisa di-maintain, di-debug, dan di-extend oleh
developer berikutnya (atau AI agent berikutnya).
```

---

## DAFTAR ISI

| No | Pilar | Prinsip |
|---|---|---|
| 1 | [Kejelasan](#1-pilar-kejelasan-clarity-first) | Code as Communication |
| 2 | [Keandalan](#2-pilar-keandalan-reliability) | Defensive by Default |
| 3 | [Keadilan Teknis](#3-pilar-keadilan-teknis-technical-fairness) | No Player Left Behind by Code |
| 4 | [Keterpeliharaan](#4-pilar-keterpeliharaan-maintainability) | Future-Self Kindness |
| 5 | [Performa](#5-pilar-performa-performance) | Fast Enough, Not Perfect |
| 6 | [Keamanan](#6-pilar-keamanan-security) | Server is the Judge |
| 7 | [Skalabilitas](#7-pilar-skalabilitas-scalability) | Design for 10x, Build for 1x |
| 8 | [Pengalaman Developer](#8-pilar-pengalaman-developer-dx) | Happy Dev, Better Product |
| 9 | [Pengalaman Pengguna via Kode](#9-pilar-ux-via-kode) | Code that Feels |
| 10 | [Etika Teknis](#10-pilar-etika-teknis) | Technology with Conscience |

---

## 1. Pilar Kejelasan: *Clarity First*

### Prinsip 1.1 — Kode adalah Komunikasi, Bukan Sihir

```
DEFINISI:
Kode yang baik bisa dibaca seperti prosa. Siapapun yang membaca
fungsi kamu harus langsung mengerti APA yang dilakukan, MENGAPA
dilakukan, dan APA konsekuensinya — tanpa harus menjalankannya.
```

**Penerapan di SaingLy:**

```typescript
// ❌ BURUK — Sihir tanpa penjelasan
function upd(p: any, v: {a: number, f: number}) {
  const s = 200 * v.f * 0.05
  p.x = Math.max(20, Math.min(1180, p.x + Math.cos(v.a * Math.PI / 180) * s))
  p.y = Math.max(20, Math.min(880, p.y - Math.sin(v.a * Math.PI / 180) * s))
}

// ✅ BAIK — Komunikatif dan dapat diaudit
/**
 * Memperbarui posisi pemain berdasarkan input joystick.
 * Kecepatan di-cap 200px/detik untuk fairness antar device.
 * @param player - State pemain yang akan diperbarui (mutasi langsung)
 * @param input  - Input joystick: angle dalam derajat, force 0.0–1.0
 */
function updatePlayerPosition(player: Player, input: JoystickInput): void {
  const MAX_SPEED_PX_PER_SECOND = 200
  const TICK_DURATION_SECONDS   = 0.05  // 20 Hz = 1 tick per 50ms
  const ARENA_MARGIN_PX         = 20

  const distanceThisTick = MAX_SPEED_PX_PER_SECOND * input.force * TICK_DURATION_SECONDS
  const angleInRadians   = input.angle * (Math.PI / 180)

  player.x = clamp(
    player.x + Math.cos(angleInRadians) * distanceThisTick,
    ARENA_MARGIN_PX,
    ARENA_WIDTH - ARENA_MARGIN_PX
  )
  player.y = clamp(
    player.y - Math.sin(angleInRadians) * distanceThisTick,
    ARENA_MARGIN_PX,
    ARENA_HEIGHT - ARENA_MARGIN_PX
  )
}
```

> [⚠] **Kritik:** Over-commenting bisa sama buruknya dengan under-commenting.
> Jangan tulis komentar yang hanya mengulang apa yang sudah jelas dari nama variabel.
> Komentar terbaik menjelaskan **mengapa** sebuah keputusan diambil, bukan **apa**
> yang dilakukan kode.

---

### Prinsip 1.2 — Naming is Design

```
ATURAN PENAMAAN SAINGLY:

Variabel   : camelCase, noun/noun phrase
             playerPosition ✓  |  pos ✗  |  p ✗
             
Fungsi     : camelCase, verb phrase yang menjelaskan efek
             calculateDistanceToZone ✓  |  dist ✗  |  calc ✗
             
Konstanta  : SCREAMING_SNAKE_CASE
             MAX_PLAYERS_PER_ROOM ✓  |  maxPlayers ✗  |  50 (magic number) ✗
             
Tipe/Class : PascalCase, noun
             GamePhase ✓  |  gamePhase ✗  |  Phase ✗ (terlalu generik)
             
Event names: 'domain:action' (konsisten dengan Socket.io convention)
             'player:join' ✓  |  'join' ✗  |  'playerJoin' ✗
             
File names : kebab-case untuk file, PascalCase untuk komponen React
             game-room.ts ✓  |  PhysicsEngine.ts ✓  |  GameRoom.TS ✗
```

> [⚠] **Kritik:** Naming rules hanya berguna jika ditegakkan secara konsisten.
> Tulis ESLint rules + Prettier config dari hari pertama. Tanpa tooling,
> naming guidelines hanya jadi dekorasi di dokumen.

---

### Prinsip 1.3 — Satu Fungsi, Satu Tanggung Jawab (SRP)

```
BATAS UKURAN YANG DISARANKAN:
  Fungsi    : maksimal 30 baris (jika lebih, pertimbangkan dipecah)
  File      : maksimal 250 baris (jika lebih, pertimbangkan split)
  Kelas/Module : maksimal 5 public methods utama
```

**Penerapan di SaingLy — Contoh Pemecahan Tanggung Jawab:**

```typescript
// ❌ BURUK — Satu fungsi melakukan segalanya
function handleJudgment(room: GameRoom) {
  // 80 baris: cek collision, update HP, simpan ke DB, broadcast, handle ghost...
}

// ✅ BAIK — Dipecah per tanggung jawab
function executeJudgmentPhase(room: GameRoom): JudgmentResult {
  const playerZones   = detectAllPlayerZones(room.players, room.zones)
  const hpChanges     = calculateHpChanges(playerZones, room.currentQuestion.correctAnswer)
  const updatedPlayers = applyHpChanges(room.players, hpChanges)
  const newGhosts     = identifyNewGhosts(room.players, updatedPlayers)
  
  return { playerZones, hpChanges, updatedPlayers, newGhosts }
}
// Setiap sub-fungsi bisa ditest secara independen ✓
```

> [⚠] **Kritik:** SRP bisa berubah menjadi "abstraksi prematur" yang membuat kode
> lebih sulit diikuti karena logika tersebar di banyak file. Untuk SaingLy MVP,
> lebih baik satu file yang kohesif dan mudah dibaca daripada 10 file dengan
> abstraksi yang terlalu dini. Pecah hanya ketika rasa sakit maintenance sudah nyata.

---

## 2. Pilar Keandalan: *Reliability*

### Prinsip 2.1 — Defensive Programming: Jangan Percaya Input Apapun

```
PRINSIP:
Setiap data yang masuk dari luar (socket events, API calls, user input,
Google Sheets) harus dianggap berpotensi salah sampai terbukti benar.
```

**Penerapan di SaingLy:**

```typescript
// ❌ BURUK — Percaya begitu saja
socket.on('player:input', (data) => {
  player.angle = data.angle
  player.force = data.force
})

// ✅ BAIK — Validasi dan sanitasi di pintu masuk
import { z } from 'zod'  // Gunakan Zod untuk runtime validation

const PlayerInputSchema = z.object({
  angle: z.number().min(0).max(360),
  force: z.number().min(0).max(1),
  ts:    z.number().int().positive(),
})

socket.on('player:input', (rawData) => {
  // 1. Validasi tipe data
  const result = PlayerInputSchema.safeParse(rawData)
  if (!result.success) {
    // Abaikan input invalid, jangan crash server
    console.warn(`Invalid input from ${socket.id}:`, result.error.issues)
    return
  }
  
  // 2. Validasi konteks bisnis
  const player = room.getPlayer(socket.id)
  if (!player || player.isGhost) return  // Ghost tidak bisa input
  if (room.phase !== 'SCRAMBLE_BLIND')   return  // Hanya saat scramble
  
  // 3. Baru proses
  processPlayerInput(player, result.data)
})
```

> [⚠] **Kritik:** Validasi yang terlalu ketat di layer network bisa menyebabkan
> input yang sah (akibat floating point rounding dari nipple.js) ditolak.
> Gunakan toleransi: `force: z.number().min(-0.01).max(1.01)` dan normalize
> di dalam fungsi, bukan reject di pintu.

---

### Prinsip 2.2 — Fail Fast, Fail Loud (di development) | Fail Gracefully (di production)

```typescript
// Gunakan environment-aware error handling

const isDev = process.env.NODE_ENV === 'development'

function assertGamePhase(room: GameRoom, expectedPhase: GamePhase): void {
  if (room.phase !== expectedPhase) {
    const message = `Phase assertion failed: expected ${expectedPhase}, got ${room.phase}`
    
    if (isDev) {
      // Di development: crash keras agar bug cepat ketahuan
      throw new Error(message)
    } else {
      // Di production: log dan recover, jangan crash server
      console.error(`[SAINGLY][${room.roomCode}] ${message}`)
      // Emit error ke host display agar guru bisa restart sesi
      room.hostSocket?.emit('game:error', {
        type: 'PHASE_MISMATCH',
        message: 'Terjadi kesalahan sinkronisasi. Silakan restart sesi.',
      })
    }
  }
}
```

---

### Prinsip 2.3 — Graceful Degradation untuk Koneksi

```typescript
// Tangani semua skenario disconnect yang mungkin terjadi di kelas nyata

class GameRoom {
  
  handlePlayerDisconnect(socketId: string): void {
    const player = this.players.get(socketId)
    if (!player) return
    
    // Tandai sebagai disconnected, JANGAN hapus dari game
    player.isConnected = false
    player.disconnectedAt = Date.now()
    
    // Karakter tetap ada di arena (tidak hilang tiba-tiba)
    // Tapi berhenti bergerak (force = 0)
    player.lastInput = { angle: 0, force: 0, ts: Date.now() }
    
    // Broadcast ke host display: karakter "grayed out"
    this.broadcastToHost('player:disconnected', { playerId: socketId })
    
    // Berikan grace period 30 detik untuk reconnect
    setTimeout(() => {
      if (!player.isConnected) {
        // Baru hapus setelah 30 detik tidak reconnect
        this.players.delete(socketId)
        this.broadcastToHost('player:left', { playerId: socketId })
      }
    }, 30_000)
  }
  
  handlePlayerReconnect(newSocketId: string, playerName: string): void {
    // Cari player dengan nama yang sama yang disconnected
    const existingPlayer = [...this.players.values()].find(
      p => p.name === playerName && !p.isConnected
    )
    
    if (existingPlayer) {
      // Restore state penuh: HP, posisi, ghost status
      existingPlayer.isConnected = true
      existingPlayer.id = newSocketId
      this.players.set(newSocketId, existingPlayer)
      // Kirim state lengkap ke HP yang baru connect
      this.sendFullStateToPlayer(newSocketId)
    }
  }
}
```

> [⚠] **Kritik:** Grace period reconnect yang terlalu panjang (>30 detik) di kelas
> bisa mengganggu jalannya game. Buat ini **configurable** oleh host, bukan hardcoded.

---

## 3. Pilar Keadilan Teknis: *Technical Fairness*

### Prinsip 3.1 — Server adalah Satu-satunya Hakim

```
ATURAN EMAS:
Tidak ada keputusan yang mempengaruhi outcome game (posisi, HP, zona,
timing) yang boleh diputuskan oleh client (HP pemain).

Client hanya boleh:
  ✓ Mengirim INTENT (joystick angle + force)
  ✓ Menampilkan STATE yang dikirim server
  ✓ Melakukan interpolasi visual (lerp) untuk smoothness
  
Client TIDAK BOLEH:
  ✗ Menghitung posisi sendiri
  ✗ Menentukan apakah dirinya ada di dalam zona
  ✗ Mengurangi HP sendiri
  ✗ Menentukan kapan fase berubah
```

**Alasan kontekstual untuk SaingLy:**
```
Di kelas dengan 40 siswa, ada insentif untuk "cheating" (hack client).
Siswa yang tech-savvy bisa memodifikasi JavaScript di browser console.
Jika posisi dihitung di client, mereka bisa teleport ke zona benar.
Server-authoritative architecture mencegah ini secara fundamental.
```

> [⚠] **Kritik:** Server-authoritative penuh meningkatkan latency yang dirasakan
> pemain. Solusi: gunakan **client-side prediction** untuk visual feedback instan,
> tapi server tetap menjadi authority untuk semua keputusan yang mempengaruhi
> skor. Karakter di HP bergerak *seolah-olah* server sudah menerima input,
> tapi correction terjadi jika server tidak setuju.

---

### Prinsip 3.2 — Determinisme: Hasil yang Sama untuk Input yang Sama

```typescript
// Semua kalkulasi game HARUS deterministik — tidak ada randomness
// yang mempengaruhi outcome pemain, hanya cosmetic

// ✅ BOLEH: Randomness untuk elemen visual/kosmetik
function spawnDecoys(count: number): Decoy[] {
  return Array.from({ length: count }, (_, i) => ({
    id: `decoy_${i}`,
    position: {
      x: Math.random() * ARENA_WIDTH,   // ✓ Random ok untuk NPC decoy
      y: Math.random() * ARENA_HEIGHT,
    },
    targetZone: randomZone(),  // ✓ Random ok untuk gerak decoy
    speed: 80 + Math.random() * 120,  // ✓ Random ok untuk variasi visual
  }))
}

// ✅ BOLEH: Randomness untuk Zone Shuffle (tapi harus sama untuk semua client)
function shuffleZoneAssignment(seed: number): ZoneAssignment {
  // Gunakan seeded random agar semua client mendapat zona yang sama
  const rng = createSeededRandom(seed)  // Implement seeded PRNG
  const labels: ZoneLabel[] = ['A', 'B', 'C', 'D']
  return {
    NW: labels[Math.floor(rng() * 4)],
    // dst...
  }
}

// ❌ TIDAK BOLEH: Randomness yang mempengaruhi HP atau outcome
function calculateDamage(): number {
  return Math.random() > 0.5 ? 1 : 2  // ✗ TIDAK PERNAH lakukan ini
}
```

---

### Prinsip 3.3 — Timestamps: Server Time adalah Satu-satunya Waktu

```typescript
// ❌ BURUK — Percaya waktu dari client
socket.on('player:input', (data) => {
  if (data.ts > room.scrambleEndTime) {
    // ✗ Berbahaya: client bisa memanipulasi timestamp
    return  // Rejected
  }
})

// ✅ BAIK — Gunakan waktu server untuk semua keputusan kritis
socket.on('player:input', (data) => {
  const serverNow = Date.now()  // ✓ Waktu server, tidak bisa dimanipulasi
  
  if (serverNow > room.scrambleEndTime) {
    return  // Input terlambat menurut server time
  }
  
  // Gunakan clientTs hanya untuk diagnostik latency, bukan keputusan
  const estimatedLatency = serverNow - data.ts
  if (estimatedLatency > 0 && estimatedLatency < 5000) {
    player.diagnostics.latency = estimatedLatency
  }
})
```

> [⚠] **Kritik:** Pure server time tanpa toleransi akan menghukum pemain dengan
> koneksi buruk yang bukan salah mereka. Tambahkan grace period 150–200ms
> setelah server timestamp LOCKDOWN sebelum benar-benar menolak input.
> Ini bukan cheating prevention gap — ini adalah fairness gap.

---

## 4. Pilar Keterpeliharaan: *Maintainability*

### Prinsip 4.1 — State Tersentralisasi, Mutation Terkontrol

```typescript
// PRINSIP: Satu sumber kebenaran per domain, mutasi hanya melalui
// fungsi yang terdefinisi (bukan langsung ke property)

// ❌ BURUK — Mutasi langsung dari mana saja
socket.on('zone:collision', () => {
  room.players.get(id)!.hp -= 1  // Mutasi langsung, tidak ada kontrol
  room.players.get(id)!.isGhost = true
})

// ✅ BAIK — Mutasi melalui class method yang punya single responsibility
// PlayerStateManager.reduceHp(playerId, amount, reason) - satu fungsi yang:
//   1. Guard: cek apakah player ada dan bukan ghost
//   2. Hitung HP baru (clamp ke 0)
//   3. Trigger transitionToGhost() jika HP baru 0
//   4. Return event untuk di-broadcast
//
// Implementasi lengkap: lihat SAINGLY_MASTER_DOCUMENT.md → Bagian 10.1
```

---

### Prinsip 4.2 — Konfigurasi vs Kode: Pisahkan dengan Tegas

```typescript
// PRINSIP: Angka ajaib (magic numbers) dan flag yang mungkin berubah
// harus hidup di satu file konfigurasi, bukan tersebar di kode.

// config/game.config.ts — SATU TEMPAT untuk semua tuning parameters
//
// Daftar lengkap konstanta ada di:
//   → SAINGLY_MASTER_DOCUMENT.md → Bagian 5 (timing per fase)
//   → File canonical: /server/src/config/game.config.ts
//
// Contoh penggunaan yang BENAR vs SALAH:

// ❌ DILARANG di luar game.config.ts:
//   if (room.players.size <= 5)          ← magic number
//   setTimeout(callback, 12000)          ← magic number

// ✅ BENAR:
//   if (room.players.size <= GAME_CONFIG.PRESSURE_ROUND_TRIGGER_HP)
//   setTimeout(callback, GAME_CONFIG.SCRAMBLE_DEFAULT_DURATION)
```

> [⚠] **Kritik:** File config yang terlalu besar bisa membuat orang ragu untuk
> mengubah nilai karena tidak tahu dampaknya. Tambahkan komentar inline yang
> menjelaskan **dampak trade-off** dari setiap nilai, bukan hanya satuannya.
> Contoh: `SCRAMBLE_DEFAULT_DURATION: 12_000  // 12 detik: terlalu pendek = panik, terlalu panjang = membosankan`

---

### Prinsip 4.3 — Tulis Kode untuk Dibaca, Bukan untuk Ditulis

```
CHECKLIST SEBELUM COMMIT:
  [ ] Bisakah kamu membaca kode ini 6 bulan kemudian tanpa konteks?
  [ ] Bisakah developer lain (atau AI agent) memahami intent tanpa bertanya?
  [ ] Apakah nama variabel menjelaskan domain bisnis, bukan implementasi?
  [ ] Apakah ada TODO atau FIXME yang harus diselesaikan sebelum merge?
  [ ] Apakah ada kode yang di-comment-out? (Hapus saja, ada git history)
```

---

## 5. Pilar Performa: *Fast Enough, Not Perfect*

### Prinsip 5.1 — Optimasi Berbasis Data, Bukan Asumsi

```
URUTAN YANG BENAR:
  1. Buat kode yang BENAR dulu
  2. Buat kode yang JELAS
  3. Ukur performance dengan profiler
  4. Optimasi HANYA bagian yang terbukti jadi bottleneck

JANGAN optimasi prematur. Untuk SaingLy MVP dengan 40 pemain,
hampir tidak ada kode yang perlu dioptimasi secara mikro.
Fokus pada algoritma yang benar, bukan micro-optimization.
```

**Profiling yang relevan untuk SaingLy:**

```typescript
// Ukur ini sebelum klaim ada masalah performa:

// 1. Waktu rata-rata per position tick (harus <5ms untuk 40 pemain)
const tickStart = performance.now()
this.physicsEngine.updateAllPlayers()
const tickDuration = performance.now() - tickStart
if (tickDuration > 10) {
  console.warn(`Slow tick: ${tickDuration.toFixed(2)}ms`)
}

// 2. Ukuran payload position broadcast (harus <5KB)
const payload = serializePositions(this.players)
const payloadSize = Buffer.byteLength(JSON.stringify(payload))
if (payloadSize > 5000) {
  console.warn(`Large payload: ${payloadSize} bytes`)
}
```

---

### Prinsip 5.2 — Network Efficiency: Kirim Hanya yang Berubah

```typescript
// ❌ BURUK — Kirim state penuh setiap tick
function broadcastPositions(room: GameRoom): void {
  const fullState = {
    players: room.players.map(p => ({
      id: p.id, name: p.name, x: p.x, y: p.y, hp: p.hp,
      isGhost: p.isGhost, isVisible: p.isVisible,
      avatarColor: p.avatarColor,  // ✗ Tidak berubah setiap tick!
    }))
  }
  room.hostSocket.emit('game:positionUpdate', fullState)
}

// ✅ BAIK — Pisahkan data statis dan dinamis
// Data statis (nama, warna): kirim sekali saat join
// Data dinamis (posisi, HP): kirim setiap tick dengan payload minimal

type PositionTick = {
  ts: number
  p: Array<[string, number, number]>  // [id, x, y] — compact format
  d: Array<[number, number]>          // decoy positions
}

function broadcastPositions(room: GameRoom): void {
  const tick: PositionTick = {
    ts: Date.now(),
    p: [...room.players.values()]
      .filter(p => p.isVisible)
      .map(p => [p.id, Math.round(p.x), Math.round(p.y)]),
    d: room.decoys.map(d => [Math.round(d.x), Math.round(d.y)]),
  }
  // Payload ~30% lebih kecil dengan format compact
  room.hostSocket.emit('pos', tick)
}
```

> [⚠] **Kritik:** Format compact (array of arrays) mengorbankan readability
> untuk efficiency. Hanya lakukan ini setelah terbukti payload menjadi bottleneck.
> Untuk <50 pemain, JSON yang readable lebih valuable daripada byte savings.

---

### Prinsip 5.3 — Rendering: Pisahkan Game Loop dari UI Update

```typescript
// Phaser berjalan di 60fps. Jangan update UI React dari dalam Phaser loop.
// Gunakan EventEmitter sebagai bridge.

// ✅ BAIK — EventEmitter sebagai decoupling mechanism
class ArenaScene extends Phaser.Scene {
  
  private eventBus: EventEmitter  // Injected dari luar
  
  update(): void {
    // Phaser update loop (60fps)
    this.updateSpritePositions()  // ✓ Update canvas — CEPAT
    
    // ✗ JANGAN: setReactState() di sini — re-render React 60fps = lag
  }
  
  onJudgmentReceived(data: JudgmentResult): void {
    // Ini dipanggil dari socket event (bukan game loop)
    this.playExplosionAnimation(data.wrongZone)  // ✓ Phaser animation
    this.eventBus.emit('judgment', data)          // ✓ Kirim ke React untuk UI update
    // React update hanya saat ada event penting, bukan 60fps
  }
}
```

---

## 6. Pilar Keamanan: *Security*

### Prinsip 6.1 — Rate Limiting: Proteksi dari Abuse

```typescript
// REST API: gunakan express-rate-limit
const apiLimiter = rateLimit({ windowMs: 15 * 60 * 1000, max: 100 })
app.use('/api/', apiLimiter)

// Socket.io: gunakan rate-limiter-flexible (per player)
const inputLimiter = new RateLimiterMemory({ points: 30, duration: 1 })
socket.on('player:input', async (data) => {
  try {
    await inputLimiter.consume(socket.id)
    processPlayerInput(socket.id, data)
  } catch {
    // Rate exceeded — abaikan input, jangan disconnect
  }
})
```

---

### Prinsip 6.2 — Sanitasi Output: Jangan Ekspos Data Internal

```typescript
// ❌ BURUK — Ekspos internal state
socket.emit('game:positionUpdate', {
  players: Array.from(room.players.values())
  // ✗ Ini mengekspos: socket.id, lastInput, diagnostics, secondChanceUsed...
})

// ✅ BAIK — Projeksikan hanya data yang diperlukan client
function serializePlayersForHostDisplay(
  players: Map<string, Player>
): PublicPlayerView[] {
  return [...players.values()].map(p => ({
    id:          p.id,
    x:           Math.round(p.x),
    y:           Math.round(p.y),
    isVisible:   p.isVisible,
    isGhost:     p.isGhost,
    avatarColor: p.avatarColor,
    hp:          p.hp,
    // ✗ TIDAK ADA: lastInput, diagnostics, secondChanceUsed
  }))
}
```

---

### Prinsip 6.3 — Environment Variables: Rahasia Tidak di Kode

```bash
# ❌ TIDAK PERNAH commit ini ke repository
const SUPABASE_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."

# ✅ Selalu dari environment
const SUPABASE_KEY = process.env.SUPABASE_ANON_KEY
if (!SUPABASE_KEY) throw new Error('SUPABASE_ANON_KEY tidak dikonfigurasi')
```

```
.gitignore wajib berisi:
  .env
  .env.local
  .env.production
  .env.*.local
  node_modules/
  dist/
  .DS_Store
```

> [⚠] **Kritik:** `SUPABASE_ANON_KEY` pada dasarnya adalah public key (aman
> di-expose di frontend). Yang harus benar-benar dijaga adalah `SERVICE_ROLE_KEY`.
> Pahami perbedaan ini sebelum menerapkan secret management yang berlebihan
> dan mempersulit deployment.

---

## 7. Pilar Skalabilitas: *Design for 10x, Build for 1x*

### Prinsip 7.1 — Stateless Server Where Possible

```
PRINSIP:
Server game menyimpan state di memory (Map<roomCode, GameRoom>).
Ini cepat dan sederhana untuk MVP.

KONSEKUENSI:
Jika server restart → semua game aktif hilang.
Ini ACCEPTABLE untuk MVP (sesi game pendek, max 30 menit).

BATAS DESAIN:
Desain ini hanya mendukung 1 server instance.
Jika perlu scale horizontal (multiple servers), state harus
dipindahkan ke Redis. JANGAN lakukan ini sekarang — lakukan
hanya saat terbukti diperlukan.
```

```typescript
// Dokumentasikan batasan ini secara eksplisit di kode
class RoomRegistry {
  // ⚠️  IN-MEMORY ONLY: Semua room hilang saat server restart.
  // Disengaja untuk MVP. Migrasi ke Redis jika perlu horizontal scaling.
  private rooms = new Map<string, GameRoom>()
  
  // Interface SENGAJA simple agar mudah diganti implementasinya
  getRoom(code: string): GameRoom | undefined { return this.rooms.get(code) }
  setRoom(code: string, room: GameRoom): void  { this.rooms.set(code, room) }
  deleteRoom(code: string): void               { this.rooms.delete(code)   }
}
```

---

### Prinsip 7.2 — Coupling Rendah antar Modul

```typescript
// PRINSIP: Modul berkomunikasi melalui interface, bukan implementasi konkret

// ❌ BURUK — Tight coupling
class PhysicsEngine {
  update(rooms: Map<string, GameRoom>) {
    rooms.forEach(room => {
      room.players.forEach(player => {
        // PhysicsEngine tahu tentang GameRoom internals
        if (room.phase === 'SCRAMBLE_BLIND' && !player.isGhost) {
          // update position...
        }
      })
    })
  }
}

// ✅ BAIK — PhysicsEngine tidak tahu tentang GameRoom
interface MovableEntity {
  id: string
  x: number
  y: number
  lastInput: { angle: number; force: number }
  isActive: boolean  // false untuk ghost, atau diluar phase scramble
}

class PhysicsEngine {
  updateEntities(entities: MovableEntity[]): void {
    entities
      .filter(e => e.isActive)
      .forEach(e => this.updateSingleEntity(e))
    // Tidak ada pengetahuan tentang GameRoom, Player, atau fase
  }
}
```

---

## 8. Pilar Pengalaman Developer: *DX*

### Prinsip 8.1 — Tooling Otomatis dari Hari Pertama

```json
// package.json scripts yang wajib ada
{
  "scripts": {
    "dev":        "concurrently \"npm run dev:server\" \"npm run dev:host\" \"npm run dev:player\"",
    "dev:server": "cd server && tsx watch src/index.ts",
    "dev:host":   "cd client-host && vite",
    "dev:player": "cd client-player && vite --port 5174",
    
    "build":      "npm run build:server && npm run build:host && npm run build:player",
    
    "test":       "vitest run",
    "test:watch": "vitest",
    "test:cover": "vitest run --coverage",
    
    "lint":       "eslint . --ext .ts,.tsx --max-warnings 0",
    "format":     "prettier --write .",
    "typecheck":  "tsc --noEmit",
    
    "check":      "npm run typecheck && npm run lint && npm run test"
    // ← Jalankan ini sebelum setiap commit
  }
}
```

```yaml
# .github/workflows/ci.yml — Automated quality gate
name: CI
on: [push, pull_request]
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with: { node-version: '20' }
      - run: npm ci
      - run: npm run check  # typecheck + lint + test semuanya
```

---

### Prinsip 8.2 — Error Messages yang Actionable

```typescript
// ❌ BURUK — Error tidak membantu
throw new Error('Invalid state')
console.error('Failed')

// ✅ BAIK — Error memberi tahu APA yang salah dan BAGAIMANA memperbaiki
throw new Error(
  `[GameRoom.${roomCode}] Tidak bisa start game: butuh minimal 2 pemain, ` +
  `tapi hanya ada ${playerCount}. Tunggu pemain lain bergabung.`
)

// Untuk logs yang akan dibaca developer:
console.error({
  context: 'PhysicsEngine.updatePlayerPosition',
  playerId: player.id,
  issue: 'Input angle di luar range (0-360)',
  received: input.angle,
  action: 'Input diabaikan, posisi tidak diupdate',
})
```

---

### Prinsip 8.3 — Shared Types: Satu Sumber Kebenaran

```
PROBLEM: Server dan kedua client (host + player) harus setuju tentang
bentuk data yang dikirim via Socket.io. Jika tidak sinkron, bug sangat
sulit dilacak.

SOLUSI: Package `shared/` yang di-import oleh server DAN kedua client.
```

```typescript
// shared/types.ts — Dibaca oleh server, client-host, DAN client-player
export type GamePhase = 'LOBBY' | 'SCRAMBLE_BLIND' | ...
export interface JudgmentResult { ... }
export interface PositionUpdate { ... }

// Jika tipe ini berubah di shared/types.ts:
// → TypeScript compiler LANGSUNG menunjukkan semua tempat yang perlu diupdate
// → Tidak ada runtime mismatch yang tersembunyi
```

> [⚠] **Kritik:** Package shared yang terlalu besar bisa menciptakan tight coupling
> antara server dan client. Pisahkan antara types yang memang perlu di-share
> (Socket event payloads) dan types yang hanya internal server (PhysicsEngine state).

---

## 9. Pilar UX via Kode: *Code that Feels*

### Prinsip 9.1 — Optimistic UI untuk Responsivitas

```typescript
// Joystick input terasa lag jika menunggu round-trip server.
// Gunakan optimistic update untuk visual feedback instan.

// client-player: Controller.tsx
const handleJoystickMove = (data: NippleData) => {
  const input = { angle: data.angle.degree, force: data.force }
  
  // 1. Kirim ke server (akan sampai dalam ~50–200ms)
  socket.emit('player:input', { ...input, ts: Date.now() })
  
  // 2. Update visual LOKAL secara instan (tidak tunggu server)
  // Misalnya: rotasi avatar joystick di layar HP
  setLocalJoystickAngle(input.angle)
  setLocalJoystickForce(input.force)
  
  // Server akan mengirim koreksi jika ada drift
  // Client menerima koreksi dan lerp ke posisi yang benar
}
```

---

### Prinsip 9.2 — Animasi sebagai Feedback, Bukan Dekorasi

```typescript
// Setiap animasi harus menjawab pertanyaan pengguna:
// "Apakah aksi saya berhasil?" atau "Apa yang sedang terjadi?"

// ✅ BERMAKNA: Animasi yang mengkomunikasikan state
class PlayerSprite extends Phaser.GameObjects.Container {
  
  // Pemain kehilangan HP → flash merah = "saya terkena damage"
  playDamageEffect(): void {
    this.scene.tweens.add({
      targets: this,
      alpha: { from: 0.2, to: 1 },
      duration: 500,
      repeat: 1,
      tint: 0xFF4757,  // Merah
    })
  }
  
  // Pemain masuk zona benar → pulse hijau = "saya di zona yang benar"
  playCorrectZoneFeedback(): void {
    this.scene.tweens.add({
      targets: this.body,
      scaleX: { from: 1, to: 1.3 },
      scaleY: { from: 1, to: 1.3 },
      duration: 200,
      yoyo: true,
      ease: 'Back.easeOut',
    })
  }
}

// ❌ TIDAK BERMAKNA: Animasi untuk keindahan saja (di MVP)
// Jangan: rotating background, particle rain saat lobby, dll.
// Simpan untuk polish sprint setelah core gameplay stabil.
```

---

### Prinsip 9.3 — Loading States Selalu Ada

```typescript
// Setiap operasi async yang >300ms HARUS memiliki loading indicator.
// Di SaingLy, operasi yang butuh loading:
//   - Validasi Google Sheets URL
//   - QR Code generation
//   - End-game report generation

// ✅ BAIK — Selalu ada feedback saat loading
const [sheetStatus, setSheetStatus] = useState<
  'idle' | 'loading' | 'success' | 'error'
>('idle')

const validateSheet = async (url: string) => {
  setSheetStatus('loading')
  try {
    const result = await api.validateQuestionSheet(url)
    setSheetStatus('success')
    setQuestionCount(result.questionCount)
  } catch (err) {
    setSheetStatus('error')
    setErrorMessage(err.message)
  }
}

// UI render berdasarkan status, bukan boolean
return (
  <>
    {sheetStatus === 'loading' && <Spinner label="Memvalidasi soal..." />}
    {sheetStatus === 'success' && <Alert type="success">{questionCount} soal siap!</Alert>}
    {sheetStatus === 'error'   && <Alert type="error">{errorMessage}</Alert>}
  </>
)
```

---

## 10. Pilar Etika Teknis

### Prinsip 10.1 — Privasi by Design

```
PRINSIP:
Kumpulkan data seminimal mungkin. Jika tidak butuh, jangan ambil.

APLIKASI DI SAINGLY:

✓ Yang PERLU dikumpulkan:
  - Nickname (bukan nama asli — user bebas input apapun)
  - Jawaban per ronde (aggregat, bukan per-identitas yang bisa dilacak)
  - Timestamp sesi (untuk laporan guru)

✗ Yang TIDAK PERLU dikumpulkan:
  - IP address pemain (tidak berguna untuk fitur apapun)
  - User agent / info perangkat (tidak dibutuhkan untuk gameplay)
  - Riwayat lintas sesi (tidak ada akun pemain)
  - Geolokasi (tidak relevan)

DATA RETENTION:
  - Session data: disimpan 30 hari, lalu auto-delete
  - Tidak ada data yang dijual atau dishare ke pihak ketiga
  - Dokumentasikan ini di Privacy Policy yang jelas
```

---

### Prinsip 10.2 — Aksesibilitas adalah Fitur, Bukan Afterthought

```typescript
// ✅ Aksesibilitas dibangun ke dalam komponen, bukan ditambahkan belakangan

// Zona dengan color + symbol + ARIA label
const ZoneButton: React.FC<ZoneProps> = ({ zone, onTap }) => (
  <button
    onClick={() => onTap(zone.id)}
    aria-label={`Pilih zona ${zone.label}: ${zone.answerText}`}
    style={{ backgroundColor: zone.color }}
    className="zone-button"
  >
    <span aria-hidden="true" className="zone-symbol">{zone.symbol}</span>
    <span className="zone-label">{zone.label}</span>
    <span className="zone-answer">{zone.answerText}</span>
  </button>
)

// Timer dengan aria-live untuk screen readers
<div
  role="timer"
  aria-live="polite"
  aria-label={`Waktu tersisa: ${secondsLeft} detik`}
>
  {secondsLeft}
</div>
```

---

### Prinsip 10.3 — Kode yang Adil Terhadap Keterbatasan Ekonomi

```
KONTEKS INDONESIA:
  - Banyak siswa menggunakan Android entry-level (RAM 2–3GB, CPU quad-core lama)
  - Koneksi internet di banyak sekolah masih terbatas atau tidak stabil

IMPLIKASI TEKNIS:
  - Jangan gunakan library yang besar tanpa alasan (bundle size matters)
  - Selalu sediakan Low Graphics Mode yang secara signifikan mengurangi CPU load
  - Optimasi untuk "median device", bukan flagship device
  - Test di device murah sebelum demo, bukan hanya di MacBook developer

UKURAN BUNDLE TARGET:
  client-player (controller): < 200KB gzipped — ini yang paling kritis
  client-host (display):      < 500KB gzipped — bisa lebih besar karena Phaser

CARA UKUR:
  npx vite-bundle-visualizer  # Lihat apa yang memakan bundle terbesar
```

> [⚠] **Kritik:** Bundle size target di atas mungkin sulit dipenuhi dengan
> Phaser 3 (sekitar 1MB sendiri). Pertimbangkan lazy-loading Phaser hanya
> di client-host, dan client-player menggunakan React murni tanpa Phaser.
> Ini adalah alasan arsitektur split client (host ≠ player) sangat penting.

---

## Penutup: Hierarki Prinsip

Ketika prinsip-prinsip di atas saling bertentangan, gunakan hierarki ini:

```
1. KEADILAN TEKNIS     — Jangan biarkan kode menciptakan ketidakadilan
                          antar pemain karena perbedaan device/koneksi.

2. KEANDALAN           — Kode yang benar lebih penting dari kode yang cepat
                          atau kode yang indah.

3. KEJELASAN           — Kode yang jelas adalah dokumentasi terbaik.

4. PERFORMA            — Optimasi berdasarkan data, bukan asumsi.

5. ESTETIKA KODE       — Konsistensi gaya, bukan kesempurnaan.
```

```
PRINSIP PALING DASAR:

  Kode SaingLy dibaca oleh manusia (dan AI agent) jauh lebih sering
  dari pada dijalankan oleh mesin. Tulis untuk pembaca berikutnya.
  
  Pembaca berikutnya mungkin adalah kamu sendiri, 6 bulan dari sekarang,
  jam 11 malam, sebelum demo besok pagi.
  
  Bersikaplah baik padanya.
```

---
