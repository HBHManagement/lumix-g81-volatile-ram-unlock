# Lumix G81 — Volatile RAM Unlock for the 29:59 Recording Limit

Panasonic Lumix DMC-G81 (sold as G80/G81/G85 depending on region) stops every
video recording at **29:59** on EU units. The cap is an obsolete software timer
originally introduced for European video-camera import tariffs, not a hardware
limitation.

This repository provides the **non-destructive, volatile RAM unlock**: a single
16-bit RAM write over the camera's built-in USB service interface (`04DA:2370`).

```text
0x01f74dac : 0x0000  ->  0x0001
```

Nothing touches flash memory, EEPROM, firmware signatures, or the SD card.
Powering off the camera resets everything straight back to stock.

---

## What Was Observed on the Test Camera

| Item | Result |
|---|---|
| Target address | `0x01f74dac` (16-bit halfword in volatile RAM) |
| Write operation | `0x0000` → `0x0001` via USB service op `0x9C` |
| Read-back after write | `0x0001` (verified and logged) |
| Display after unplugging USB | SD remaining time (`3h 22min`) instead of `29:59` |
| Real test recording | Ran **past 30 minutes** without stopping |
| Revert | Power off + battery out for 10 s → `0x01f74dac = 0x0000`, `29:59` back |
| Untouched | 4 GB file split, thermal shutdown, battery, SD card capacity |

Test hardware: one EU DMC-G81 (`0x00040428 = 0x0102`), firmware **V1.60**, USB
service ID `04DA:2370`. Tested on one camera and one firmware version — **stop
immediately if any read-only check differs on your camera**.

---

## Quick Start

Read [`docs/PROCEDURE.md`](docs/PROCEDURE.md) and
[`docs/CHECKLIST.md`](docs/CHECKLIST.md) first. Short form:

```bash
python3 -m pip install --user pyusb libusb-package

# 1. Stage A — strictly read-only verification
python3 tools/g81_usb_probe.py                       # verify 04DA:2370 is present
python3 tools/g81_service_read.py --check            # expect: 0x80000000 -> 0x0012
python3 tools/g81_service_read.py \
  --read 0x00040426 --read 0x80040426 \
  --read 0x00040428 --read 0x01f74dac \
  --read 0x01d9c51c --read 0x01d9c520 --read 0x01d9c524 \
  --out stageA.json                                  # expect: 0, 0, 0x0102, 0, 0, 1, 1

# 2. Stage B — snapshot, no-op ACK test, then single volatile RAM write
python3 tools/g81_vollsnap.py --out pre-snapshot.json
python3 tools/g81_ram_unlock.py --noop --yes-write   # ACK test, changes nothing
python3 tools/g81_ram_unlock.py --yes-write          # 0x01f74dac: 0x0000 -> 0x0001
```

Then **unplug the USB cable without powering off** and check the camera display.
To revert to stock, turn the camera off and remove the battery for ~10 seconds.

---

## Repository Layout

| Path | Content |
|---|---|
| `docs/PROCEDURE.md` | Complete step-by-step guide: Stage A (read-only) and Stage B (single RAM write) |
| `docs/PROTOCOL.md` | USB service protocol: frames, opcodes, checksums, endpoints, RAM ranges |
| `docs/SAFETY.md` | Safety guarantees and why `0x01f74dac` stays strictly in volatile RAM |
| `docs/CHECKLIST.md` | Tick-box safety checklist to complete before running the unlock |
| `docs/EVIDENCE.md` | Verified measurement chain from live hardware testing |
| `tools/g81_usb_probe.py` | Check USB presence (`04DA:2370`) and descriptors (read-only, macOS/Linux/Windows) |
| `tools/g81_service_read.py` | Read-only USB service transport (op `0x9B` & `0x5C` — cannot write) |
| `tools/g81_vollsnap.py` | Read-only 1 KiB RAM snapshot around the target addresses (4 blocks default) |
| `tools/g81_ram_unlock.py` | Whitelisted setter — accepts **only** `0x01f74dac: 0x0000 -> 0x0001` |
| `tools/g81_write_probe.py` | Low-level op `0x9C` write primitive with hard EEPROM-shadow blocklist |
| `tools/g81_usb_reset.py` | Re-enumerate the camera over USB if a session becomes unresponsive |
| `reports/GUARD-write-probe-2026-12-07.jsonl` | Raw guard log from the verified live test (`0x1f74dac` no-op + write) |
| `reports/g81-vollsnap-plan-min.json` | Minimal 4-block read-only snapshot address plan |

---

## Hard Safety Rules

- **Write only to `0x01f74dac`.** `tools/g81_ram_unlock.py` enforces a single-address whitelist in code.
- **Never write to `0x00040428` (model/region code) or the EEPROM shadow (`0x00040000`–`0x00048FFF` / `0x80040000`–`0x80048FFF`).** Both ranges are hard-blocked in `tools/g81_write_probe.py`.
- **Pre-read verification required:** the setter refuses to write if `0x01f74dac` is not `0x0000`.
- **Immediate read-back & logging:** every write is verified with op `0x9B` and logged to `GUARD-ram-unlock.jsonl`.
- **Stop on any deviation:** if any address, checksum, or reply differs, stop and power-cycle.

---

## Disclaimer

Unofficial hobby experiment, not affiliated with Panasonic. This repository
contains **no Panasonic firmware binaries**, **no encryption keys**, **no raw
RAM dumps**, and **no firmware flashing or signature-bypass tools**. Writing to
a camera's RAM over a vendor service interface still carries inherent risk. No
warranty and no liability for damage, data loss, voided warranty, or bricked
hardware. Use strictly on hardware you own, at your own risk, and only if your
Stage A read-only values match.

---

## Related & Acknowledgements

- Protocol & community references: [`rileydeacon/s5-unlocker`](https://github.com/rileydeacon/s5-unlocker) (MIT) for the USB service frame layout; `anthtogs/lumix-g9-ram-unlocker` for the volatile RAM-flag approach on the Lumix G9.
- Background research notes (partially `[REDACTED]`): `HBHManagement/lumix-g81-recording-limit-hack`.

## License

MIT — see [LICENSE](LICENSE).
