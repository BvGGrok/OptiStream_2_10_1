# OVDS v2 Hyper (OptiStream v2) — Bit-Exact Protocol Specification

**Version:** 2.0 (`MAGIC_VER = 0x4F32`, ASCII `"O2"`)  
**Target Channel:** Fullscreen `1920×1080` (16:9) laptop display → landscape `1920×1080` phone camera (`YUV_420_888`)  
**Sustained Throughput:** **17.3 – 70.6 KB/s** (dual-pane ping-pong at 10–15 Hz/pane = 20–30 Hz combined)  
**Cross-Language Reference:** `reference/ovds2.py`, `adpcm2.py`, `vision2.py`, `test_vectors_v2.json`

---

## 1. Core Architectural Innovations

1. **Landscape 16:9 Dual-Pane Geometry (Left `P0` + Right `P1`):**
   - Displays **two independent, self-contained square panes** side-by-side on a `1920×1080` dark (`#0C0C0C`) fullscreen canvas, separated by a dark center divider (`24 px` for `G=128`, `36 px` for `G=96`) plus `Q=3` white quiet zones on all 4 sides of each pane.
   - Each pane has its own 4 corner finders, its own 4-corner local DLT homography (halving wide-angle lens barrel distortion), its own Top/Bottom rolling-shutter tear tags, and its own border calibration swatches.
   - Android decodes Left and Right panes **in parallel on 2 CPU threads**; single-pane fallback uses the exact same pane format.

2. **Staggered "Ping-Pong" Timing:**
   - Left pane (`P0`) updates on even half-ticks; Right pane (`P1`) updates on odd half-ticks.
   - Example: at `10 Hz` per pane (`100 ms` hold per pane), the combined stream updates at **`20 Hz`** (`50 ms` per half-tick). Even if a 30 fps rolling-shutter camera exposure catches the exact millisecond `P0` flips, `P1` is **100% static and tear-free**—eliminating wasted frames.

3. **Two-Stage YUV-Matched Luma/Chroma Decoupling (Zero 4:2:0 Bleed):**
   - Matched directly to Android `YUV_420_888` (full-resolution `Y`, half-resolution `2×2` subsampled `U/V`):
     - **Stage 1 (Full-Resolution Luma `Y`):** Every sub-cell in the `G×G` data region is either **Black (`0`, `#000000`)** or **Bright (`1`, tinted with a high-luminance hue `Y >= 141`)**. Protected by Stage-1 interleaved GF(256) Reed-Solomon. Decoding Stage 1 first yields a **100% error-free luma bit-grid**.
     - **Stage 2 (Half-Resolution `2×2` Macro-Chroma `U/V`):** Data cells are aligned to `2×2` macro-cells. Using the Stage-1 RS-verified luma grid, the decoder knows with **100% exactness** which `2×2` macro-cells have `popcount(luma) >= 1` (~93.75% of whitened macro-cells). The first `C_fixed` bright macro-cells tint ALL of their bright sub-cells with **one shared high-luminance hue**, so `U/V` is averaged strictly over verified bright sub-cells with zero black-pixel contamination. Protected by Stage-2 interleaved GF(256) Reed-Solomon.

---

## 2. Profile Table & Throughput

All arithmetic uses big-endian byte order and GF(256) with primitive polynomial `0x11D` (`alpha = 2`, FCR = `0`).

| ID | Profile | Grid `G` | Chroma | `C_fixed` | Stage-1 RS (`B×(N,K)`) | Stage-2 RS (`B×(N,K)`) | Net B/Pane | B/Dual | @10 Hz/p (20 Hz) | @12 Hz/p (24 Hz) | @15 Hz/p (30 Hz) | 1 MB @10 Hz/p | FM 22 kHz Headroom |
|---:|---|---:|---|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| **0** | `BW-96` | `96×96` | None (B&W) | `0` | `5 × (208, 176)` `nsym=32` | — | **864** | 1,728 | **17.28 KB/s** | 20.74 KB/s | 25.92 KB/s | 60.7 s | 1.56× |
| **1** | `YUV-96` | `96×96` | 4-hue (2b) | `1,880` | `5 × (208, 176)` `nsym=32` | `2 × (235, 195)` `nsym=40` | **1,254** | 2,508 | **25.08 KB/s** | 30.10 KB/s | 37.62 KB/s | 41.8 s | 2.26× |
| **2** | `YUV-128` | `128×128` | 4-hue (2b) | `3,456` | `8 × (238, 206)` `nsym=32` | `4 × (216, 180)` `nsym=36` | **2,352** | 4,704 | **47.04 KB/s** | 56.45 KB/s | **70.56 KB/s** | 22.3 s | **4.25×** |
| **3** | `BW-128` | `128×128` | None (B&W) | `0` | `8 × (238, 206)` `nsym=32` | — | **1,632** | 3,264 | **32.64 KB/s** | 39.17 KB/s | **48.96 KB/s** | 32.1 s | 2.95× |

> **Why Profile 3 is `BW-128` instead of 8-hue `YUV-128-8C`:** Empirical `1920×1080` `YUV_420_888` stress testing showed that 8-hue `YUV-128-8C` only adds +13% capacity over 4-hue `YUV-128` while failing under heavy specular glare (`+90`) and heavy defocus blur (`1.7 px`). Both `YUV-128` (4-hue) and `BW-128` (pure B&W glare-proof fallback) passed **100% (20/20 panes)** of the full stress matrix with **0 RS errors**.

---

## 3. Color Palettes (BT.601 YUV-Matched)

Grid cell index `0` is always Black; indices `1..num_hues` map to bright hues (`hue_sym = cell_idx - 1`):

| Index | Symbol | Name | RGB888 | Hex | BT.601 `Y` | `U` | `V` |
|---:|---:|---|---|---|---:|---:|---:|
| `0` | — | Black | `(0, 0, 0)` | `#000000` | `0.0` | `0.0` | `0.0` |
| `1` | `0` (`00`) | White | `(255, 255, 255)` | `#FFFFFF` | `255.0` | `0.0` | `0.0` |
| `2` | `1` (`01`) | Vivid Yellow | `(255, 230, 0)` | `#FFE600` | `211.3` | `-119.2` | `+31.2` |
| `3` | `2` (`10`) | Vivid Cyan | `(0, 235, 255)` | `#00EBFF` | `167.0` | `+49.7` | `-119.1` |
| `4` | `3` (`11`) | Vivid Magenta | `(255, 70, 210)` | `#FF46D2` | `141.3` | `+38.8` | `+81.1` |

- Minimum bright luminance: `Y = 141.3` (huge 141-unit separation from Black `Y = 0`).
- Minimum pairwise `(U, V)` Euclidean distance: `89.9`.

---

## 4. Dual-Pane `1920×1080` Canvas & Pane Grid Geometry

### 4.1 Fullscreen `1920×1080` Layout
- Background: dark gray `#0C0C0C`.
- Quiet zone: `Q = 3` white cells (`#FFFFFF`) on all 4 sides of each pane (`total_cells = G + 6`).
- **`G = 128` (`134` cells/pane):** `cell_px = 7` → `938×938 px` per pane; `x0 = 10`, center divider `24 px`, `x1 = 972`, `y0 = 71`.
- **`G = 96` (`102` cells/pane):** `cell_px = 9` → `918×918 px` per pane; `x0 = 24`, center divider `36 px`, `x1 = 978`, `y0 = 81`.

### 4.2 `G × G` Pane Internal Layout (100% `2×2` Macro-Cell Aligned)
Let `MG = G / 2` (`48` for `G=96`, `64` for `G=128`). Macro-cell `(mr, mc)` covers sub-cells `(2*mr + dr, 2*mc + dc)` for `dr, dc ∈ {0, 1}`.

1. **Four `8×8` Corner Finder Regions** (`4×4` macro-cells at TL, TR, BL, BR):
   - `7×7` concentric `1:1:3:1:1` Black/White finder at outer corner (`(0,0)`, `(0,G-7)`, `(G-7,0)`, `(G-7,G-7)`) + 1-cell White separator on the two inner sides.
2. **Outer 1-Macro-Cell (`2`-sub-cell) Border Ring** (`mr = 0`, `mr = MG-1`, `mc = 0`, `mc = MG-1` excluding corners):
   - **Top Border (`mr = 0`):**
     - Left tag copy: `mc = 4..15` (12 macro-cells, MSB-first `cw_top`, `0`=Black, `1`=White)
     - Calibration swatches: `mc = 16..MG-17`
     - Right tag copy: `mc = MG-16..MG-5` (identical `cw_top`)
   - **Bottom Border (`mr = MG-1`):**
     - Left tag copy: `mc = 4..15` (`cw_bot`)
     - Calibration swatches: `mc = 16..MG-17`
     - Right tag copy: `mc = MG-16..MG-5` (`cw_bot`)
   - **Left Border (`mc = 0, mr = 4..MG-5`):** Calibration swatches.
   - **Right Border (`mc = MG-1, mr = 4..MG-5`):** Calibration swatches.
   - **Swatch Sequence:** Ordered Top-middle → Bottom-middle → Left → Right, cycling `idx % (1 + num_hues)` (i.e. `[Black, White]` for BW; `[Black, White, Yellow, Cyan, Magenta]` for 4-hue).
3. **Data Macro-Cells:** All remaining `(mr, mc)` in row-major order:
   - `G = 96`: `M = 2,080` macro-cells (`8,320` sub-cells = `1,040` Stage-1 raw bytes).
   - `G = 128`: `M = 3,808` macro-cells (`15,232` sub-cells = `1,904` Stage-1 raw bytes).

---

## 5. Border Tag `(12, 6)` Linear Block Code (`d_min = 4`)

- 6-bit payload: `val6 = ((profile_id & 3) << 4) | ((pane_id & 1) << 3) | (frame_seq & 7)`.
- Systematic generator: `cw = (val6 << 6) | parity`, where `parity = XOR{ P[i] : (val6 >> i) & 1 == 1 }` with:
  `P = [0b111001, 0b110101, 0b101101, 0b011101, 0b110010, 0b001110]`.
- Masks: `TAG_MASK_TOP = 0x011`, `TAG_MASK_BOT = 0xFEE` (`cw_top = cw ^ 0x011`, `cw_bot = cw ^ 0xFEE`).
- Minimum 180°-rotation combined Hamming distance across all 64 codewords is `>= 4` (prevents upside-down mislock).
- Decoder decodes Top and Bottom (Hamming distance `<= 1`). If `val6_top != val6_bot`, **Rolling-Shutter Tear** is flagged immediately.

---

## 6. Pane Header, Two-Stage RS & Whitening

