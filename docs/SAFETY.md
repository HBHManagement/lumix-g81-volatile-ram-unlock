# Safety Rules

The entire goal of this repository is to keep the unlock **100 % volatile** and
non-destructive. These rules and code guards keep it that way.

## Why `0x01f74dac` Stays Volatile

The Lumix G81 keeps an EEPROM shadow in RAM around `0x00040000`–`0x00048FFF`
(and its cached alias `0x80040000`–`0x80048FFF`). Writing inside that region
risks flushing changes back into persistent EEPROM on shutdown.

The target recording-limit flag sits at **`0x01f74dac`**, completely outside
both EEPROM shadow windows, in ordinary volatile RAM that the camera resets to
`0x0000` on every boot. During Stage A, you also verify that `0x00040426` is
already `0x0000` — so the EEPROM shadow is never touched at all.

## Enforced Safety Guards

1. **RAM only — zero flash writes.** No script in this repository writes flash,
   EEPROM, or the SD card. `tools/g81_service_read.py` does not even implement
   the write opcode.
2. **Single-address whitelist in `tools/g81_ram_unlock.py`.** Accepts **only**
   `0x01f74dac` (`0x0000 → 0x0001`) and refuses every other address. Requires
   an explicit `--yes-write` flag.
3. **Hard EEPROM-shadow blocklist in `tools/g81_write_probe.py`.** The low-level
   `write_half()` primitive itself refuses any address in
   `0x00040000`–`0x00048FFF` or `0x80040000`–`0x80048FFF`, making accidental
   writes to `0x00040428` (region code) or EEPROM shadow impossible.
4. **Refuse on unexpected pre-read state.** `g81_ram_unlock.py` reads
   `0x01f74dac` first and aborts immediately if the current value is not
   `0x0000`.
5. **Mandatory read-back verification.** An op `0x9C` ACK is never treated as
   sufficient. Every write is immediately read back via op `0x9B` and compared;
   any mismatch aborts.
6. **Append-only guard log.** Every pre- and post-write state is appended to
   `GUARD-ram-unlock.jsonl` with UTC timestamps.
7. **Baseline snapshot before writing.** `tools/g81_vollsnap.py` saves four
   read-only 1 KiB RAM blocks locally before you perform any write.
8. **Human-in-the-loop unplug.** The unlock takes effect only after a human
   unplugs the USB cable without powering off.
9. **One camera, one firmware verified.** Verified on one EU G81 with firmware
   **V1.60**. If your firmware or Stage A values differ, **stop** — never guess
   alternate addresses.

## Fail-Safe Recovery

- If a USB session stalls, run `python3 tools/g81_usb_reset.py` or unplug USB.
- A full power cycle (**power off + remove battery for 10 seconds**) always
  restores volatile RAM back to stock (`0x01f74dac = 0x0000`).

## Honest Limitations

- **4 GB file splitting** (FAT32/camera filesystem limit) is unaffected — long
  recordings continue smoothly across split files.
- **Thermal shutdown**, battery capacity, and SD card space remain unchanged.
- **Volatile by design:** the unlock must be re-applied after each power-off.
