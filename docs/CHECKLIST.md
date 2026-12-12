# Checklist Before Touching the Camera

Tick every box actively. Do not skip a stage. If any box cannot be ticked, stop.

## Stage A — Read-Only (`0x9B`, Zero Write Risk)

### A.1 Before Connecting
- [ ] Battery at least 50 %, or a dummy battery / AC adapter.
- [ ] Direct USB **data** cable (not charge-only), no unstable hub.
- [ ] Confirmed camera firmware is **V1.60 (EU)**.

### A.2 Connection
- [ ] Camera placed in USB service mode and connected.
- [ ] `python3 tools/g81_usb_probe.py` reports `VID=0x04da  PID=0x2370`.
- [ ] `python3 tools/g81_service_read.py --check` returns `0x80000000 -> 0x0012`.

### A.3 Read-Only Baseline Measurement
- [ ] Run:
  ```bash
  python3 tools/g81_service_read.py \
    --read 0x00040426 --read 0x80040426 \
    --read 0x00040428 --read 0x01f74dac \
    --read 0x01d9c51c --read 0x01d9c520 --read 0x01d9c524 \
    --out stageA.json
  ```
- [ ] Values match test camera: `0x0000, 0x0000, 0x0102, 0x0000, 0x0000, 0x0001, 0x0001`.
- [ ] `0x01f74dac` is `0x0000`. **If not: stop — your memory layout differs.**

### A.4 Hard Stop Criteria
- [ ] Any unexpected type byte, reply op, checksum/length error, or USB timeout → abort.
- [ ] PID is `0x2372` (PC mode) instead of `0x2370` → re-enter USB service mode.

### A.5 Post-Check
- [ ] Unplug USB, power off, power back on.
- [ ] Camera boots normally into shooting mode with no errors.

---

## Stage B — Single Volatile RAM Write (`0x9C`)

> Locked until Stage A passed, a fresh local snapshot is saved, and the person holding the camera gives an explicit go.

### B.1 Pre-Checks
- [ ] Stage A complete and normal boot confirmed.
- [ ] Fresh local snapshot saved:
  ```bash
  python3 tools/g81_vollsnap.py --out pre-snapshot.json
  ```
  (4 blocks × 1024 B, 0 errors).

### B.2 The Write
- [ ] No-op ACK test:
  ```bash
  python3 tools/g81_ram_unlock.py --noop --yes-write
  ```
  → `ok: true`, value unchanged (`0x0000`).
- [ ] Real volatile write:
  ```bash
  python3 tools/g81_ram_unlock.py --yes-write
  ```
  → `0x0000 -> 0x0001`, immediate read-back confirms `0x0001`.
- [ ] Entries logged in `GUARD-ram-unlock.jsonl`.
- [ ] **Unplug USB without powering off.** Display now shows SD remaining time (e.g. `3h 22min`) instead of `29:59`.

### B.3 Post-Check & Revert Test
- [ ] Test recording runs past 30 minutes (tripod, AC power or full battery).
- [ ] Power off, remove battery for 10 s, reinsert, boot normally.
- [ ] Optional: re-read `0x01f74dac` → back to `0x0000`, display back to `29:59`.

If any value differs from what this checklist expects, stop immediately — never guess another address.