### 6.1 16-Byte Pane Header (Big-Endian, Start of Stage-1 Data)
| Offset | Type | Field | Description |
|---:|---|---|---|
| `0..1` | `uint16` | `magic_ver` | `0x4F32` (`"O2"`) |
| `2` | `uint8` | `meta_byte` | `(profile_id << 4) | (pane_id << 2) | (mode & 0x03)` |
| `3` | `uint8` | `flags` | `bit 0 = FLAG_HAS_META (0x01)`, `bit 1 = FLAG_DUAL_PANE (0x02)` |
| `4..5` | `uint16` | `session_id` | Session identifier |
| `6..9` | `uint32` | `frame_seq` | Monotonic frame sequence number (`frame_tag = frame_seq & 7`) |
| `10..11` | `uint16` | `payload_len` | Exact payload length (`<= profile.max_payload`) |
| `12..13` | `uint16` | `stage1_crc16` | CRC-16/CCITT-FALSE (`poly 0x1021, init 0xFFFF`) over `header[0..11] + s1_payload` |
| `14..15` | `uint16` | `full_crc16` | CRC-16/CCITT-FALSE over `header[0..11] + payload[0..payload_len-1]` |

### 6.2 Stage-1 & Stage-2 Encoding
1. Zero-pad `payload` to `profile.max_payload`. Split into `s1_payload` (length `stage1_data_bytes - 16`) and `s2_payload` (length `stage2_data_bytes`).
2. **Stage-1 RS:** Interleave-encode `header + s1_payload` across `rs1_blocks` blocks of `RS(rs1_n, rs1_k)` (byte `b` of codeword `i` placed at `i * rs1_blocks + b`).
3. **Stage-1 Whitening:** XOR with `xorshift32_bytes(seed1, stage1_raw_bytes)`, where:
   `seed1 = (0x56445332 ^ (profile_id << 24) ^ (pane_id << 16) ^ (frame_tag * 0x01010101)) & 0xFFFFFFFF`.
4. **Stage-2 RS (when `chroma_bits > 0`):** Interleave-encode `s2_payload` across `rs2_blocks` blocks of `RS(rs2_n, rs2_k)`, then XOR with `xorshift32_bytes(seed2, stage2_raw_bytes)`, where:
   `seed2 = (0x43485232 ^ (profile_id << 24) ^ (pane_id << 16) ^ (frame_tag * 0x13579BDF)) & 0xFFFFFFFF`.
   Unpack `C_fixed` `chroma_bits`-wide symbols MSB-first.
5. **Grid Mapping:** Macro-cell `m_idx` gets 4 luma bits from nibble `m_idx` of `s1_whitened` (high nibble for even `m_idx`, low nibble for odd `m_idx`, bits `3..0` → sub-cells `(0,0), (0,1), (1,0), (1,1)`). If `nibble != 0`, it consumes the next Stage-2 symbol `sym` (for the first `C_fixed` bright macro-cells) and sets all bright sub-cells to `1 + sym` (surplus bright macro-cells use `1` = White).

### 6.3 Two-Stage Optical Decoding
1. Detect 4-corner finders independently for Left and Right panes; compute local DLT homography `H`.
2. Verify Top/Bottom `(12, 6)` border tags (reject tears immediately).
3. Fit 2D linear Black & White illumination planes from border swatches (with 8×8 tile-adaptive fallback for severe center specular glare hotspots) and set luma threshold midway between Black and the dimmest bright hue.
4. Sample `Y` at sub-cell centers → de-whiten → Stage-1 RS decode → verify `stage1_crc16` → re-encode & re-whiten to recover **100% error-free luma mask `s1_clean`**.
5. For color profiles: sample border swatches in `U/V` (at `(px*0.5 - 0.25, py*0.5 - 0.25)`), fit 2D linear White-point `(U, V)` plane, compute median `(dU, dV)` centroids per hue. For the first `C_fixed` bright macro-cells in `s1_clean`, average `(U, V)` **strictly over verified bright sub-cells**, subtract local White-point drift, classify to nearest centroid → de-whiten → Stage-2 RS decode → verify `full_crc16`.

---

## 7. Transport Modes (Multi-Pane Unified)

### 7.1 Mode 0 — High-Speed File Transfer
- **6-byte File Subheader:** `block_id (uint32 BE) | total_blocks (uint16 BE)`.
- `block_id == 0x00FFFFFF` is `META`: `file_size (u32) | block_size (u16) | total_blocks (u16) | sha256 (32B) | mime_len (u8) | mime | name_len (u8) | name`.
- `0 <= block_id < K`: systematic source block; `block_id >= K`: deterministic LT fountain XOR droplet (`lt_droplet_indices(block_id, K)`).
- `META` emitted on frame `0` and every `16` frames. Both `P0` and `P1` feed directly into the same `FileTransferDecoder`.

### 7.2 Mode 1 — High-Quality Audio Streaming (`AM` / `CLEAR` / `FM`)
- **Bit-exact 4-bit IMA-ADPCM** (`adpcm2.py`), 50 ms independent chunks:
  - `0: AM` — `6,000 Hz`, `300` samples → **`153 B`/chunk** (`3.06 KB/s`)
  - `1: CLEAR` — `11,025 Hz`, `551` samples → **`278 B`/chunk** (`5.56 KB/s`)
  - `2: FM` — `22,050 Hz`, `1,102` samples → **`554 B`/chunk** (`11.08 KB/s`)
- **`(4, 2)` GF(256) MDS FEC:** Every 4 chunks form a group of 6 slots (`0..3` data, `4` = `d0^d1^d2^d3`, `5` = `d0^2*d1^4*d2^8*d3`). Any 4 of 6 recover all 4 chunks.
- **12-byte Audio Stream Header:** `tier_id (u8) | source_type (u8) | chunk_bytes (u16) | stream_pos_ms (u32) | item_count (u8) | fec_k=4 (u8) | fec_m=2 (u8) | flags (u8)`.
- **Item format:** `group_id (u32) | slot_idx (u8, 0..5) | chunk_bytes`.
- **1.0× Real-Time Pacing + 2.5 s Rolling Redundancy Sweep:** Primary slots emit at 1.0× wall-clock audio tempo; all spare pane slots sweep across the last 13 groups (2.5 s) interleaved newest-to-oldest across groups, feeding a **3.0 s jitter buffer** on the receiver.

### 7.3 Mode 2 — Safe Transmit (`MODE_SAFE_FILE = 2`)
- Content-addressed, generation-partitioned **GF(256) Random Linear Network Coding (RLNC)** with endless rateless carousel and persistent binary checkpointing (`OV2P`). See **Section 13** below for the complete bit-exact specification.

### 7.4 Mode 3 — Safe Audio (`MODE_SAFE_AUDIO = 3`)
- Never-skip optical audio streaming using systematic **(4, 4) GF(256) Cauchy MDS FEC**, time-diversity pane interleaving, an **8.0 s** deep redundancy carousel, an **8.0 s** receiver pre-roll buffer, and **400 ms** soft-stall late-FEC recovery (never snaps playhead forward). See **Section 14** below for the complete bit-exact specification.

---

## 13. OVDS v2.2 Safe Transmit (Mode 2 — GF(256) RLNC & Persistent Resume)

**Mode ID:** `MODE_SAFE_FILE = 2` (carried in Pane Header `meta_byte` low 2 bits; Modes 0 and 1 remain 100% untouched and backward-compatible).  
**Cross-Language Reference:** `reference/safe_file2.py`, `test_safe_file2.py`, `test_vectors_safe_file.json`

### 13.1 Deterministic Content-Addressed File ID
- `sha256 = SHA256(file_bytes)` (32 bytes).
- `file_id = uint32_be(sha256[0:4])` — full 32-bit content-addressed identifier stored in every Safe File subheader.
- Pane Header `session_id` (`uint16 BE`) = `(file_id >> 16) & 0xFFFF = uint16_be(sha256[0:2])`.
- Because `file_id` is derived purely from file content, restarting the sender on the same file produces the exact same `file_id` and `session_id`, enabling seamless receiver checkpoint resume across sender restarts and app kills.

### 13.2 Generation Partitioning & Block Sizing (`G_SIZE = 32`)
- `SAFE_SUBHEADER_SIZE = 16` bytes.
- `block_size = profile.max_payload - 16`:
  - `BW-96` (0): `848 B` | `YUV-96` (1): `1,238 B` | `YUV-128` (2): `2,336 B` | `BW-128` (3): `1,616 B`.
- `total_blocks = max(1, ceil(file_size / block_size))`.
- `num_gens = ceil(total_blocks / 32)` (generation size `G_SIZE = 32`).
- Generation `g ∈ [0, num_gens - 1]` covers global blocks `[g*32, min((g+1)*32, total_blocks))` of count `k_g ∈ [1, 32]`.
- Each block is `block_size` bytes; only the final block of the final generation is right-zero-padded if `file_size` is not a multiple of `block_size`.
- **Per-Generation CRC-32:** `gen_crc32 = CRC32_IEEE(file_bytes[start_byte : end_byte])` over the **concatenated unpadded bytes** of generation `g` (standard IEEE 802.3 `0xEDB88320`: Python `zlib.crc32`, Go `crc32.IEEE`, Java/Kotlin `java.util.zip.CRC32`).

### 13.3 16-Byte Safe File Subheader (Big-Endian)
| Offset | Type | Field | Description |
|---:|---|---|---|
| `0..3` | `uint32` | `file_id` | `uint32_be(sha256[0:4])` |
| `4` | `uint8` | `pkt_type` | `0 = META`, `1 = SYSTEMATIC`, `2 = RLNC_REPAIR` |
| `5..6` | `uint16` | `gen_id` | `0` for `META`; `0..num_gens-1` for data packets |
| `7` | `uint8` | `k_g` | `0` for `META`; `1..32` blocks in generation `gen_id` |
| `8..11` | `uint32` | `idx_or_seed` | `0` for `META`; `local_idx (0..k_g-1)` for `SYSTEMATIC`; `repair_seed (>= 1)` for `RLNC_REPAIR` |
| `12..15` | `uint32` | `gen_crc32` | `0` for `META`; IEEE CRC-32 of unpadded generation `gen_id` bytes |

### 13.4 Packet Bodies
1. **`pkt_type = 0` (`META`, sets `FLAG_HAS_META` in Pane Header):**
   - `file_size (u32 BE)` | `block_size (u16 BE)` | `total_blocks (u32 BE)` | `num_gens (u16 BE)` | `gen_size (u8 = 32)` | `sha256 (32 B)` | `mime_len (u8)` | `mime (UTF-8, <=127 B)` | `name_len (u8)` | `filename (UTF-8, <=255 B)`.
2. **`pkt_type = 1` (`SYSTEMATIC`):**
   - `block_size` bytes = `gen_blocks[gen_id][local_idx]` (implicit unit coefficient vector `e_{local_idx}`).
3. **`pkt_type = 2` (`RLNC_REPAIR`):**
   - `block_size` bytes = `out[b] = XOR_{j=0..k_g-1} gf_mul(coeffs[j], gen_blocks[gen_id][j][b])`, using the exact same GF(256) primitive polynomial `0x11D` as Section 2.

### 13.5 Deterministic SplitMix32 RLNC Coefficient PRNG
Portable 32-bit unsigned integer PRNG (use `Math.imul(a, b) >>> 0` in JavaScript, `uint32` in Go, `UInt` in Kotlin):

