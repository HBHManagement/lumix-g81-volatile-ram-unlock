# USB Service Protocol

Everything documented here was verified directly against a Panasonic Lumix
DMC-G81 (V1.60, EU); nothing is inferred from a datasheet.

## Device

| Item | Value |
|---|---|
| Vendor / product | `04DA:2370` (reports as `DMC-G80`) |
| Mode | USB service mode (not Mass Storage `04DA:2372`, not PictBridge `04DA:2374`) |
| Endpoints | one bulk OUT, one bulk IN — enumerated at runtime (`0x01` / `0x82` on the test unit) |
| Interface | vendor-specific (`ff/a0/b0`) |

If `python3 tools/g81_usb_probe.py` does not report `04DA:2370`, the camera is
not in service mode and the transport tools will refuse to connect.

## Control Request Before Every Bulk Transfer

```text
bmRequestType 0x40, bRequest 0, wValue 0, wIndex 0   -> before an OUT transfer
bmRequestType 0x40, bRequest 0, wValue 0, wIndex 1   -> before an IN transfer
```

## Read Frame (Op `0x9B`), 16 Bytes

| Byte | Meaning |
|---|---|
| 0 | `0x08` |
| 1 | `0x00` |
| 2 | `0xFF` |
| 3 | op `0x9B` |
| 4–7 | address, little endian |
| 8–13 | zero |
| 14 | checksum = sum of bytes `1..13`, mod 256 |
| 15 | `0x00` |

Reply: one type byte `0x08`, then a 16-byte frame:

| Byte | Meaning |
|---|---|
| 3 | `0x36` (read reply) |
| 4–5 | 16-bit value, little endian (`rx[4] \| rx[5] << 8`) |
| 14 | checksum, same rule |
| 15 | `0x00` |

Any deviation — type byte, reply op, checksum, length, or terminator — raises
an error immediately. `tools/g81_service_read.py` aborts instead of guessing.

## Write Frame (Op `0x9C`), 16 Bytes

Same 16-byte layout as a read frame with two differences: byte 3 is `0x9C`, and
bytes 8–9 carry the 16-bit value in little endian. The reply is one type byte
`0x08` followed by the 16-byte ACK frame:

```text
08 00 ff 01 00 00 00 00 00 00 00 00 00 00 00 00
```

The ACK alone is never treated as proof: `tools/g81_ram_unlock.py` immediately
issues a separate op `0x9B` read-back and compares the returned halfword.

`tools/g81_write_probe.py` implements op `0x9C` (with a hard EEPROM-shadow
blocklist); `tools/g81_service_read.py` deliberately omits writes so read-only
sessions cannot modify memory by accident.

## Block Read (Op `0x5C`), 1030-Byte Frame

Used for read-only 1 KiB baseline snapshots: start address at bytes 4–7
(1024-byte aligned), exclusive end address (`start + 1024`) at bytes 8–11,
checksum at `len - 2`. The reply is a type byte `0x01`, followed by a 1030-byte
frame whose header is `01 00 FF 05` and whose payload is `rx[4:4+1024]`.

## Timing

Keep a pause between consecutive block reads (`--pause-ms 100` default in
`tools/g81_service_read.py`). Reading too fast has frozen cameras in other
Lumix projects.

## Relevant Address Ranges on EU G81 V1.60

| Range | Meaning on the test camera |
|---|---|
| `0x00040000`–`0x00048FFF` | EEPROM shadow in RAM — **NEVER write** (hard-blocked in code) |
| `0x01F74DAC` | Volatile recording-limit RAM flag (`0x0000` → `0x0001`), well outside EEPROM shadow |
| `0x80000000`+ | Cached RAM aliases; `0x80000000` is used for the read-only liveness test (`0x0012`) |
| `0x80040000`–`0x80048FFF` | Cached alias of EEPROM shadow — **NEVER write** (hard-blocked in code) |
| `0x86820000`+ | Scratch/free RAM slot used by `g81_write_probe.py --noop` |
