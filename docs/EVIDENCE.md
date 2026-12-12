# Live-Test Evidence

Summary of the live verification run on 2026-12-07 on a self-owned EU Panasonic
Lumix DMC-G81 (firmware V1.60). The write guard log is preserved in
[`reports/GUARD-write-probe-2026-12-07.jsonl`](../reports/GUARD-write-probe-2026-12-07.jsonl).

## 1. Stage A — Read-Only Baseline

Read with op `0x9B` before any write. Liveness check first:
`0x80000000 -> 0x0012`.

| Address | Value | Meaning |
|---|---|---|
| `0x00040426` | `0x0000` | EEPROM shadow flag, already `0x0000` (untouched) |
| `0x80040426` | `0x0000` | Cached alias — identical |
| `0x00040428` | `0x0102` | EU model/region code (**never written**) |
| `0x01f74dac` | `0x0000` | Target volatile recording-limit flag at rest |
| `0x01d9c51c` | `0x0000` | Reference neighbour (unused) |
| `0x01d9c520` | `0x0001` | Reference neighbour (unused) |
| `0x01d9c524` | `0x0001` | Reference neighbour (unused) |

Camera powered off and back on afterwards: normal boot, normal shooting screen.

## 2. Pre-Write Local Baseline Snapshot

Before writing, a read-only 1 KiB block snapshot (op `0x5C`, 0 errors) was
captured locally around the target and reference addresses (see the 4-block
address plan in `reports/g81-vollsnap-plan-min.json`: `0x00040400`,
`0x80040400`, `0x01d9c400`, `0x01f74c00`). Raw camera RAM dump files are
intentionally not committed to this public repository.

## 3. The Write

From `reports/GUARD-write-probe-2026-12-07.jsonl` (UTC timestamps):

```json
{"aktion": "stageB-pre",  "addr": "0x1f74dac", "vor": "0x0", "noop": true,  "utc": "2026-12-07T09:58:02.818307+00:00"}
{"aktion": "stageB-post", "addr": "0x1f74dac", "nach": "0x0", "erwartet": "0x0", "ok": true, "utc": "2026-12-07T09:58:02.929931+00:00"}
{"aktion": "stageB-pre",  "addr": "0x1f74dac", "vor": "0x0", "noop": false, "utc": "2026-12-07T09:58:07.504575+00:00"}
{"aktion": "stageB-post", "addr": "0x1f74dac", "nach": "0x1", "erwartet": "0x1", "ok": true, "utc": "2026-12-07T09:58:07.616058+00:00"}
```

Two writes, 4.7 seconds apart:
1. A no-op ACK test writing `0x0000` back (value unchanged, `ok: true`).
2. The single volatile write `0x0000 -> 0x0001`, immediately read back as `0x0001`.

Nothing else was written.

## 4. Observed Effect on the Camera

- USB unplugged **without** powering off.
- Display switched from `29:59` to the SD card's remaining time: `3h 22min`.
- A real video recording continued **past 30 minutes** without stopping.

## 5. Revert Verification

- Camera powered off, battery removed for 10 seconds, reinserted, booted.
- Camera booted normally.
- `0x01f74dac` read back as `0x0000`, and `29:59` returned on screen.
- All other reference addresses matched their Stage A values.

## Scope & Limitations

- Verified on one EU DMC-G81 running firmware V1.60.
- The 4 GB filesystem file split is untouched.
- Long-term thermal behavior over multi-hour shoots was not tested.
