# How Motorola Buds Communicate: Inside the Moto Buds 2 Fusion

Motorola's companion app talks to its earbuds over Classic Bluetooth RFCOMM and BLE GATT. If you connect to a hardcoded RFCOMM channel like port `28`, your script might work on one `XT2643-2` firmware build and fail with `ECONNREFUSED` on the next. The companion app avoids that trap through Service Discovery Protocol (SDP) resolution, CRC32-framed packets, and a shared 94-opcode registry.

> **Scope:** This breakdown focuses on how the **moto buds 2 fusion** (`XT2643-2`, codename `uke_lite`) communicates, with a brief look at how the rest of Motorola's lineup fits into the same protocol.

---

## 1. Companion App Architecture

The companion app routes every command through a central `BudsProxy` state machine before choosing a transport.

```mermaid
flowchart TD
    UI[MotoBuds UI and Fragments] --> Mgr[BudsEntityManager / BudsService]
    Mgr --> Proxy[BudsProxy State Machine]
    Proxy --> BLE[BleConnection GATT]
    Proxy --> SPP[SppConnection RFCOMM]
```

The app classifies each earbud session into four profile modes:

| Profile ID | Constant | Transport | Role |
|---|---|---|---|
| `1` | `PROFILE_ID_UNKNOWN` | None | Uninitialized state |
| `2` | `PROFILE_ID_BLE` | BLE GATT | Low-power control and telemetry |
| `3` | `PROFILE_ID_SPP` | Classic RFCOMM | Default command channel |
| `4` | `PROFILE_ID_BLE_SPP` | Dual-Stack | BLE handles battery/wear; RFCOMM handles EQ and OTA |

---

## 2. Dynamic Port Discovery & Transport Binding

### Why Hardcoded RFCOMM Ports Break

Firmware builds bind the serial interface to different server channels (`1`, `16`, `28`, `30`). Hardcoding port `28` works on one `XT2643-2` unit by luck and throws `ECONNREFUSED` or `EBUSY` on another.

The official app asks Android's Bluetooth daemon to query SDP using the service UUID:

```java
UUID MOTO_BUDS_UUID = UUID.fromString("fc9d9fe0-4899-11ee-be56-0242ac120002");
BluetoothSocket socket = device.createRfcommSocketToServiceRecord(MOTO_BUDS_UUID);
socket.connect();
```

During `socket.connect()`, Android queries L2CAP PSM `1`, reads the `ProtocolDescriptorList` from the earbud's service record, and opens the RFCOMM socket on the returned channel over L2CAP PSM `3`. A secondary diagnostic socket targets `66666666-6666-6666-6666-666666666666` for factory testing.

```mermaid
sequenceDiagram
    participant App as Companion App
    participant BT as Android Bluetooth
    participant Buds as Moto Buds 2 Fusion
    App->>BT: createRfcommSocketToServiceRecord(fc9d9fe0-...)
    BT->>Buds: SDP Query (L2CAP PSM 1)
    Buds-->>BT: ProtocolDescriptorList (RFCOMM Channel N)
    BT->>Buds: Open RFCOMM Session (L2CAP PSM 3, Channel N)
    App->>Buds: Opcode 0x0001 (Feature Query)
    Buds-->>App: 8-byte Feature Bitmask
```

### BLE GATT Characteristics

On Profile `2` or `4`, the app binds four characteristics under service `fc9d9fe0-4899-11ee-be56-0242ac120002` (legacy prefix `00009fe0-...`):

| Characteristic | UUID Suffix | Properties | Purpose |
|---|---|---|---|
| Command Write (`e`) | `fc9d9ff0-...` | `WRITE`, `WRITE_NO_RESPONSE` | Host-to-bud command PDUs |
| Response (`f`) | `fc9d9ff1-...` | `READ`, `NOTIFY` | Command acks and query replies |
| Telemetry (`g`) | `fc9d9ff2-...` | `NOTIFY`, `INDICATE` | Battery, wear, and ANC events |
| Data Stream (`h`) | `fc9d9ff3-...` | `WRITE`, `NOTIFY` | Crash logs and OTA firmware blocks |

---

## 3. Wire Framing & CRC32 Checksums

Every packet starts with `HEAD` (`0x48454144`) and ends with `TAIL` (`0x5441494C`). An IEEE 802.3 CRC32 checksum (`0xEDB88320`, little-endian) covers all bytes from index `0` (`HEAD`) through the end of `Payload`.