```
state = (file_id ^ ((gen_id * 0x9E3779B9) & 0xFFFFFFFF) ^ ((repair_seed * 0x85EBCA6B) & 0xFFFFFFFF)) & 0xFFFFFFFF
for j in 0 .. k_g - 1:
    state = (state + 0x9E3779B9) & 0xFFFFFFFF
    z = state
    z = ((z ^ (z >> 16)) * 0x85EBCA6B) & 0xFFFFFFFF
    z = ((z ^ (z >> 13)) * 0xC2B2AE35) & 0xFFFFFFFF
    z = (z ^ (z >> 16)) & 0xFFFFFFFF
    coeffs[j] = (z % 255) + 1    // guaranteed non-zero in GF(256) [1..255]
```

### 13.6 Safe Transmit Schedule (Sender)
- **`META` Beacon:** Emitted at `tick == 0`, `tick == 1`, and every `10` panes thereafter (`tick % 10 == 0`) so mid-stream joiners lock on within `<= 10` panes.
- **Redundancy Modes (Pass 1):**
  - `0 = STANDARD (+25%)`: 1 `RLNC_REPAIR` after every `4` `SYSTEMATIC` blocks.
  - `1 = HEAVY (+50%)`: 1 `RLNC_REPAIR` after every `2` `SYSTEMATIC` blocks.
  - `2 = PARANOID (+100%)`: 1 `RLNC_REPAIR` after every `1` `SYSTEMATIC` block.
  - If a generation ends with remaining systematic blocks since the last repair, emit 1 trailing `RLNC_REPAIR` for that generation.
- **Pass 2+ (Endless Rateless Carousel):** Cycles round-robin over `gen_id = 0 .. num_gens - 1`, incrementing per-generation `repair_seed` (`1, 2, 3, ...`) forever so every repair packet is algebraically fresh.
- **Optional `focus_gen_id`:** When `0 <= focus_gen_id < num_gens`, all non-META ticks emit `RLNC_REPAIR` packets exclusively for `focus_gen_id` (solo-boost for a lagging generation); `-1` disables focus.

### 13.7 Incremental GF(256) Gaussian Elimination Solver (Receiver)
- Each generation `g` maintains an upper-triangular row-echelon basis `pivots[0..k_g-1]` where `pivots[p]` has leading `1` at column `p` and zeros in columns `0..p-1`.
- Packets arriving **before `META`** are immediately reduced into their generation's basis (zero wasted panes on mid-stream join).
- On each incoming `SYSTEMATIC` (`e_idx`) or `RLNC_REPAIR` (`rlnc_coeffs`):
  1. Reduce against existing `pivots[col]` for each non-zero entry `c = coeff[col]`.
  2. At the first non-zero `col` with `pivots[col] == null`, multiply row by `gf_inv(c)`, store at `pivots[col]`, and increment `rank`.
  3. When `rank == k_g`, back-substitute from `r = k_g - 1` down to `0` to recover all `k_g` blocks, verify `CRC32(unpadded_gen_bytes) == gen_crc32`, and mark generation `g` **SOLVED** (freeing `pivots`). If `META` has not yet arrived and `CRC32(full_bytes) != gen_crc32` (partial final generation), hold in `PENDING_VERIFY` until `META` supplies `file_size`.
  4. **Self-Healing:** If `CRC32` mismatches after `unpadded_len` is known, clear `pivots` and reset `rank = 0` so the generation heals automatically from subsequent packets.
- Once `META` is present and all `num_gens` generations are **SOLVED**, concatenate unpadded generation bytes, slice to `file_size`, and verify full-file `SHA-256 == meta.sha256`.

### 13.8 Compact Binary Checkpoint Format (`OV2P`, Big-Endian)
Allows Android to persist progress to disk and resume seamlessly after app kills, camera lock losses, or sender restarts:

```
Header (14 bytes):
  magic            : 4 B  = "OV2P" (0x4F563250)
  version          : 1 B  = 1
  flags            : 1 B  = bit 0: has_meta (1 if META received)
  file_id          : 4 B  (uint32 BE)
  block_size       : 2 B  (uint16 BE)
  gen_size         : 1 B  (uint8, 32)
  reserved         : 1 B  = 0

If has_meta == 1:
  file_size        : 4 B  (uint32 BE)
  total_blocks     : 4 B  (uint32 BE)
  num_gens         : 2 B  (uint16 BE)
  sha256           : 32 B
  mime_len         : 1 B  + mime (UTF-8)
  name_len         : 1 B  + filename (UTF-8)

Generations Section:
  saved_gen_cnt    : 2 B  (uint16 BE)
  For each saved generation (sorted by gen_id):
    gen_id         : 2 B  (uint16 BE)
    k_g            : 1 B  (uint8)
    state          : 1 B  (1 = SOLVED, 2 = PARTIAL_PIVOTS, 3 = PENDING_VERIFY)
    gen_crc32      : 4 B  (uint32 BE)
    If state == 1 (SOLVED):
      data_len     : 4 B  (uint32 BE)
      data         : data_len bytes (unpadded generation bytes)
    If state == 2 (PARTIAL_PIVOTS):
      rank         : 1 B  (uint8, 1..k_g-1)
      For each active pivot (ascending pivot_col):
        pivot_col  : 1 B  (uint8)
        coeff_row  : k_g bytes
        data_row   : block_size bytes
    If state == 3 (PENDING_VERIFY):
      data         : k_g * block_size bytes

Trailer (4 bytes):
  checkpoint_crc32 : 4 B  (uint32 BE, IEEE CRC-32 over all preceding bytes)
```

---

## 14. OVDS v2.3 Safe Audio (Mode 3 — Never-Skip Streaming)

**Mode ID:** `MODE_SAFE_AUDIO = 3` (carried in Pane Header `meta_byte` low 2 bits; Modes 0, 1, and 2 remain 100% untouched and backward-compatible).  
**Cross-Language Reference:** `reference/safe_audio2.py`, `test_safe_audio2.py`, `test_vectors_safe_audio.json`

### 14.1 Design Goal & Real-World Headroom Math (~15 KB/s Dual-Pane Lock)
Safe Audio trades fidelity for uninterrupted, skip-free, click-free playout over noisy optical channels (~15 KB/s sustained real-world dual-pane throughput):
- **Default Tier:** `0 = AM` (`6,000 Hz`, `300 samples / 50 ms` = `153 B/chunk` = `3.06 KB/s` raw, `3.16 KB/s` with 5-byte item header).
- **Optional Tier:** `1 = CLEAR` (`11,025 Hz`, `551 samples / 50 ms` = `278 B/chunk` = `5.56 KB/s` raw). `2 = FM` (`22,050 Hz`, `11.08 KB/s`) is supported by the wire format but **not recommended** in the Safe Audio UI because headroom at 15 KB/s is only `1.35×`.
- **Headroom at 15.0 KB/s (AM 6 kHz):**
  - `15,000 / 3,060 = 4.90×` raw payload headroom (`~94.9 items/s` delivered vs `20 data chunks/s` needed = `4.75×` net item headroom).
  - Under **40% random pane drops** (`9.0 KB/s` surviving = `~57 items/s`), surviving delivery is still **`2.85×`** the 20 slots/s minimum required by `(4, 4)` MDS.
  - `max_items_per_pane = max(1, (profile.max_payload - 12) // (5 + chunk_bytes))`:
    - `AM (153 B)`: `BW-96 = 5`, `YUV-96 = 7`, `BW-128 = 10`, `YUV-128 = 14` items/pane.
    - `CLEAR (278 B)`: `BW-96 = 3`, `YUV-96 = 4`, `BW-128 = 5`, `YUV-128 = 8` items/pane.

### 14.2 12-Byte Safe Audio Stream Header & Item Layout (Big-Endian)
Reuses Mode 1's exact 12-byte stream header footprint and 5-byte item header:

| Offset | Type | Field | Description |
|---:|---|---|---|
| `0` | `uint8` | `tier_id` | `0 = AM (default)`, `1 = CLEAR`, `2 = FM` |
| `1` | `uint8` | `source_type` | `0 = FILE`, `1 = MIC` |
| `2..3` | `uint16` | `chunk_bytes` | `153` (AM), `278` (CLEAR), or `554` (FM) |
| `4..7` | `uint32` | `elapsed_ms` | Sender wall-clock stream position in milliseconds |
| `8` | `uint8` | `item_count` | Number of items in this pane (`1 .. max_items_per_pane`) |
| `9` | `uint8` | `k_data` | Always `4` (ADPCM data chunks per 200 ms group) |
| `10` | `uint8` | `n_parity` | Always `4` (GF(256) MDS parity slots per group; total `N = 8`) |
| `11` | `uint8` | `flags` | `bit 0 = EOS (0x01)`; `bits 1..2 = redundancy_mode (0..2) << 1`; `bits 3..7 = 0` |

Followed by `item_count` packed items, each `5 + chunk_bytes` bytes:
- `gid (uint32 BE)` | `sidx (uint8, 0..7)` | `slot_data (chunk_bytes B)`
- `sidx ∈ 0..3` are systematic ADPCM data chunks `d0..d3` (`chunk_id = gid * 4 + sidx`).
- `sidx ∈ 4..7` are systematic `(4, 4)` GF(256) MDS parity slots `p0..p3`.

### 14.3 Systematic `(4, 4)` GF(256) Cauchy MDS Code (`poly = 0x11D`)
Each 4-chunk group `[d0, d1, d2, d3]` is encoded independently per byte column into 8 slots using generator matrix `G = [I_4 ; P]` over `GF(256)` (`0x11D`, same `gf_mul` / `gf_inv` as Section 2).

The `4×4` parity matrix `P` is a column-normalized Cauchy matrix with `x = (0, 1, 2, 3)`, `y = (4, 5, 6, 7)`, `P[r][c] = gf_mul(y[c], gf_inv(x[r] ^ y[c]))`:

```
Slot 4 (Parity 0): [  1,   1,   1,   1]   (pure XOR: d0 ^ d1 ^ d2 ^ d3)
Slot 5 (Parity 1): [166,  70, 187, 123]   (0xA6, 0x46, 0xBB, 0x7B)
Slot 6 (Parity 2): [245, 104, 143,  82]   (0xF5, 0x68, 0x8F, 0x52)
Slot 7 (Parity 3): [210, 143, 245, 200]   (0xD2, 0x8F, 0xF5, 0xC8)
```

Because every square submatrix of `G` is invertible over `GF(256)`, **any 4 of the 8 slots** (`C(8, 4) = 70` combinations) uniquely recover all 4 data chunks via `4×4` Gauss-Jordan inversion over `GF(256)`.

