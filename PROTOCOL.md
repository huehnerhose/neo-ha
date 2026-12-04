# S-Thermatik NEO – BLE protocol

Reverse engineered from PacketLogger captures of the S-Thermatik NEO app (iOS app running on a Mac). As of 2026-11-10, controller firmware 1-1.18.0, Bluetooth module 1.2.0.

## Device

| | |
|---|---|
| BLE name | `NEO basic` |
| Manufacturer (DIS) | ATech elektronika |
| BLE chip | Texas Instruments CC254x running TI's "SimpleBLEPeripheral" sample firmware (PnP vendor 0x000D, placeholder strings in the DIS) |
| Connections | only **one** at a time – the app and the ESP32/script lock each other out |
| Security | FFF1/FFF2 need an encrypted link: pairing with fixed passkey **000000** (the app asks for it once) |

## GATT

Service `FFF0`:

| Characteristic | Handle | Access | Usage |
|---|---|---|---|
| FFF1 | 0x25 | read/write | **Register addresses**: up to 5 × uint16 LE |
| FFF2 | 0x28 | read/write | **Register values**: 5 × int16 LE (read) or 1 × int16 LE (write) |
| FFF3 | – | write | not used by the app |
| FFF4 | – | notify | not used by the app (stays silent) |
| FFF5 | – | read | not used by the app |

The app only subscribes to the Service Changed indication (handle 0x0F ← `02 00`).

## Sequence

**Read**
1. FFF1 ← address list, e.g. `ce 1c 62 1e d4 1c f2 1e 98 1d` (= 0x1CCE 0x1E62 0x1CD4 0x1EF2 0x1D98)
2. wait (the app waits ~1.2 s; the BLE module apparently fetches the values from the stove controller via UART)
3. read FFF2 → 10 bytes = 5 × int16 LE, in the same order as the addresses

If you read too early, FFF2 still contains (parts of) the previous response. Robust approach: keep reading
until the content has changed **and** two consecutive reads are identical.

The ESPHome config instead puts the constant 0x1CCE (= 1234) into every block at a different position and
re-reads until the marker shows up where it is expected. Seen in practice: block C read too early returned
block B's answer, so 0x1D4E (= 7) ended up as flue gas temperature.

**Write**
1. FFF1 ← target address (2 bytes are enough; the app sometimes sends a list of 5, only the first address counts)
2. FFF2 ← value as int16 LE

## Registers

### Confirmed

| Address | Meaning | Values | R/W |
|---|---|---|---|
| 0x1D96 | Flue gas temperature | °C | R |
| 0x1E62 | Air damper | 0–100 % | R/W (writing only makes sense in manual mode) |
| 0x1CBE | Heating power | 1–3 | R/W |
| 0x1DEC | Air damper mode | 0 = automatic, 1 = manual | R/W |
| 0x1E7C | Door contact | 1 = open, 0 = closed | R |
| 0x1CCE | Constant | always 1234 – useful as a sanity check | R |
| 0x1E82 | Burn phase | 0–5, 8, see below | R |

### Suspected / unclear

All of these are exposed by the ESPHome config as raw diagnostic sensors ("Register XXXX") so their history can be checked, e.g. for an alarm flag.

| Address | Observed | Guess |
|---|---|---|
| 0x1CD4 | always 3 (cold and burning, several days) | not the burn phase; mode/config? |
| 0x1EA2 | always 23 | constant, not a measurement (the app shows no room temperature) |
| 0x1D98 | 25 → 45, rises slowly during a burn, lags flue gas | named "room temperature"; a slow sensor, not the intake air (no drop when the damper opens on a cold stove) |
| 0x1EF2 | −25 | ? |
| 0x1EF4 | 2519 | ? (operating hours/motor runtime?) |
| 0x1D4E | 7 | ? |
| 0x1E64 | 1 | ? |
| 0x1E2A | 0 when cold; 128 from lighting (2026-12-04 ~18:52) until the first reload alarm (19:30:22), then 0, also after the reload (19:28) | "lighting active": set only during the first burn after a cold start. Not a beep flag: it stayed 0 at the second alarm |
| 0x1E8C | 0; 1 from ~10–75 s after the start of phase 3 until phase 4 starts or the door opens (2026-12-04 19:53, 20:37, 21:38). Stayed 0 in the phase 3 that follows phase 5 (22:26) | "reload alarm active" (likely). Read only every ~60 s, so a short phase 3 can be missed |
| 0x1CDA–0x1CDE | 0 | ? |
| 0x1F10 | 2 (also read in the version query on connect) | part of the version info? |

