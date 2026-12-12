# Lifting the 29:59 Recording Limit on a Lumix G81 (Volatile RAM Flag)

> [!WARNING]
> **No liability.** This is an unofficial hobby experiment, not affiliated with Panasonic. It writes to the camera's volatile RAM over a vendor USB service interface. The authors take **no responsibility** for damage, data loss, voided warranty, or bricked hardware. Use only on a camera you own, at your own risk. Tested on one EU-region DMC-G81 (`0x00040428 = 0x0102`), firmware **V1.60**. Other firmware versions or regions may use different addresses — **stop if any read-only value differs**.

## 1. What It Does (and Does Not)

- Sets **one 16-bit volatile RAM flag**: `0x01f74dac` from `0x0000` to `0x0001`.
- **Observed result on the test camera:** after unplugging USB (without powering off), the display shows the SD card's remaining time (e.g. `3h 22min`) instead of `29:59`, and a real video recording continues **past 30 minutes** without stopping.
- **100 % volatile:** nothing is written to flash, EEPROM, or the SD card. Powering off and removing the battery for ~10 seconds restores `0x01f74dac = 0x0000` and the original `29:59` behavior. You must repeat the unlock after each power cycle.
- **Not affected:** 4 GB filesystem file splitting, thermal shutdown, battery life, and SD card capacity.

## 2. Requirements

- Panasonic Lumix DMC-G81 (EU model, firmware V1.60; enumerates over USB as `DMC-G80`)
- Battery ≥ 50 % (or dummy battery / AC adapter) and a formatted SD card
- Direct USB **data** cable (not a charge-only cable; avoid unstable hubs)
- Computer (macOS, Linux, or Windows) with Python 3 and:
  ```bash
  python3 -m pip install --user pyusb libusb-package
  ```
- Camera booted into **USB service mode** (`VID 04DA`, `PID 2370`):
  - Normal PC / Mass-Storage mode enumerates as `04DA:2372` and will **not** work.
  - Check your connection with `python3 tools/g81_usb_probe.py` (works on macOS, Linux, and Windows). On Linux you may need a udev rule or `sudo` for USB bulk access; on Windows you may need a libusb-compatible driver (e.g. WinUSB via Zadig) bound to `04DA:2370`.
  - The service-mode key sequence is not reproduced from Panasonic service documentation here; enter service mode on your camera and verify `04DA:2370` before proceeding.

## 3. Protocol Summary

16-byte frames over the vendor bulk endpoints (discovered at runtime; `OUT 0x01`, `IN 0x82` on the test unit):

- `op 0x9B`: 16-bit halfword read (returns type byte `0x08` + 16-byte frame with `rx[3] = 0x36`).
- `op 0x9C`: 16-bit halfword write (returns type byte `0x08` + 16-byte ACK frame with `rx[3] = 0x01`).
- `op 0x5C`: 1024-byte aligned block read (returns type byte `0x01` + 1030-byte frame).

See [`docs/PROTOCOL.md`](PROTOCOL.md) for the full byte-level specification.

## 4. Step-by-Step Procedure (Do Not Skip Steps)

### Stage A — Read-Only Verification (`0x9B`, Zero Write Risk)

1. Connect the camera in USB service mode and verify `04DA:2370`:
   ```bash
   python3 tools/g81_usb_probe.py
   ```
2. Run the read-only liveness check (`0x80000000`):
   ```bash
   python3 tools/g81_service_read.py --check
   ```
   Expected output: `OK  read test 0x80000000 -> 0x0012`.
3. Read the 7 reference addresses and save them:
   ```bash
   python3 tools/g81_service_read.py \
     --read 0x00040426 --read 0x80040426 \
     --read 0x00040428 --read 0x01f74dac \
     --read 0x01d9c51c --read 0x01d9c520 --read 0x01d9c524 \
     --out stageA.json
   ```
   Expected on EU G81 V1.60:
   - `0x00040426 = 0x0000`, `0x80040426 = 0x0000`
   - `0x00040428 = 0x0102` (EU region code — **never write here**)
   - `0x01f74dac = 0x0000` (target volatile flag)
   - `0x01d9c51c = 0x0000`, `0x01d9c520 = 0x0001`, `0x01d9c524 = 0x0001`

   **STOP immediately if `0x01f74dac` is not `0x0000` or the reference values differ significantly.** Your firmware version or memory layout does not match.
4. Unplug USB, power-cycle the camera cleanly, and verify normal boot.

### Stage B — Snapshot & Single Volatile RAM Write (`0x9C`)

5. Reconnect in USB service mode and save a read-only 4-block baseline snapshot:
   ```bash
   python3 tools/g81_vollsnap.py --out pre-snapshot.json
   ```
   Expected: `OK 4 blocks x 1024 B, 0 errors`.
6. Run the **no-op ACK test** (reads `0x01f74dac` and writes the exact same `0x0000` back — changes nothing):
   ```bash
   python3 tools/g81_ram_unlock.py --noop --yes-write
   ```
   Expected: guard log shows `ok: true` and prints `OK`.
7. Perform the **single volatile write** (`0x01f74dac`: `0x0000 -> 0x0001`):
   ```bash
   python3 tools/g81_ram_unlock.py --yes-write
   ```
   The script verifies `before == 0x0000`, writes `0x0001`, immediately reads back `0x0001`, and appends both records to `GUARD-ram-unlock.jsonl`.
8. **Unplug the USB cable without powering off.** Check the camera screen: the recording timer should show the SD card's remaining time instead of `29:59`.
9. Verify with a > 30-minute test recording (tripod, AC power or full battery).
10. **Revert to stock:** power off, remove the battery for ~10 seconds, reinsert, and boot normally. Optionally re-read `0x01f74dac` via `0x9B` to confirm it returned to `0x0000`.

## 5. Hard Rules

- Write **only** to `0x01f74dac` (enforced by whitelist in `tools/g81_ram_unlock.py`).
- **Never** write to `0x00040428` (model/region code) or any flash/EEPROM shadow address (`0x00040000`–`0x00048FFF` / `0x80040000`–`0x80048FFF`).
- Always verify the pre-read value (`0x0000`), verify the immediate read-back (`0x0001`), and log every write.
- Stop and power-cycle on any unexpected reply, checksum error, timeout, or display anomaly.

## 6. If You Delegate This Workflow to an AI Agent

- A human must place the camera in service mode, verify battery ≥ 50 %, unplug USB, and perform the power-cycle.
- The agent must run Stage A read-only checks and `tools/g81_vollsnap.py` first, display the results, and wait for **explicit human approval** before running `--noop` or `--yes-write`.
- The agent must halt immediately on any unexpected value rather than guessing alternate addresses.

## 7. Troubleshooting

- **Camera shows `04DA:2372` instead of `04DA:2370`:** camera is in normal PC mode, not USB service mode.
- **No Panasonic USB device found:** check you are using a data cable (not charge-only) directly attached to the computer without a hub.
- **`29:59` still shown after unplugging:** the write failed or the camera was powered off; check `GUARD-ram-unlock.jsonl` for `ok: true`.
- **Camera stops responding over USB:** run `python3 tools/g81_usb_reset.py`, or unplug USB and remove the battery for 10 seconds.
- **Recording still stops at 29:59:** check your firmware version (must be V1.60 EU) and Stage A values. Do not guess other RAM addresses.