### 14.4 SafeAudioEncoder Schedule (1.000× Pacing, Time-Diversity Interleaving & 8.0 s Carousel)
1. **Exact 1.000× Wall-Clock Pacing:** `due_chunk = floor(elapsed_ms / 50) + look_ahead`, `due_group = min(num_groups, max(1, ceil(due_chunk / 4)))`. Never races ahead of real time.
2. **Time-Diversity Pane Interleaving:** Every pane is always filled to `max_items_per_pane`, placing **at most 1 slot per group in any single pane** whenever `active_groups >= max_items_per_pane`. Dropping a pane therefore loses at most 1 of a group's 8 MDS slots rather than wiping out an entire group at once.
3. **Primary Pass:** Iterates `gid = 0 .. due_group - 1` (oldest unfinished due groups first) and emits `primary_slot_cursor[gid]` (`0..7`), advancing by 1 per group per pane.
4. **Deep 8.0 s Redundancy Carousel (`carousel_groups = 40` groups = 160 chunks = 8.0 s):**
   - Each group maintains its own `carousel_slot_cursor[gid]` so every carousel visit emits the next distinct MDS slot in cycle order (zero aliasing as the active window grows).
   - **`0 = STANDARD`:** `look_ahead = +4` chunks (`200 ms`), sweeps `40` groups newest-to-oldest, slot order `(0,1,2,3,4,5,6,7)`.
   - **`1 = HEAVY` (default):** `look_ahead = +8` chunks (`400 ms`), sweeps `40` groups newest-to-oldest, **parity-first** slot order `(4,5,6,7,0,1,2,3)`.
   - **`2 = PARANOID`:** `look_ahead = +12` chunks (`600 ms`), picks groups in the 8.0 s window minimizing `(carousel_tx_count[gid], gid)` (rarest retransmitted, tie-breaking by oldest group closest to aging out), parity-first slot order `(4,5,6,7,0,1,2,3)`.
5. **EOS:** `flags |= 0x01` once all primary slots across all groups are emitted and `elapsed_ms >= total_chunks * 50`.

### 14.5 SafeAudioDecoder & Soft-Stall Playout Semantics (Receiver)
1. **Ingest & `(4, 4)` MDS Recovery:** Any received `sidx < 4` is immediately inserted into `ready_chunks`. Once `len(group_slots[gid]) >= 4`, `mds_decode_group_4_4` recovers all 4 data chunks into `ready_chunks` and marks `gid` solved.
2. **8.0 s Pre-Roll Jitter Buffer:** Playout begins once `(max_chunk_seen - next_play_chunk_id + 1) >= 160` chunks (`8,000 ms`) or `EOS` is received.
3. **400 ms Soft-Stall (Never Snap Forward):** When `next_play_chunk_id` is missing from `ready_chunks`, the player **holds the playhead** and outputs silence for up to `max_stall_ms = 400 ms` waiting for late FEC recovery. If the chunk arrives during the stall, `stall_ms` resets to `0` and playout resumes seamlessly with zero lost audio. Only if `stall_ms` reaches `400 ms` does the receiver conceal that single 50 ms chunk (`conceal_chunk`, fading to silence after 3 consecutive misses) and advance `next_play_chunk_id += 1`. **Safe Audio NEVER snaps the playhead forward by multiple seconds.**
4. **Auto-Save WAV Compatibility:** Decoded 16-bit mono PCM chunks are identical to Mode 1 (`adpcm2.decode_chunk`), feeding `WavStreamRecorder` without modification.

---

## 15. OVDS v2.4 — Two-Way ACK-Accelerated File Transfer

**Cross-Language Reference:** `reference/two_way_ack2.py`, `test_two_way2.py`, `test_vectors_two_way.json`

OVDS v2.4 is a **100% additive overlay** on Mode 2 Safe File (`MODE_SAFE_FILE = 2`). Modes 0, 1, 2, and 3 remain completely untouched and retain all unidirectional defaults.

### 15.1 Channel Architecture (Screen-to-Screen Front Camera / Webcam)
- **Forward Channel (Zero Breaking Changes):** Transmits standard **Mode 2 Safe File** packets (same `file_id`, `G_SIZE = 32`, GF(256) RLNC, per-generation CRC-32, final SHA-256, and `OV2P` disk resume checkpoints). For front-camera / screen-to-screen Two-Way transfers, the sender renders **single-pane** grids (`BW-96` default for Phone↔Phone, `YUV-96` optional for sharper displays) with `FLAG_DUAL_PANE` cleared so the entire screen shows one crisp, large-module pane while the front camera / laptop webcam listens for ACKs.
- **Return Channel (`ACK-48`):** The receiver continuously flashes an ultra-coarse `48×27` pure B&W optical pane reporting completed generations, exact RLNC rank deficits, and final SHA-256 verification.
- **Seamless One-Way Fallback:** If the return camera loses lock (glare, obstruction, or talking to a one-way peer) for more than `ack_timeout_s = 3.0 s`, the sender automatically falls back to standard Mode 2 Pass 1 / Pass 2+ carousel over unconfirmed generations. Transfers never stall.

### 15.2 `ACK-48` Optical Pane Geometry & `RS(130, 98)`
Designed specifically for soft, fixed-focus phone front cameras and 720p laptop webcams at 25–40 cm (each module is 2× wider and 4× larger in area than `BW-96`):

| Parameter | Value | Notes |
|---|---|---|
| Grid Dimensions | `48 × 27` | Exact 16:9 aspect ratio (`1,296` total cells) |
| Quiet Zone | `Q = 3` white modules | Full canvas `54 × 33` modules (centered on `#0C0C0C`) |
| Corner Finders | 4 × `7×7` (`1:1:3:1:1`) in `8×8` corners | Reuses exact `_draw_finder` & `vision2` bloom-invariant detector |
| Finder Origins `(r0, c0)` | `(0,0)`, `(0,41)`, `(20,0)`, `(20,41)` | 1-module white quiet border on inner sides of each `8×8` corner |
| Finder Centers `(x, y)` | `(3.5,3.5)`, `(44.5,3.5)`, `(3.5,23.5)`, `(44.5,23.5)` | Landscape center aspect ratio `41.0 / 20.0 = 2.05` |
| Corner Exclusion Cells | `4 × (8 × 8) = 256` | Excluded from data mapping |
| Data Cells / Bits | `1,296 - 256 = 1,040` bits | **`130` bytes exact (0 wasted padding bits)** |
| Error Correction | **`RS(130, 98)`** over `GF(256)` | `poly = 0x11D`, `FCR = 0`, `nsym = 32`, **`t = 16` byte-error correction** |
| Whitening Mask | `xorshift32_bytes(0x4F563241, 130)` | Seed = ASCII `"OV2A"` (`0x4F563241`); guarantees ~50/50 B/W balance |
| Bit Mapping | Row-major, MSB-first | `grid[r][c] = (whitened[i] >> (7 - b)) & 1` (`0`=Black, `1`=White) |

### 15.3 Orientation, Aspect Ratio & Front-Camera Mirror Resilience
Front cameras (Android CameraX `LENS_FACING_FRONT` and browser `getUserMedia` webcams) frequently deliver horizontally mirrored video frames, and handheld phones may be inverted (`180°`) or held in portrait (`90°`):
1. **Multiscale Finder Detection:** Because `ACK-48` modules are large (`20–36 px` on 1080p), the decoder runs `vision2.detect_finder_clusters` on a 2× downsampled `Y` plane first (bringing modules into the `10–18 px` sweet spot and cutting CPU cost 4×), with full-res (distant phones) and 3× downsampled (very close phones) fallbacks.
2. **Rectangular Quad Ordering:** Accepts landscape aspect ratios `1.20–3.40` (nominal `2.05`) and 90°-rotated portrait ratios `0.29–0.84` (rotating the corner mapping so the long axis maps to 48 columns).
3. **4-Symmetry Trial:** After homography warp and 2D illumination-plane (plus local-tile fallback) thresholding, the decoder tests all 4 symmetries on the `27×48` binary matrix:
   - `normal` (`grid`), `flip_h` (`grid[:, ::-1]` — horizontally mirrored front camera), `rot180` (`grid[::-1, ::-1]`), and `flip_v` (`grid[::-1, :]`).
   - Protected jointly by `RS(130, 98)` (`nsym = 32`), magic `"OV2A"`, `version == 1`, `state <= 3`, `deficit_count <= 8`, and IEEE `CRC-32`, eliminating false positives across all 4 orientations.

### 15.4 `AckPacket` Binary Wire Format (98 Bytes Fixed, Big-Endian)

| Offset | Type | Field | Description |
|---:|---|---|---|
| `0` | `4 B` | `magic` | `"OV2A"` (`0x4F563241`) |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `state` | `0 = LISTENING`, `1 = RECEIVING`, `2 = COMPLETE_VERIFIED`, `3 = HASH_MISMATCH` |
| `6` | `uint16` | `ack_seq` | Monotonic receiver ACK counter (wraps mod 65536; measures return liveness) |
| `8` | `uint32` | `file_id` | Mode 2 `file_id` (`0` when `LISTENING`) |
| `12` | `uint16` | `total_gens` | Total generations from `META` (`0` if `META` not yet received) |
| `14` | `uint16` | `completed_gens` | Count of SOLVED & CRC-32 verified generations |
| `16` | `uint16` | `bitmap_base_gen` | Starting generation index for `gen_bitmap` (byte-aligned in 8-gen steps when `total_gens > 384`) |
| `18` | `48 B` | `gen_bitmap` | `384` bits (`bit j = (gen_bitmap[j >> 3] >> (j & 7)) & 1` is `1` iff gen `bitmap_base_gen + j` is SOLVED) |
| `66` | `uint8` | `deficit_count` | Number of valid entries in `priority_deficits` (`0..8`) |
| `67` | `24 B` | `priority_deficits` | `8` fixed 3-byte tuples `(gen_id: uint16 BE, missing_rank: uint8)`; unused slots zero-filled |
| `91` | `uint8` | `rx_fps_x10` | Receiver measured forward pane decode rate × 10 (clamped `0..255`) |
| `92` | `uint16` | `reserved` | `0x0000` |
| `94` | `uint32` | `crc32` | IEEE CRC-32 over bytes `0..93` |

### 15.5 `SafeFileAckScheduler` & `SafeFileAckResponder` Semantics
- **`SafeFileAckResponder` (Receiver):** Inspects `SafeFileDecoder` state, sets `state` (`LISTENING`, `RECEIVING`, `COMPLETE_VERIFIED`, or `HASH_MISMATCH`), slides `bitmap_base_gen` past solved generations for files with `>384` generations, sets solved bits in `gen_bitmap`, and populates `priority_deficits` with up to 8 lowest incomplete generations and their exact `missing_rank = max(1, k_g - rank)`.
- **`SafeFileAckScheduler` (Sender):** Wraps `SafeFileEncoder` without modifying Mode 2:
  1. **Immediate Stop:** On `state == COMPLETE_VERIFIED` for matching `file_id`, sets `complete_verified = True` and stops emitting frames.
  2. **Confirmed-Generation Skipping:** Adds every set bit in `gen_bitmap` to `confirmed_gens`; confirmed generations are skipped forever.
  3. **Targeted Deficit Repairs:** When ACKs are active (`now_s - last_ack_time <= 3.0 s`), after a generation's Pass-1 systematic sweep completes (or when a resumed partial transfer reports `missing_rank < remaining_systematic`), enqueues `missing_rank + deficit_margin` (default `margin = 1`) fresh linearly independent RLNC repair packets for each priority deficit generation.
  4. **META Economy:** Emits `META` on ticks `0, 1`, every 5 ticks until `total_gens > 0` is acknowledged, and suppresses redundant `META` frames once `receiver_has_meta == True` while ACKs are active.
  5. **3.0 s Automatic Fallback:** If no valid ACK arrives within `3.0 s`, seamlessly reverts to standard Mode 2 Pass 1 / Pass 2+ round-robin carousel over unconfirmed generations, resuming deficit-driven scheduling the instant a fresh ACK is decoded.