| Offset | Field | Size | Endianness | Notes |
|---|---|---|---|---|
| `0` | Magic `HEAD` | 4 B | Big | `0x48 0x45 0x41 0x44` |
| `4` | Declared Length | 2 B | Little | `8 + N` |
| `6` | Opcode | 2 B | Big | Command identifier |
| `8` | PDU Type | 1 B | - | `0x00`/`0x80` Cmd, `0x20`/`0xA0` Resp, `0x40`/`0xC0` Notif |
| `9` | Result | 1 B | - | `0x00` = Success |
| `10` | Payload Length | 2 B | Little | `N` bytes |
| `12` | Sequence (`SN`) | 2 B | Little | Matched in response |
| `14` | Payload | `N` B | - | Command arguments or reply data |
| `14+N` | CRC32 | 4 B | Little | IEEE 802.3 over bytes `0..(13+N)` |
| `18+N` | Magic `TAIL` | 4 B | Big | `0x54 0x41 0x49 0x4C` |

Multiple packets can arrive back-to-back in one socket read. The parser splits concatenated frames on the 8-byte boundary `54 41 49 4C 48 45 41 44` (`TAIL` followed by `HEAD`).

### Connection Handshake

Right after connecting, the host sends an empty `0x0001` (`get support features`) request. The earbud replies with a 64-bit little-endian feature bitmask. If bit `11` is set (`(features >> 11) & 1 == 1`), the app issues a single `0x000B` (`list support info and configs`) batch query with mask `[0xFC, 0xFF, 0x05, 0x00]` (`0x0005FFFC`), fetching config IDs `2` through `18` in one round trip.

---

## 4. Deep Dive: Moto Buds 2 Fusion (`XT2643-2` / `uke_lite`)

Motorola's **moto buds 2 fusion** (`XT2643-2`, codename `uke_lite`) uses a True Wireless Stereo (TWS) in-ear form factor (Device Type `0`) and advertises three BLE service UUIDs:

```text
1a2b0200-4899-11ee-be56-0242ac120002
1a2b0201-4899-11ee-be56-0242ac120002
1a2b0202-4899-11ee-be56-0242ac120002
```

### Supported Features

The `uke_lite` feature set enables 14 capabilities:

| ID | Feature | Opcode(s) | Behavior on `XT2643-2` |
|---|---|---|---|
| `101` | `moto_ai_trigger` | AT `BVRA=1` | Dispatches `ACTION_TRIGGER_MOTO_AI` to `com.motorola.motobuds` |
| `104` | `active_noise_cancellation` | `0x0200`–`0x0204` | Off, ANC (Standard / Adaptive), Transparency |
| `109` | `hi_res` | `0x030C`–`0x030D` | Toggles LDAC 96kHz/24-bit mode (reboots bud) |
| `110` | `game_mode` | `0x030E`–`0x030F` | Low-latency audio link |
| `112` | `bass_enhancement` | `0x031C`–`0x031E` | Dynamic bass boost |
| `113` | `volume_boost` | `0x0313`–`0x0315` | High-gain output stage |
| `114` | `crystal_talk` | Vendor prop | Gated by `persist.mot_bt.phone_audio_crystal_talk` |
| `115` | `fmd` | `0x0600`–`0x0601` | Find My Device beacon configuration |
| `116` | `in_ear` | `0x0402`–`0x0404` | Optical/capacitive wear auto-pause |
| `117` | `fit_test` | `0x0400`–`0x0401` | Acoustic seal leak test |
| `120` | `dual_connection` | `0x0406`–`0x0409` | Dual-device multipoint pairing |
| `121` | `ring_buds` | `0x0405`, `0x040E` | Rings Left or Right earbud |
| `122` | `fw_logging` | `0x0700`–`0x0701` | Dumps firmware crash and debug logs |
| `123` | `fw_analytics` | `0x0501`–`0x0503` | Checkpoint telemetry blocks |

> **Vendor-locked features:** `crystal_talk` checks the Android system property `persist.mot_bt.phone_audio_crystal_talk`, and `moto_ai_trigger` broadcasts to `com.motorola.motobuds`. On non-Motorola Android ROMs or Linux desktops, those two features stay dormant.

### Battery, ANC, and Wear Telemetry

**Battery (`0x0005` / `0x0009`):** Returns 3 bytes: `[Case, Left, Right]`. Bit `7` (`0x80`) marks charging state, bits `0..6` (`0x7F`) hold percentage `0..100`, and `0xFF` means the bud is absent or disconnected.

**ANC Control (`0x0200` / `0x0201` / `0x0204`):** Uses 2 bytes: `Byte 0` sets mode (`0` Off, `1` ANC, `2` Transparency) and `Byte 1` sets type (`0` Standard, `1` Adaptive).

