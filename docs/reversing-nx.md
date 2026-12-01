# Reverse-engineering nx

Techniques used to understand `nx` (INIT's stock app, `NxProx`) and the cVEND
reader protocol. They are here so the steps do not have to be rediscovered. The
order is roughly cheapest and least invasive first.

## The toolkit

### 1. `strings` on the binary (offline, from the dump)

`NxProx` is stripped, but strings exposed most of its structure:

- Source paths like `/mnt/nx/src/base/com/ipp/NxIppFeig.cpp`, which are a free
  table of contents for the codebase. Grepping these maps out every `NxIpp*`,
  `NxFeig*`, and `NxBarcodeScanner*` module.
- Validation regexes, for example `Fahrzeugadresse\s*=\s*[1-9][0-9]*`. That is
  exactly what nx checks to decide it has a vehicle address and can go in service.
- Error strings such as "No vehicle.dat inside parameter archive" and "External
  EEPROM Hardware err". Each one is a signpost to a code path and a condition.
- Command tables: the `NxExe` subcommands (`eepromdump`, `watchdog`), the shell
  commands (`led`, `ledseq`, `ledtest`), and `NxRemoteShellService: PortNo = 26`.
- Feature handles: `SelectIdleCard`, `NxIppBuzzerRequest`, `NxIppLEDsRequest`.

```
strings -n 4 NxProx | grep -iE '<thing>'
strings -n 4 NxProx | grep -E '/mnt/nx/src/'   # the module map
```

### 2. nx's own config and scripts

`env.ini`, `gui.xml`, `opscript.nxs`, `rc5.tab`, and `inittab.ini` under
`/init/efad/pgm/` are human-readable. "What does nx do" is often written down
there, with no reversing needed.

### 3. Runtime logs

`journalctl -u nx` is verbose and gave us a lot cheaply:

- the FEIG reader state machine: `cVEND state change to CONNECTED` to
  `INITIALIZED`;
- the key dependency: `POST /v1/device/keys ... Failed to get Keys (H901)`;
- live card events: `Desfire card detected` and `removed`.

Reading nx's log while poking it answered more than disassembly would have.

### 4. `/proc/<pid>/fd` introspection

Listing nx's open file descriptors showed it opens only `fb0`, `ttymxc2`,
`ttymxc3`, and `ttyUSB0`. That proved there is no touchscreen, since no input
device is ever opened, and confirmed which UART is which peripheral.

```
ls -l /proc/$(pgrep -f NxProx)/fd | grep /dev/
```

### 5. Framebuffer capture

`cat /dev/fb0`, interpreted as 800x480 BGRX, lets you see nx's actual screen: OUT
OF SERVICE versus the live SCAN/TAP screen. Its visible state machine, observed
directly.

### 6. `LD_PRELOAD` syscall interception

A small C shim (`sniffer/cvsniff.c`) wraps `read()` and `write()` and logs any
traffic on the reader's fd. Three details made it work here:

- it uses raw `syscall()` calls only, so it needs just glibc 2.4 base symbols and
  loads on the 2019 userland;
- it identifies the target fd by `readlink`-ing `/proc/self/fd/N` for `ttymxc3`
  and `ttymxc2`;
- it is preloaded through a systemd drop-in, so nx runs normally and keeps feeding
  the watchdog instead of being a fragile hand-launched copy:

```
mkdir -p /run/systemd/system/nx.service.d
printf '[Service]\nEnvironment=LD_PRELOAD=/init/cvsniff.so\n' \
  > /run/systemd/system/nx.service.d/sniff.conf
systemctl daemon-reload && systemctl restart nx
```

This captured the exact bytes nx sends the reader: the init sequence, and the fact
that it sends nothing afterward to sustain scanning.

### 7. Component substitution

`keyserver/keyserve.c` replacing `abtproxy` on port 80 is reverse-engineering by
substitution. Swap a dependency and watch nx's reaction. It confirmed the
key-fetch gating and drove nx fully in service offline.

### 8. The unstripped sibling

`NxProx` is stripped, but `proxy_server` (abtproxy) is built with debug info. The
unstripped sibling's symbols and strings gave the shared JSON schema and HTTP
routes for free.

### 9. The parameter table

`NxParam.dat` in the `.p72` parameter archive lists parameter ids and values with
no names. The names are in `NxProx`: a table of 36-byte entries, little-endian
32-bit words `{id, default, ?, min, max, type, ptr, description, 0}`. Find a
description string's address, search the binary for that pointer, and the id sits
seven words before it. That is how 10017 "Watchdog time" and the other watchdog and
backlight parameters in `INTERFACE.md` were identified.

To find the code that uses a string, disassemble as Thumb-2
(`objdump -d --triple=thumbv7a-linux-gnueabihf NxProx`). The binary loads string
addresses with `movw`/`movt` pairs, not literal pools, so match the pair's halves
against the string's address.

## Two gotchas

- Run nx under systemd, not by hand. A hand-launched copy holds the hardware,
  blocks the service from starting, and dies with your SSH session. That takes the
  watchdog feed with it, which powers the unit off.
- Disable the PIC32 watchdog the instant you stop nx, in the same command, not a
  step later.

## The streaming reader frames

While the cVEND scans (continuously, see `INTERFACE.md`), it pushes a stream of
frames. Two matter.

### `0xD1` card record: the idle/state stream

This streams continuously whether or not a card is present. It is EMV-style
BER-TLV: an outer container tag `ff fe e0 04` holding FEIG proprietary tags
`df fe e0 NN`.

```
05 fffee004 39              count=05, container tag fffee004, len=0x39
  df fe e0 08  01  10       poll/state counter A  (seen 10 -> 15 -> 19)
  df fe e0 09  01  01       poll/state counter B  (seen 01 -> 02 -> 05)
  df fe e0 0a  03  000000
  df fe e0 0e  08  00...00  card token / UID slot (8 bytes), zero when unhandled
  df fe e0 0b  01  00
  df fe e0 0c  06  00...00
  df fe e0 0d  02  0000
```

The `08`/`09` fields change frame to frame. That is the stream ticking between
scans, and they look like the reader's poll or RF-field state counters. All the
data fields are zero while scanning an unhandled or absent card. The `df fe e0 0e`
slot (8 bytes) is where a handled card's token or UID lands once nx has the
application keys and processes the tap. Without keys it stays zero and the UID
arrives through `0xBE` instead. The community `rust-feig-app` labels `0xD1` "EMV
transaction success", which is consistent with this being the fare/token record.

### `0xBE` unhandled card: the UID carrier

For card types not enabled (the standalone case), each card arrives as `0xBE`,
with the fields at fixed offsets whatever the card:

```
0      status (00 = card present)
1      card class, as seen: 02 ISO14443-4A, 06 MIFARE Classic, 0c DESFire
2-7    zero
8-17   UID, right-aligned in a 10-byte field
18-19  ATQA, u16 little-endian
20     SAK
21-    ISO14443-4 only: the ATS, starting with its length byte; zero-padded after
```

A captured DESFire frame. It ends after the ATQA with no SAK byte; whether the
capture was trimmed is unknown.

```
00                     status (card present)
0c                     card class (DESFire)
00 x9                  zero
04 50 67 0a 81 22 90   7-byte UID (NXP cards start 0x04)
44 03                  ATQA 0x0344, typical of DESFire
```

ATQA bits 7-6 give the UID length (4, 7 or 10 bytes), so a UID with a zero first
or last byte still decodes. `pm3.py`'s `parse_card_be()` reads it this way. For
enabled card types the UID instead comes in a `0xD5` (card in/out) or `0xB1`
(ISO14443A read) frame. See `INTERFACE.md` for those.

### Reading UIDs

The `0xD1` stream is the reader's own heartbeat and state. It carries no UID in
the keyless case, so do not wait on it. Watch for `0xBE`, or `0xD5`/`0xB1` if you
enable card types, and pull the UID from there. Keep the `0x04` status keepalive
going so the `0xD1` stream, and the scanning behind it, never stops.