---

## 16. OVDS v2.5 Quantum-Resistant Encryption (Files & Safe Audio)

OVDS v2.5 adds optional, end-to-end **quantum-resistant encryption** above the optical error-correction layer for both **file transfers** (Mode 0 / Mode 2 Safe File / v2.4 Two-Way ACK) and **Safe Audio streaming** (Mode 3). All v2.0–v2.4.3 unencrypted protocols remain 100% backward-compatible and untouched when encryption is disabled.

### 16.1 Cryptographic Primitives
- **Symmetric File AEAD:** `AES-256-GCM` (32-byte key, 12-byte nonce, 16-byte authentication tag appended to ciphertext).
- **Symmetric Audio Stream Cipher:** `AES-256-CTR` (32-byte key, 16-byte deterministic IV per 50 ms chunk; **0 bytes overhead per audio chunk**).
- **Password KDF:** `PBKDF2-HMAC-SHA256` with default `200,000` iterations (stored as big-endian `uint32` in headers) and 16-byte random salt producing a 32-byte key.
- **Hybrid Post-Quantum Asymmetric KEM:** Combines classical `X25519` (RFC 7748: 32 B public key, 32 B private key, 32 B shared secret) with `ML-KEM-768` (NIST FIPS 203: 1,184 B encapsulation key, 64 B `(d || z)` seed decapsulation key, 1,088 B ciphertext, 32 B shared secret).
  - **Hybrid Shared Secret Combiner (`HKDF-SHA256`, RFC 5869):**
    - `ikm  = ss_mlkem (32 B) || ss_x25519 (32 B)` (64 bytes)
    - `salt = ASCII("OV2E-HYBRID-V1")` (14 bytes)
    - `info = eph_x25519_pub (32 B) || mlkem768_ct (1088 B)` (1,120 bytes)
    - `dek  = HKDF-SHA256(ikm, salt, info, len=32)`
  - **Public Key Fingerprint:**
    - `fp_bytes = SHA-256(x25519_pub (32 B) || mlkem768_pub (1184 B))[0..8]` (8 bytes)
    - Human display fingerprint: uppercase hex of first 4 bytes formatted `XXXX-XXXX` (e.g., `A3F1-9C04`).
    - Full 8-byte `fp_bytes` is embedded in Mode 2 headers for recipient key matching.

### 16.2 Portable Key Files (`.optikey` JSON)
- **Public Key File (`*.optikey.pub.json` or `*.optikey`):**
  ```json
  {
    "format": "optistream-pubkey-v1",
    "label": "Brant Phone",
    "createdAt": "2026-12-27T00:00:00Z",
    "fingerprint": "XXXX-XXXX",
    "fingerprintHex": "<16-hex-chars of 8-byte fp_bytes>",
    "x25519PubB64": "<base64 of 32 bytes>",
    "mlkem768PubB64": "<base64 of 1184 bytes>"
  }
  ```
- **Private Keypair File (`*.optikey`):**
  ```json
  {
    "format": "optistream-keypair-v1",
    "label": "Brant Phone",
    "createdAt": "2026-12-27T00:00:00Z",
    "fingerprint": "XXXX-XXXX",
    "fingerprintHex": "<16-hex-chars>",
    "x25519PubB64": "<base64 of 32 bytes>",
    "mlkem768PubB64": "<base64 of 1184 bytes>",
    "encrypted": false,
    "x25519PrivB64": "<base64 of 32 bytes>",
    "mlkem768SeedB64": "<base64 of 64 bytes (d||z)>"
  }
  ```
  When `"encrypted": true`, `x25519PrivB64` and `mlkem768SeedB64` are omitted and replaced by `"privEncB64"`, which is a Base64-encoded Mode 1 `OV2E` password-encrypted envelope whose inner filename is `"keypair.bin"` and inner payload is the 96-byte concatenation `x25519Priv (32 B) || mlkem768Seed (64 B)`.

### 16.3 Optical Public Key Bundle (`OV2K`)
Transmitted visually over **Mode 2 Safe File** (`MODE_SAFE_FILE`, `G_SIZE=32`, continuous carousel loop, filename `<sanitized-label>.optikey.pub`) so GF(256) RLNC + Reed-Solomon + SHA-256 guarantee drop-proof delivery even under heavy frame loss.

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2K"` |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `label_len` | `0..64` |
| `6` | `label_len B` | `label` | UTF-8 key label |
| `6+L` | `32 B` | `x25519_pub` | Raw X25519 public key |
| `38+L` | `1184 B` | `mlkem768_pub` | Raw FIPS 203 ML-KEM-768 encapsulation key |
| `1222+L` | `uint32` | `crc32` | IEEE CRC-32 (big-endian) over bytes `0..(1221+L)` |

Total size: `1,226 + label_len` bytes (~1.25 KB).

### 16.4 Encrypted File Envelope (`OV2E`)
Wraps any file above Mode 0 / Mode 2 Safe File / v2.4 Two-Way ACK. Sent with transport filename `encrypted.ov2e` so the real filename is hidden over the air.

- **Inner Plaintext:** `uint16_be(name_len) || utf8(original_filename) || raw_file_bytes`
- **Common Prefix (6 bytes):** `magic = "OV2E"` (4 B) || `version = 1` (1 B) || `mode` (1 B: `1` = Password, `2` = Hybrid PQ).
- **Mode 1 — Password (`header_len = 38 B`):**
  - `6..22`: `salt` (16 B)
  - `22..26`: `iterations` (`uint32` BE, default `200,000`)
  - `26..38`: `nonce` (12 B)
  - `38..`: `AES-256-GCM(key=PBKDF2-HMAC-SHA256(pw, salt, iter), nonce=nonce, aad=header[0..38], plaintext=inner)` (ciphertext + 16 B tag)
- **Mode 2 — Hybrid PQ (`header_len = 1,146 B`):**
  - `6..14`: `recipient_fp` (8 B `fp_bytes`)
  - `14..46`: `eph_x25519_pub` (32 B)
  - `46..1134`: `mlkem768_ct` (1,088 B)
  - `1134..1146`: `nonce` (12 B)
  - `1146..`: `AES-256-GCM(key=HKDF(ss_mlkem||ss_x25519), nonce=nonce, aad=header[0..1146], plaintext=inner)` (ciphertext + 16 B tag)

In both modes, `aad` equals the exact header bytes preceding the ciphertext, authenticating magic, version, mode, KDF/KEM parameters, and nonce against tampering.

### 16.5 Encrypted Safe Audio Stream (`OV2S` + Mode 3 Safe Audio)
Provides quantum-resistant audio streaming with **0 bytes per-chunk overhead**, **wrong-key protection** (never outputs static), and **late-join key recovery**.

- **Encrypted Flag in Safe Audio Header:** Bit 3 (`0x08`) of the 12-byte Safe Audio `flags` field is reserved as `SAFE_AUDIO_FLAG_ENCRYPTED = 0x08` (bits 0..2 remain `EOS = 0x01` and `REDUNDANCY = (flags >> 1) & 0x03`). Receivers MUST NOT decode audio panes with `SAFE_AUDIO_FLAG_ENCRYPTED` set until the stream key is derived and verified.
- **Stream Key (`stream_key`, 32 B) & Key Check (`key_check`, 4 B):**
  - Mode 1 (Password): `stream_key = PBKDF2-HMAC-SHA256(password, salt16, iterations)`
  - Mode 2 (Hybrid PQ): `stream_key = HKDF-SHA256(ss_mlkem || ss_x25519, "OV2E-HYBRID-V1", eph_x25519_pub || mlkem768_ct, 32)`
  - `key_check = SHA-256("OV2S-CHECK-V1" || stream_key)[0..4]`
- **Per-Chunk Cipher (`AES-256-CTR`, 0 bytes overhead):**
  - `chunk_iv (16 B) = SHA-256("OV2S-CTR-V1" || uint32_be(session_id) || uint32_be(chunk_id))[0..16]`
  - Each 50 ms IMA-ADPCM chunk is XORed with `AES-256-CTR(key=stream_key, iv=chunk_iv)` **before** 4-chunk Cauchy `(4, 4)` MDS grouping on the sender, and **after** Cauchy recovery (before ADPCM decode) on the receiver.
- **Key Beacon Framing (`OV2S`, max fragment payload `768 B`):**
  Sent as Mode 3 (`MODE_SAFE_AUDIO`) panes whose payload begins with ASCII `"OV2S"` (unambiguous against normal Safe Audio headers whose first byte `tier_id` is `0..2`).

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2S"` |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `crypto_mode` | `1` = Password, `2` = Hybrid PQ |
| `6` | `uint32` | `session_id` | Stream session ID (big-endian) |
| `10` | `uint8` | `frag_idx` | `0 .. frag_count-1` |
| `11` | `uint8` | `frag_count` | `1` for Password, `2` for Hybrid PQ |
| `12` | `uint16` | `total_len` | Total key-material bytes (`20` for Mode 1, `1128` for Mode 2) |
| `14` | `4 B` | `key_check` | `SHA-256("OV2S-CHECK-V1" || stream_key)[0..4]` |
| `18` | `uint32` | `whole_crc32` | IEEE CRC-32 of complete reassembled key material |
| `22` | `var` | `frag_bytes` | Slice `[frag_idx*768 : min((frag_idx+1)*768, total_len)]` |

- **Key Material Layouts:**
  - Mode 1 (`20 B`, 1 fragment): `salt (16 B) || uint32_be(iterations) (4 B)`
  - Mode 2 (`1,128 B`, 2 fragments of `768 B` + `360 B`): `recipient_fp (8 B) || eph_x25519_pub (32 B) || mlkem768_ct (1,088 B)`
- **Interleaving Cadence:** Sender emits a 4-pane beacon burst at stream start (covering all fragments) and interleaves 1 beacon fragment every 10 audio panes (~0.8 s) so late-joining or lossy receivers reassemble and verify the key within ~1–2 s.

---

## 17. OVDS v2.6 — Quick Text & Multi-File/Folder Bundles

OVDS v2.6 introduces two application-layer filename conventions—**Quick Text** and **Multi-File/Folder Bundles**—that ride cleanly on top of **Mode 2 Safe File** (Section 13) and **OVDS v2.5 Encryption (`OV2E`, Section 16.4)** with zero changes to the optical frame format, FEC, or cryptographic envelopes.

### 17.1 Design Goals & Backward Compatibility
- **Zero wire-format breakage:** Older v2.2–v2.5 receivers decode both payloads as ordinary files (a UTF-8 text file or a standard `.zip` archive) without error.
- **Full encryption transparency:** When OVDS v2.5 `OV2E` encryption (Password or Hybrid PQ X25519 + ML-KEM-768) is enabled, the reserved filename is stored inside the authenticated `OV2E` inner plaintext (`uint16_be(name_len) || utf8(original_filename) || raw_file_bytes`), while the outer transport filename remains `encrypted.ov2e`. Upon successful decryption, v2.6 receivers inspect the recovered inner filename and dispatch identically to an unencrypted transfer.