**Wear & Cradle Sensors (`0x0404` / `0x040C`):** Both emit 2 bytes `[Left, Right]` (`0` = out of ear / out of case, `1` = in ear / seated in case).

### Tap Gesture Mapping (`0x0100`–`0x0102`)

Unlike press-stem models, `XT2643-2` uses capacitive tap gestures (`gestures.variant: 0`): Double Tap (`1`), Triple Tap (`2`), and Long Press (`3`). Call controls bind Double Tap (`1`) and Triple Tap (`2`).

The payload splits down the middle: the first half holds `[GestureType, ActionID]` pairs for the Left bud, and the second half holds pairs for the Right bud. Common action IDs include `0` (`Off`), `1` (`PlayPause`), `2` (`Previous`), `3` (`Next`), `4` (`VoiceAssistant`), `7` (`AncOnOff`), `8` (`TransOff`), `9` (`AncTrans`), `10` (`AllNoise`), `11` (`VolumeUp`), and `12` (`VolumeDown`).

### 10-Band Graphic Equalizer (`0x0303` / `0x0306`)

Stock presets (`0x0303`) select IDs `1` (Treble/Warm), `2` (Bass Boost), `3` (Vocal Boost), `4` (Flat), or `63` (`0x3F`, User Custom).

Writing a custom curve (`0x0306`) sends **173 bytes**: a 13-byte header (`enable` byte, 32-bit float pre-amp, 32-bit float reserved Q, 32-bit int band count `10`) followed by ten 16-byte little-endian band descriptors. Each band packs `[FilterType (i32), CenterFreqHz (f32), GainDb (f32), QFactor (f32)]` across center frequencies `31`, `62`, `125`, `250`, `500`, `1000`, `2000`, `4000`, `8000`, and `16000` Hz, with gain clamped between `-3.0` dB and `+3.0` dB.

The companion app converts a `0..100` UI slider `progress` value to decibels with:

$$\text{Gain}_{\text{dB}} = \left(\frac{\text{progress}}{16.6667}\right) - 3.0$$

$$\text{progress} = \left(\frac{\text{Gain}_{\text{dB}} + 3.0}{6.0}\right) \times 100$$

Here is a minimal Python encoder for the 173-byte `0x0306` custom EQ payload:

```python
import struct

BAND_FREQS = (31.0, 62.0, 125.0, 250.0, 500.0, 1000.0, 2000.0, 4000.0, 8000.0, 16000.0)

def encode_custom_eq(gains_db: list[float], enabled: bool = True) -> bytes:
    header = struct.pack("<BffI", 1 if enabled else 0, 0.0, 1.414, len(BAND_FREQS))
    bands = b"".join(
        struct.pack("<Ifff", 0, freq, max(-3.0, min(3.0, gain)), 1.414)
        for freq, gain in zip(BAND_FREQS, gains_db)
    )
    return header + bands  # 13 + 160 = 173 bytes
```

---

## 5. How the Rest of the Lineup Compares

Motorola reuses the same `HEAD`/`TAIL` framing and 94-opcode table across eight models, changing feature flags, gesture variants, and vendor package hooks per SKU:

| Marketing Name | Model / Codename | Key Differences from `XT2643-2` |
|---|---|---|
| **moto buds 2** | `XT2643-1` (`uke`) | Sibling to `uke_lite`; adds Dolby Atmos `moto buds 2` tuning and a 4th `1a2b0103` UUID |
| **moto buds 2 plus** | `XT2641-1` (`bass`) | Press gestures (`variant: 1`), Sound by Bose, danger detection, Auracast (`com.bluetooth.aptxmode`), live translation (`com.motorola.aitranslation`), spatial audio |
| **moto buds loop** | `XT2545-1` (`oboe`) | Open-ear clip (`Device Type 1`), Sound by Bose, head nod/shake gestures (`4`/`5`), auto-volume, case mic recording (`com.motorola.journal`) |
| **Moto Buds (2024)** | `XT2443-1` (`guitar`) | `182b` UUID prefix suppresses early config fetch before ready; adds adaptive hearing (`105`) |
| **moto buds bass** | `XT2443-1` (`guitar25`) | Same `guitar` feature set with `182b0104`–`182b0106` UUIDs and Dolby `moto buds` profile |
| **Moto Buds +** | `XT2441-1` (`flute`) | Sound by Bose + Dolby Atmos (`com.dolby.daxservice`) and spatial audio (`106`) |
| **Violin (Flagship)** | `XT2645-1` (`violin`) | Full 20-feature flagship; adds head tracking (`com.dolby.daxservice.ACTION_HEADTRACKING_UPDATED`), Auracast, and live translation |