All other registers in this table stayed constant over three burns (2026-12-02 to 2026-12-04): they look like configuration or identification values.
| 0x1D76 | 2 | ? |
| 0x1E22 | 4 | ? (single query on connect) |

### Burn phase 0x1E82

Observed on 2026-12-01 (one full burn with one reload), refined with the burns of 2026-12-02 and 2026-12-03, against door, flue gas and air damper (automatic mode):

| Value | Name (de) | When | Air damper (auto) |
|---|---|---|---|
| 0 | Aus | cold / off (from ~50 °C flue gas downwards); also while the air damper is in manual mode | – |
| 1 | Zünden | door opened (lighting or reloading); stays ~1 min after the door closes, on a cold start until the flue gas reaches ~50 °C. Also seen without a door event for very short openings (the door contact can miss them) | 100 % |
| 2 | Abbrand | main burn: flue gas rising and at its peak (up to ~272 °C); above ~250 °C the damper closes to 30–40 % | 100 %, 90 % near the peak |
| 3 | Nachlegen | flue gas has fallen ~14 K (10–23 K, 9 of 9 cases) below its peak since the last door opening; always lasts exactly 5 min, then 4. Also follows phase 5 (then without the reload alarm flag 0x1E8C). **The stove beeps (reload alarm) when this phase starts**: confirmed twice on 2026-12-04 (19:30:22 and 19:52:51, to the second) | 64–69 % at heating power 3, 30–39 % at 2 |
| 4 | Ausglühen | burn-out / embers, flue gas falling further. Exactly 40 min after phase 4 starts the stove moves on: the first time to 5 (one air boost), the second time to 8. Seen on all three evenings (12-02, 12-03, 12-04); not tied to the flue gas temperature (5 at 102–153 °C, 8 at 79–113 °C) | 15 % |
| 5 | Luftstoß | air boost after the first 40 min in 4 (2026-12-02 21:42, 2026-12-03 22:32, 2026-12-04 22:23): 3.5 min at 100 %, flue gas rises ~10 K, then 3 (5 min) → 4, and the 40-min check starts again | 100 % |
| 8 | Glut halten | embers only: after the second 40 min in 4, i.e. 40 min after the air boost (2026-12-02 22:31 at 87 °C, 2026-12-03 23:20 at 79 °C, 2026-12-04 23:11 at 113 °C); back to 0 at ~50 °C flue gas | 5 % |

Reloading (door opened) jumps from 4 straight back to 1, then 2. The damper steps match the phase
changes to the minute, so the controller clearly drives the damper from this value.

**Manual mode ends by itself after 3 minutes.** Observed on 2026-12-01 (one time, during phase 4):

| Time (local) | Event |
|---|---|
| 21:52:16 | `0x1DEC ← 1` (manual) – 0x1E82 drops to **0** at once |
| 21:52:44 | `0x1E62 ← 100` – damper 100 % |
| 21:55:16 | 0x1E82 → **2**, 0x1DEC → **0** (automatic) – nothing was written |

So the controller treats manual air as a short boost: while it lasts 0x1E82 reads 0, and after
exactly 3 minutes it switches back to automatic and restarts the burn at phase 2 (Abbrand), whose
damper value is 100 %. The damper therefore stays at 100 % until the controller moves on to phase 3
(flue gas peak detected) – that is normal automatic behaviour, not a stuck damper.

### On connect

```
FFF1 ← 1E46 1D98 1D96 1EF4 1EF6 ; FFF2 ← 0        (0x1E46 ← 0, purpose unknown – maybe session/login)
FFF1 ← 1ED6 1ED8 1E4A 1E4C 1F10 ; read FFF2 → 00 12 01 01 00 02 01 00 02 00   (version info, "1.18"?)
FFF1 ← 1E22 ; read FFF2
```

## App polling

The app queries these blocks in rotation:

```
A: 1CCE 1E62 1CD4 1EF2 1D98
B: 1E2A 1D4E 1E64 1CBE 1E82
C: 1EA2 1D96 1E8C 1DEC 1E7C
D: 1CDA 1CDC 1CDE 1EF2 1EA2
```

Additionally, on the "manual air damper" page:

```
1CDA 1CDC 1CDE 1F10 1D76
1DEC 1E62 1D98 1D96 1EF4
```

## Observed commands

| Action in the app | Commands |
|---|---|
| Heating power 1 / 2 / 3 | `0x1CBE ← 1/2/3` |
| Manual air damper 70 % | `0x1DEC ← 1`, `0x1E62 ← 70` |
| Manual air damper 40 % | `0x1DEC ← 1`, `0x1E62 ← 41` |
| Enable automatic mode | `0x1DEC ← 0` |