### 17.2 Quick Text (`__optistream_text__.optitext`)
- **Reserved Filename:** `__optistream_text__.optitext` (exact case-sensitive match).
- **MIME Type:** `text/plain; charset=utf-8` (informational).
- **Payload:** Raw UTF-8 plain text bytes with **no wrapper JSON or extra framing**. Any text editor or older receiver can open the payload directly.
- **Receiver Behavior (v2.6+):**
  - When a completed Mode 2 Safe File (or decrypted `OV2E` envelope) has filename `__optistream_text__.optitext`, the receiver decodes the payload as UTF-8 text, displays it in a Quick Text viewer/card, and copies it directly to the device clipboard (or offers one-tap copy if background clipboard restrictions apply).
  - Empty payloads (`0` bytes) MUST NOT crash the receiver.

### 17.3 Multi-File / Folder Bundles (`<sanitized_name>.optibundle.zip`)
- **Reserved Filename Suffix:** `.optibundle.zip` (case-insensitive suffix check; e.g., `my-folder.optibundle.zip` or `optistream-bundle-3files.optibundle.zip`).
- **MIME Type:** `application/zip`.
- **Payload:** Standard PKZIP archive using `DEFLATE` compression (or `STORE` for incompressible files).
- **Entry Path Conventions & Zip Slip Protection:**
  - Every archive entry MUST use relative POSIX paths (`/` separators, no leading `/`, no Windows drive prefix such as `C:`, no `..` traversal segments, no NUL bytes, and no empty path segments).
  - **Sender Sanitization:** Senders MUST normalize `\` → `/`, strip leading `/` and drive letters, reject `..` traversal or empty names, and deduplicate colliding paths (case-insensitively, e.g., appending `_2`, `_3` before the file extension).
  - **Receiver Sanitization (Mandatory Defense-in-Depth):** Receivers MUST independently validate every ZIP entry before extraction: reject or skip any entry containing `..`, leading `/`, drive prefixes, or symlinks, and verify that the canonical resolved destination path stays strictly inside the target extraction directory (preventing Zip Slip).
- **Receiver Behavior (v2.6+):**
  - When a completed Mode 2 Safe File (or decrypted `OV2E` envelope) ends with `.optibundle.zip`, the receiver automatically extracts all valid entries into a dedicated subfolder derived from `<sanitized_name>` (preserving nested relative directories) and displays the extracted file list/count to the user.

### 17.4 Interaction with OVDS v2.5 Encryption (`OV2E`)
| Feature | Outer Transport Filename (Plain) | Outer Transport Filename (Encrypted `OV2E`) | Inner `OV2E` Filename |
| --- | --- | --- | --- |
| Single File | `report.pdf` | `encrypted.ov2e` | `report.pdf` |
| Quick Text | `__optistream_text__.optitext` | `encrypted.ov2e` | `__optistream_text__.optitext` |
| Folder / Multi-File Bundle | `<name>.optibundle.zip` | `encrypted.ov2e` | `<name>.optibundle.zip` |

Because the reserved filename is sealed inside the `OV2E` AES-256-GCM ciphertext, an observer watching the screen cannot distinguish an encrypted Quick Text snippet from an encrypted folder bundle or single file except by approximate payload length.

---

## 18. OVDS v2.7 — Live Microphone & Desktop Audio Streaming *(Removed in v2.9.1)*

> **Status (v2.9.1):** Removed from both the Windows sender and Android app. Safe Audio file streaming (Mode 3, §14) and Legacy Mode 1 audio-file streaming remain fully supported with OV2S encryption and OV2T sender signatures. The `SAFE_AUDIO_FLAG_LIVE` (`0x10`) wire bit is reserved for backwards compatibility on the Android receiver.

OVDS v2.7 extends **Mode 3 Safe Audio** (Section 14) to support real-time optical voice and system-audio links — feeding live microphone input or Windows desktop/system audio straight into the existing `(4, 4)` GF(256) Cauchy MDS + IMA-ADPCM + OVDS v2.5 encryption pipeline with zero regression to file-based Safe Audio.

As of Windows v2.8.4, all live microphone and desktop audio from the Windows sender is started in **🎵 Safe Audio & Live**. The separate legacy **🎤 Live Microphone** tab has been removed. Legacy Mode 1 remains available in **🎵 Safe Audio & Live** for audio files, and Android continues to receive legacy Mode 1 audio. The wire formats are unchanged.

### 18.1 Wire Convention — `SAFE_AUDIO_FLAG_LIVE = 0x10`
Bit 4 of the 12-byte Mode 3 Safe Audio stream header `flags` field (offset `11`) is assigned to `LIVE`:

| Bit | Mask | Constant | Meaning |
|---:|---:|---|---|
| `0` | `0x01` | `SAFE_AUDIO_FLAG_EOS` | End of stream (file end or live sender pressed Stop) |
| `1..2` | `0x06` | `redundancy_mode << 1` | `0 = STANDARD`, `1 = HEAVY`, `2 = PARANOID` |
| `3` | `0x08` | `SAFE_AUDIO_FLAG_ENCRYPTED` | OVDS v2.5 per-chunk AES-256-CTR + `OV2S` key beacons |
| `4` | `0x10` | `SAFE_AUDIO_FLAG_LIVE` | **OVDS v2.7:** Live microphone / desktop audio stream |
| `5..7` | `0xE0` | Reserved | Must be `0` |

- `source_type` (offset `1`) is set to `1` (`AUDIO_SOURCE_MIC`) for all live sources (both microphone and desktop/system audio) so older receivers expecting `source_type ∈ {0, 1}` remain fully compatible.
- Audio sample rate, chunk duration (`50 ms`), IMA-ADPCM encoding (`AM = 6,000 Hz / 153 B`, `CLEAR = 11,025 Hz / 278 B`, `FM = 22,050 Hz / 554 B`), `(4, 4)` Cauchy MDS FEC, and the 8.0 s redundancy carousel are unchanged.

### 18.2 Receiver Pre-Roll & Live Playout Behavior
- **Reduced Live Pre-Roll (`SAFE_AUDIO_LIVE_JITTER_MS = 2000` ms):** When a v2.7 receiver observes `SAFE_AUDIO_FLAG_LIVE` before playout starts, it switches its jitter buffer target from `8.0 s` (160 chunks) to **`2.0 s` (40 chunks)** to keep end-to-end conversational/monitoring latency low (~2.2–2.6 s).
- **Soft-Stall Preserved:** The `400 ms` soft-stall late-FEC recovery budget is kept unchanged, preventing multi-second playhead snaps.
- **UI Indicator:** Receivers display a **🔴 LIVE** badge while playing a `LIVE`-flagged stream.

### 18.3 Unknown Length & EOS-on-Stop Flush Tail
- Live streams have no known total length; `SAFE_AUDIO_FLAG_EOS` remains `0` for the entire broadcast while `SAFE_AUDIO_FLAG_LIVE` is `1`.
- When the sender presses **Stop** (or the browser ends the capture track), the sender:
  1. Pads any partial 50 ms PCM buffer / incomplete 4-chunk FEC group with silence to emit the final complete `(4, 4)` MDS group.
  2. Stops audio capture (and saves the optional local `.wav` recording if enabled).
  3. Emits a **3.0 s EOS flush tail** of Mode 3 panes carrying `SAFE_AUDIO_FLAG_LIVE | SAFE_AUDIO_FLAG_EOS` (plus `SAFE_AUDIO_FLAG_ENCRYPTED` if encrypted) containing the final groups and recent carousel slots so receivers recover the tail and finalize cleanly.

### 18.4 Real-Time Clock Pacing & Latency-Bounding Drop Policy
- The live encoder is paced directly by the Web Audio capture clock (no synthetic wall-clock drift).
- If optical transmission falls behind live capture (e.g., due to temporary CPU load or tab throttling) and un-emitted primary groups exceed the backlog cap (**8 groups = 1.6 s**), the sender skips primary emission on the oldest stale groups (recording a skipped-group count in the UI) rather than accumulating unbounded latency.

### 18.5 Backward Compatibility
- Existing v2.3–v2.6 receivers ignore unused bit 4 (`0x10`) and play a v2.7 live stream normally using their standard `8.0 s` pre-roll buffer, finalizing cleanly when `SAFE_AUDIO_FLAG_EOS` arrives on Stop.
- Existing Mode 3 file-based Safe Audio streams leave bit 4 as `0` and retain the full `8.0 s` pre-roll and `8.5 s` EOS flush tail.

### 18.6 Interaction with OVDS v2.5 Encryption
- Password (`AES-256-CTR`) and Hybrid PQ (`X25519 + ML-KEM-768`) encryption work identically on live streams:
  - The sender runs `/api/crypto/audio-init` before capture starts, emits the 4-pane initial `OV2S` key beacon burst, and interleaves 1 `OV2S` beacon every 10 audio panes so late-joining receivers can lock onto an in-progress live broadcast.
  - Each 50 ms ADPCM chunk `chunk_id = gid * 4 + sidx` is encrypted on the fly via `AES-256-CTR` with `IV = SHA-256("OV2S-CTR-V1" || session_id_be32 || chunk_id_be32)[0..16]` before `(4, 4)` Cauchy MDS parity generation.

### 18.7 Windows Browser Capture Notes
- **Microphone:** Captured via `navigator.mediaDevices.getUserMedia({ audio: { echoCancellation, noiseSuppression, autoGainControl, deviceId } })` with device enumeration via `enumerateDevices()`.
- **Desktop / System Audio:** Captured via `navigator.mediaDevices.getDisplayMedia({ audio: true, video: true })`. Video tracks are stopped and removed immediately; only the audio track is fed into Web Audio. On Windows Chrome/Edge, the user must tick **"Share system audio"** (for screen) or **"Share tab audio"** (for a browser tab) in the picker; if no audio track is present, the UI reports a clear guidance error.
- **Web Audio Pipeline:** Uses an inline `AudioWorkletNode` (`optistream-live-processor`) to downmix to mono Float32 off the main thread, with automatic fallback to `ScriptProcessorNode` if `AudioWorklet` is unavailable, followed by fractional-phase linear resampling to the selected Safe Audio tier sample rate (`6,000 Hz` / `11,025 Hz` / `22,050 Hz`).

### 18.8 Live Start / Sync Lead-in (v2.7.1)
- **No wire format change.** Lead-in audio uses the same Mode 3 stream, sample format, and `SAFE_AUDIO_FLAG_LIVE = 0x10`. Encrypted live audio continues to use `LIVE | ENCRYPTED = 0x18`.
- The sender **SHOULD** transmit at least **1.5 s** of silent live chunks before captured audio, beginning at `gid = 0`, `sidx = 0` (chunk 0). The Windows default is **2.0 s** (40 chunks), configurable from **0.5 s to 4.0 s**. Captured audio follows immediately with the next contiguous chunk index.
- Windows starts and confirms microphone or desktop capture before beginning the lead-in countdown. Capture continues running during the lead-in, allowing browser echo cancellation, noise suppression, and automatic gain control to settle. The UI shows **🟡 Syncing…** followed by **🟢 Speak now**, with an optional beep that can be disabled. Audio present only during the countdown is metered locally; all audio captured from the ready cue onward is transmitted.
- When encrypted, the very first panes of the lead-in **MUST** be `OV2S` key beacons. Silent lead-in chunks are encrypted with the same per-chunk AES-256-CTR rules as captured audio.
- A sender may transmit each completed **50 ms systematic data chunk** (`sidx` 0..3) before the remaining chunks of its 200 ms group exist. Those bytes remain unchanged when the completed group is MDS-encoded; parity slots are sent only after all four chunks are available. Existing receivers accept individual systematic slots.
- Windows disables its sender drop policy for at least the first **6.0 s** (or lead-in duration + 4.0 s, whichever is longer) and until at least 20 audio panes have been generated. Lead-in groups and the first **2.0 s** of captured speech are never dropped by that policy.
- Receivers **SHOULD** anchor playout at the **lowest sequence seen** during pre-roll, including earlier chunks that arrive out of order before playback starts. Receivers **SHOULD NOT** apply live catch-up skipping during the first pre-roll window (the 2.0 s live pre-roll, including the time needed to play it out). The 400 ms soft-stall behavior is unchanged.
- Browser AGC and noise suppression are enabled by default for microphone capture and remain independently switchable. If the beginning of quiet speech is still attenuated, the user can disable either option or increase the lead-in.

---

## 19. OVDS v2.8 — Sender Signatures & Key Fingerprints

OVDS v2.8 adds optional **post-quantum hybrid sender authentication** so receivers can verify **who** sent a file, Quick Text, folder bundle, or Safe Audio broadcast (including live microphone/desktop audio), using **Ed25519 + NIST FIPS 204 ML-DSA-65** and a short human-readable **safety code**.

### 19.1 Signing Identity & Algorithms
- **Classical:** **Ed25519** (RFC 8032) — 32-byte private seed, 32-byte public key, 64-byte deterministic signature.
- **Post-Quantum:** **ML-DSA-65** (NIST FIPS 204) — 32-byte seed `ξ` (`KeyGen_internal`), 1,952-byte public key, 3,309-byte **deterministic** signature (`ML-DSA.Sign` with `rnd = 0x00 * 32` and empty context string `ctx = ""`, i.e., `M' = 0x00 || 0x00 || M`).
- **Dual-Verification Rule:** Both Ed25519 and ML-DSA-65 signatures MUST verify for a signature to be considered valid. A failure in either algorithm marks the payload **INVALID / TAMPERED**.

### 19.2 Signer Fingerprint & Human-Readable Safety Code
- **Canonical Fingerprint (`fp32`, 32 bytes):**
  ```
  fp32 = SHA-256("OV2G-SIGN-FP-V1" || ed25519_pub (32 B) || mldsa65_pub (1952 B))
  ```
  The signer label is deliberately excluded so renaming a trusted sender never changes their cryptographic identity.
  - `fingerprintHex`: 64 lowercase hex characters of `fp32`.
  - `fp8`: first 8 bytes `fp32[0..8]` (used for compact signer matching in `OV2T` beacons).
- **Safety Code (30 decimal digits, 6 groups of 5):**
  For `i = 0 .. 5`:
  ```
  w[i]     = uint32_be(fp32[4*i : 4*i + 4])
  group[i] = zero_pad_5(w[i] % 100000)
  ```
  - **`safetyCode`**: `group[0]-group[1]-group[2]-group[3]-group[4]-group[5]` (e.g., `48291-03745-91823-64012-77319-50482`, ~99.6 bits of entropy).
  - **`shortCode`**: `group[0]-group[1]` (10 decimal digits, shown in compact UI badges).

### 19.3 Portable Signing Key Files (`.optikey` JSON)
Existing v2.5 `optistream-pubkey-v1` and `optistream-keypair-v1` files remain unchanged and fully supported. v2.8 adds three JSON formats:

1. **Public Signing Key (`optistream-signpub-v1`):**
   ```json
   {
     "format": "optistream-signpub-v1",
     "label": "Brant Laptop",
     "createdAt": "2026-12-29T12:00:00Z",
     "fingerprintHex": "<64 lowercase hex chars>",
     "safetyCode": "XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX",
     "shortCode": "XXXXX-XXXXX",
     "ed25519PubB64": "<base64 of 32 bytes>",
     "mldsa65PubB64": "<base64 of 1952 bytes>"
   }
   ```
2. **Private Signing Keypair (`optistream-signkey-v1`):**
   Same public fields plus `"encrypted": false`, `"ed25519SeedB64"` (32 B), and `"mldsa65SeedB64"` (32 B). When `"encrypted": true`, the two seed fields are omitted and replaced by `"privEncB64"`, a Base64-encoded Mode 1 `OV2E` password-encrypted envelope whose inner filename is `"signkey.bin"` and inner payload is `ed25519Seed (32 B) || mldsa65Seed (32 B)` (64 B).
3. **Combined Identity (`optistream-identity-v1`):**
   ```json
   {
     "format": "optistream-identity-v1",
     "label": "Brant Laptop",
     "createdAt": "2026-12-29T12:00:00Z",
     "encryption": { "...optistream-keypair-v1 or optistream-pubkey-v1..." },
     "signing": { "...optistream-signkey-v1 or optistream-signpub-v1..." }
   }
   ```

### 19.4 Signed File Envelope (`OV2G`) — Files, Quick Text & Bundles
- **Composition with Encryption:** **Sign plaintext first, then encrypt** (`OV2G` inside `OV2E`). When encrypted, the signer's identity and original filename remain hidden over the air. Signed-only (unencrypted) transfers are also supported.
- **Transport Filename Convention:**
  - Signed-only: `<original_filename>.ov2g` (e.g., `report.pdf.ov2g`, `__optistream_text__.optitext.ov2g`, `photos.optibundle.zip.ov2g`). Older v2.2–v2.7 receivers save the file cleanly without crashing.
  - Signed + Encrypted: inner `OV2E` filename is `<original_filename>.ov2g`; outer transport filename is `encrypted.ov2e`.
  - v2.8+ receivers detect `OV2G` magic (after `OV2E` decryption if encrypted), verify both signatures and `SHA-256(content)`, unwrap back to `<original_filename>` and raw `content`, and then apply v2.6 Quick Text / Multi-File Bundle handling as usual.
- **Binary Wire Format (Big-Endian):**

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2G"` (`0x4F563247`) |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `flags` | Reserved (`0x00`) |
| `6` | `uint64` | `timestamp` | UTC Unix seconds (`0` if omitted) |
| `14` | `uint8` | `label_len` | `0..64` |
| `15` | `L B` | `label` | UTF-8 signer display label |
| `15+L` | `32 B` | `ed25519_pub` | Signer Ed25519 public key |
| `47+L` | `1952 B` | `mldsa65_pub` | Signer ML-DSA-65 public key |
| `1999+L` | `uint16` | `name_len` | `0..4096` |
| `2001+L` | `N B` | `filename` | UTF-8 original filename |
| `2001+L+N` | `uint64` | `content_len` | Exact byte length of `content` |
| `2009+L+N` | `32 B` | `content_sha256` | `SHA-256(content)` |
| `2041+L+N` | `64 B` | `ed25519_sig` | Ed25519 signature over `sign_msg` |
| `2105+L+N` | `3309 B` | `mldsa65_sig` | ML-DSA-65 signature over `sign_msg` |
| `5414+L+N` | `content_len B` | `content` | Raw original payload bytes |

- **Domain-Separated Signed Message (`sign_msg`):**
  ```
  sign_msg = "OV2G-FILE-SIG-V1" (16 B)
          || uint8(version) || uint8(flags) || uint64_be(timestamp)
          || uint8(label_len) || label
          || ed25519_pub (32 B) || mldsa65_pub (1952 B)
          || uint16_be(name_len) || filename
          || uint64_be(content_len) || content_sha256 (32 B)
  ```

### 19.5 Optical Identity Bundle (`OV2I`) — Visual Identity Exchange
Transmitted over looping **Mode 2 Safe File** (same BW-96 anti-glare carousel as `OV2K`, filename `<sanitized-label>.optiid.pub`). Existing `OV2K`-only scanning continues to work unchanged.

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2I"` (`0x4F563249`) |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `flags` | Bit 0 (`0x01`) = `HAS_ENCRYPTION`; Bit 1 (`0x02`) = `HAS_SIGNING` |
| `6` | `uint8` | `label_len` | `0..64` |
| `7` | `L B` | `label` | UTF-8 identity label |
| (if `0x01`) | `1216 B` | `enc_pub` | `x25519_pub (32 B) || mlkem768_pub (1184 B)` |
| (if `0x02`) | `1984 B` | `sign_pub` | `ed25519_pub (32 B) || mldsa65_pub (1952 B)` |
| (if `0x02`) | `3373 B` | `self_sigs` | `ed25519_sig (64 B) || mldsa65_sig (3309 B)` over `"OV2I-ID-SELF-V1" || body_before_sigs` |
| end-4 | `uint32` | `crc32` | IEEE CRC-32 (big-endian) over all preceding bytes |

When `HAS_SIGNING` is set, both self-signatures MUST verify, proving possession of the signing key and cryptographically binding the encryption public key (if present) to the signing identity.

### 19.6 Signed Safe Audio Broadcasts (`OV2T` + Mode 3 Safe Audio)
- **Signed Header Flag:** Bit 5 (`0x20`) of the 12-byte Safe Audio `flags` field is reserved as `SAFE_AUDIO_FLAG_SIGNED = 0x20`. Older receivers ignore this bit and play audio normally.
- **Beacon Framing (`OV2T`, max fragment payload `768 B`):**
  Carried as Mode 3 panes whose payload begins with ASCII `"OV2T"` (`0x4F563254`).

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2T"` |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `record_type` | `1` = `SIGNER_KEY`, `2` = `CHECKPOINT` |
| `6` | `uint32` | `session_id` | Safe Audio stream `session_id` (big-endian) |
| `10` | `uint32` | `record_id` | `0` for `SIGNER_KEY`; `checkpoint_seq` for `CHECKPOINT` |
| `14` | `uint8` | `frag_idx` | `0 .. frag_count-1` |
| `15` | `uint8` | `frag_count` | `ceil(total_len / 768)` |
| `16` | `uint16` | `total_len` | Total reassembled record bytes |
| `18` | `uint16` | `reserved` | `0` |
| `20` | `uint32` | `whole_crc32` | IEEE CRC-32 of complete reassembled record |
| `24` | `var` | `frag_bytes` | Slice `[frag_idx*768 : min((frag_idx+1)*768, total_len)]` |

- **Record Type 1 — `SIGNER_KEY` (`1985 + L` bytes, 3 fragments):**
  `uint8(label_len) || label (L B) || ed25519_pub (32 B) || mldsa65_pub (1952 B)`
- **Record Type 2 — `CHECKPOINT` (`3,458` bytes fixed, 5 fragments):**
  Commits to a window of plaintext (pre-encryption / post-decryption) 50 ms IMA-ADPCM chunks `[start_chunk .. end_chunk]` (default 160 chunks = 8.0 s, or fewer at EOS) and chains to the previous checkpoint:
  - `0..8`: `signer_fp8` (8 B)
  - `8..12`: `checkpoint_seq` (`uint32` BE, starts at `0`)
  - `12..16`: `start_chunk` (`uint32` BE, inclusive)
  - `16..20`: `end_chunk` (`uint32` BE, inclusive)
  - `20..21`: `window_flags` (`uint8`; bit 0 = `0x01` `FINAL`)
  - `21..53`: `window_hash` (32 B):
    `SHA-256("OV2T-WIN-V1" || uint32_be(session_id) || uint32_be(start_chunk) || uint32_be(end_chunk) || for c in start..=end: (uint32_be(c) || uint16_be(len(chunk_c)) || chunk_c))`
  - `53..85`: `prev_chain_hash` (32 B): `0x00*32` for `seq == 0`, else `SHA-256(prev_checkpoint_record_bytes)`
  - `85..149`: `ed25519_sig` (64 B)
  - `149..3458`: `mldsa65_sig` (3,309 B)
  - **Checkpoint Signed Message (105 bytes fixed):**
    `"OV2T-CHK-SIG-V1" || uint8(1) || uint32_be(session_id) || signer_fp8 || uint32_be(checkpoint_seq) || uint32_be(start_chunk) || uint32_be(end_chunk) || uint8(window_flags) || window_hash || prev_chain_hash`
- **Window Sizing & Interleaving Cadence:** Senders MAY use a shorter initial window (e.g., 80 chunks = 4.0 s) before 160-chunk (8.0 s) windows so short clips and live streams verify quickly, and MUST emit a `FINAL` (`0x01`) checkpoint covering any remaining partial window on EOS/Stop. Emit `SIGNER_KEY` fragments 2× at stream start and re-emit 1× with every checkpoint (and periodically every ~40 audio panes when idle) for late joiners. Emit each completed `CHECKPOINT`'s 5 fragments 2× (interleaved 1 `OV2T` pane every 6 audio panes during normal playout and 1 every 2 audio panes during EOS flush) so a dropped frame does not lose verification.

### 19.7 Trusted Senders & Verification States
Receivers maintain a local store of trusted signer public keys keyed by `fingerprintHex` with user-editable labels.
1. **✅ Verified — `<label>`**: Both Ed25519 and ML-DSA-65 signatures valid, hash matches, and `fingerprintHex` is in the trusted senders list.
2. **⚠️ Valid signature, unknown sender**: Signatures and hash are valid, but `fingerprintHex` is not yet trusted. Display the signer's `safetyCode` and offer a **"Trust this sender"** action.
3. **❌ Signature invalid / content tampered**: Hash mismatch, bad Ed25519 signature, bad ML-DSA-65 signature, or malformed envelope.
4. **Unsigned**: Ordinary file or stream with no `OV2G` / `OV2T` signature.


## 20. Push-to-Talk Voice Sessions & Experimental Live Opus (v2.9.0) *(Removed in v2.9.1)*

> **Status (v2.9.1):** Removed from both the Windows sender (Voice tab, `voice29.js`) and the Android app (`PttSessionManager`, `LiveOpusReceiver`, `Voice29`, `OpusDecoder`). Incoming `OV2V` and `OV2L` payloads are safely ignored by the Android receiver without crashing, saving, or resetting active file/audio state.

v2.9.0 adds a **separate Voice path**. Safe Audio file streaming (Mode 3 IMA-ADPCM) is unchanged. The failed continuous live-mic/desktop Safe Audio path is left in place but unused by the new Voice tab.

### 20.1 Design Goals
- **Push-to-Talk (PTT) first:** each button-hold becomes one small finished clip file, sent through **Mode 2 Safe File** (the path proven on real hardware). Signing (`OV2G`) and encryption (`OV2E`) ride unchanged on that pipeline.
- **Opus compression:** ~12 kbps mono Ogg Opus (48 kHz). A 10 s clip is ~15 KB.
- **Session model:** Start Session → N independent clips → End Session. The phone silently stores clips, auto-plays each once, then merges into one WAV after End Session.
- **Experimental Live (Option B):** self-contained Opus panes over the existing OVDS frame format with multi-pane history repeats and a **stateless** 3 s jitter buffer. No signing in this version.

### 20.2 Reserved Filenames (Mode 2 Safe File)
| Kind | Filename pattern | Notes |
| --- | --- | --- |
| PTT clip / control | `__optistream_ptt__<sessionHex16>_<tag>.optiptt` | `tag` = `start`, `end`, or zero-padded decimal sequence (`0001`…) |
| Detection | Case-insensitive prefix `__optistream_ptt__` and suffix `.optiptt` | Android handles silently (no save dialog) |

`sessionHex16` is 16 lowercase hex chars from 8 random bytes.

### 20.3 `OV2V` Container (Push-to-Talk Records)

Every `.optiptt` file begins with an `OV2V` binary header. After optional `OV2G` unwrap and `OV2E` decrypt, the inner bytes are:

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | ASCII `"OV2V"` (`0x4F563256`) |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `record_type` | `1` = `START`, `2` = `CLIP`, `3` = `END` |
| `6` | `uint8` | `flags` | Bit 0 (`0x01`) = `HAS_LABEL` (START); Bit 1 (`0x02`) reserved |
| `7` | `uint8` | `codec` | `1` = Opus (Ogg Opus container for CLIP); `0` reserved |
| `8` | `8 B` | `session_id` | Random 64-bit session id (big-endian) |
| `16` | `uint32` | `seq` | `0` for START/END; `1..N` for CLIP |
| `20` | `uint64` | `timestamp_ms` | Unix epoch milliseconds (big-endian) |
| `28` | `uint32` | `duration_ms` | CLIP duration; `0` for START/END |
| `32` | `uint32` | `sample_rate` | `48000` for Opus CLIP; `0` for START/END |
| `36` | `uint8` | `channels` | `1` (mono) for CLIP; `0` otherwise |
| `37` | `3 B` | `reserved` | `0` |
| `40` | `uint32` | `header_crc32` | IEEE CRC-32 over bytes `0..39` |
| `44` | var | `body` | Type-specific (below) |

**START body** (`record_type = 1`):
- `uint8 label_len` then `label` UTF-8 (`0..64` bytes). Present when `flags & 0x01`.

**CLIP body** (`record_type = 2`):
| Offset | Type | Field |
| --- | --- | --- |
| `0` | `uint32` | `opus_len` (big-endian) |
| `4` | `opus_len B` | Complete **Ogg Opus** bitstream (`OggS` pages, OpusHead + OpusTags + audio) |
| `4+opus_len` | `32 B` | `SHA-256(opus_bytes)` |

**END body** (`record_type = 3`):
| Offset | Type | Field |
| --- | --- | --- |
| `0` | `uint32` | `clip_count` (big-endian) |
| `4` | `clip_count × 40 B` | Per clip: `seq (u32 BE)` || `duration_ms (u32 BE)` || `sha256 (32 B)` |

Receivers MUST reject CLIP records whose SHA-256 does not match. Missing sequences listed in END but never received are reported in the session summary.

### 20.4 PTT Send Policy (Windows)
1. **Start Session** emits one START record via Mode 2 Safe File (BW-96 or YUV-128, Heavy redundancy default) for a configurable duration (default: enough wall time for ~3× file size at 15 KB/s, minimum 4 s).
2. Each released PTT clip is queued FIFO and sent the same way until the estimated RLNC completion time elapses (or the next clip is ready and the current clip has had ≥1 full Heavy pass).
3. **End Session** sends the END manifest after the queue drains (or immediately if empty), then optionally re-sends START+all CLIPs+END once more if "Resend session" is enabled.
4. Sign/encrypt toggles apply per file exactly as File Transfer: sign (`OV2G`) then encrypt (`OV2E`) when enabled.
5. Max clip length: **60 s**. Test Tone button synthesizes a 1 s 440 Hz tone encoded as Ogg Opus.

### 20.5 PTT Receive Policy (Android)
1. `ReceiveDispatcher28` / `CryptoUi25` detect `.optiptt` / `OV2V` after decrypt+unwrap and route to `PttSessionManager` with **no save dialog**.
2. Clips land in app-private `ptt_sessions/<sessionHex>/`, deduped by `seq`.
3. Scan HUD shows a persistent banner: clip count, aggregate signature state, **End Session** button, auto-play toggle (default on).
4. Auto-play decodes Opus on a background thread via `MediaExtractor`+`MediaCodec` onto a dedicated `AudioTrack` (never on the camera thread).
5. On END or user End Session: decode all clips in order, insert ~300 ms PCM silence between clips, write one WAV under `Downloads/OptiStream/`, list missing seqs, show one summary dialog (Play / Share / Open + aggregate ✍️ status).
6. A new START with a different `session_id` finalizes the previous session first.

### 20.6 Experimental Live Opus Panes (`OV2L`)

Carried as **Mode 3** pane payloads whose first 4 bytes are ASCII `"OV2L"` (`0x4F56324C`). Existing Safe Audio decoders that do not recognize the magic MUST ignore the pane (same additive rule as `OV2T`).

| Offset | Type | Field | Description |
| --- | --- | --- | --- |
| `0` | `4 B` | `magic` | `"OV2L"` |
| `4` | `uint8` | `version` | `1` |
| `5` | `uint8` | `flags` | Bit 0 (`0x01`) = `TEST_TONE` source |
| `6` | `uint16` | `reserved` | `0` |
| `8` | `uint32` | `stream_id` | Random per Start Live |
| `12` | `uint32` | `pane_seq` | Monotonic pane counter |
| `16` | `uint32` | `sender_time_ms` | Sender monotonic ms since stream start |
| `20` | `uint8` | `frame_count` | Number of Opus frames in this pane (`1..32`) |
| `21` | `3 B` | `pad` | `0` |
| `24` | var | `frames` | Repeated: `ts_ms (u32 BE)` || `pkt_len (u16 BE)` || `opus_packet` |

Each pane carries the **newest** Opus frames plus repeats of frames from the previous ~**4.0 s**, so each 20 ms frame appears in about **5** different panes at 10 Hz×2 dual-pane. Opus: 20 ms frames, 8–12 kbps, mono, 48 kHz (WebCodecs `AudioEncoder`).

**Receiver (stateless):**
- Dedupe frames by `(stream_id, ts_ms)`.
- Jitter buffer with fixed **3.0 s** playout delay from first decoded pane.
- Missing frame → Opus PLC if available, else 20 ms silence.
- No session-reset, anchor, or catch-up that can wedge.
- HUD counters: panes decoded, unique frames, buffer depth, gaps.

### 20.7 Compatibility
- Mode bits, pane headers, Safe File, Safe Audio file streaming, Quick Text, Bundles, `OV2E`/`OV2G`/`OV2T`/`OV2I`/`OV2K` remain byte-identical.
- Android minSdk 26; `MediaExtractor` Opus (Ogg) is supported on API 21+.
