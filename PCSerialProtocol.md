# PC serial protocol — commands over USB (`Serial` on Mega ADK)

This lets a **PC** drive **Marcduino** boards through the same **USB serial** port as the **Mega ADK** (`Serial`, typically **115200**).

**Note:** `Serial` is also used for **debug logs** to the PC. If your terminal **echoes** traffic or you paste unrelated text, the firmware may treat it as protocol input.

## Enable / disable

- Controlled by:

  `#define ENABLE_PC_TO_MARCDUINO_FORWARDING ...`

- The parser runs only when that define is enabled.

## Protocol (one line per command)

- Send **one command per line**, terminated with `\n` or `\r\n` (`\r` alone is accepted).
- If the line already ends with `\r`, it is kept; otherwise the firmware **adds** `\r` when forwarding to Marcduino UARTs as needed.

## Commands

### `HELP`

Prints protocol help on `Serial`.

### `PING`

Replies with `PONG`.

### `S1:<COMMAND>`

Forwards `<COMMAND>` to `Serial1` (dome or body Marcduino depending on your wiring).

Examples:

- `S1::SE01`
- `S1::OP11`

`<COMMAND>` may start with `:` (Marcduino / BetterDuino style), e.g. `:SE01`.

### `S3:<COMMAND>`

Forwards `<COMMAND>` to `Serial3`.

Examples:

- `S3::OP04`
- `S3::CL00`

### `DT:<LOCAL>`

Optional prefix meaning **handle on the Mega over USB only** — nothing is sent to `Serial1` / `Serial3`. The part after `DT:` must be one of the same **local** forms as without any prefix: `HELP`, `PING`, or `MD:<mdFunc>` (0–89).

Examples:

- `DT:HELP`
- `DT:PING`
- `DT:MD:14`

Marcduino-style lines (`*…`, `:…`, `#…`, `@…`, etc.) **cannot** be used after `DT:`; forward those with `S1:` (dome) or `S3:` (body), e.g. `S1:*ON00`.

### `MD:<mdFunc>`

Calls `marcDuinoButtonPush(1, mdFunc)` with **type = 1** (standard Marcduino function code).

This uses the same `switch (MD_func)` path as the PS3 Nav button map.

**Do not** prefix this with `S1:` or `S3:` — the Mega must receive the line as `MD:14` (etc.) on USB. If a PC tool prepends `S1:`, the payload is forwarded to Serial1 as text and BetterDuino will not run `marcDuinoButtonPush` on the Mega.

Examples:

- `MD:14` — Full Awake+ reset (if mapped in your sketch)
- `MD:30` — Open all dome panels
- `MD:33` — Close all dome panels

## ROS2D2: autonomous mode and face tracking (`ENABLE_ROS2D2`, `ENABLE_DOME_TRACKER`)

Commands sent by the Raspberry Pi running ROS2D2 (the ROS 2 brain).
They all start with `ROS:`, in exact upper case, so they stand apart from the console commands above.

**Off by default** (`#define ENABLE_ROS2D2 0`): the sketch then builds byte for byte as before and none of this exists, so droids without ROS2D2 are not affected. Set it to `1` to use it.

**The autonomous mode is switched on only from the controller: PS + L2 on the foot Nav.**
The same combo switches it off, and so do touching the foot stick, losing (or a fault on) the
foot controller, disabling the drive stick (PS + CROSS) and `ROS:AUTO:0`. After that the droid
stays still until PS + L2 again; nothing resumes by itself. The Mega boots with the mode off.

**Face tracking (the dome follows faces) is a separate mode: PS + L2 on the dome Nav.**
The same combo switches it off, and so do losing (or a fault on) the dome controller and
`ROS:TRACK:0`. The dome stick does not switch it off: it only holds the tracker off for
`DOME_TRACKER_MANUAL_HOLD_MS` (2 s). The two modes are independent: the dome can follow faces
with the feet still, and the feet can drive on their own with the dome left alone. Face
tracking needs a dome Nav. The Mega boots with it off.

| Command | What it does | Reply |
|---|---|---|
| `ROS:FOOT:<drive>,<turn>` | Feet, Sabertooth units −127..127 each, clamped to `FOOT_AUTO_MAX_DRIVE` / `FOOT_AUTO_MAX_TURN` and ramped by `FOOT_AUTO_RAMP`. The feet stop if none arrives for `FOOT_AUTO_TIMEOUT_MS` (300 ms). Only in autonomous mode | None (the Pi sends ~15 a second). `ERR FOOT AUTO OFF` when the mode is off, at most once a second |
| `ROS:AUTO:0` | Switch the autonomous mode off | `AUTO OFF pi` (or the current state if it was already off) |
| `ROS:AUTO:?` | Ask for the state | `AUTO ON <mode>` or `AUTO OFF <reason>` |
| `ROS:BIND:<COMBO>,<mode>` | Assign a controller combo to a mode (`goto`, `forward`, `patrol`, `follow`, `free`, `come` or `gestures`; `none` frees it). Up to 8 assignments; an assigned combo no longer fires its MarcDuino function. Combo names: `FOOT_PS_L2`; `FOOT_<D>` plus `_CROSS`, `_CIRCLE`, `_L1`, `_PS`, `_L3`; `DOME_<D>` plus those and `_L2`, `_L2_CROSS`, `_L2_CIRCLE`; `<D>` = `UP`, `DOWN`, `LEFT` or `RIGHT` (e.g. `FOOT_UP_PS`) | `BIND OK <COMBO> <mode>`, `ERR BIND FULL`, `ERR unknown combo`, `ERR unknown mode` |
| `ROS:BIND:CLEAR` | Free every assignment | `BIND CLEAR` |
| `ROS:BIND:RESET` | Back to the default, also at start-up: `FOOT_PS_L2` -> `goto` | `BIND RESET` |
| `ROS:TRACK:0` | Switch face tracking off | `TRACK OFF pi` (or the current state if it was already off) |
| `ROS:TRACK:?` | Ask for the state | `TRACK ON` or `TRACK OFF <reason>` |
| `ROS:DOME:<speed>` | Dome, −127..127, clamped to `DOME_TRACKER_MAX_SPEED`. Stops after `DOME_TRACKER_TIMEOUT_MS` without one; the dome stick always wins (and holds off the tracker for `DOME_TRACKER_MANUAL_HOLD_MS`). Only with face tracking or a mode on | None |
| `DM:<speed>` | Same as `ROS:DOME:`, kept for the DomeTracker proof of concept | None, or `ERR Invalid DM speed` |

`ROS:AUTO:1` (or anything but `0` / `?`) → `ERR ROS:AUTO only 0 or ?`: the Pi cannot switch the mode on.
`ROS:TRACK:1` → `ERR ROS:TRACK only 0 or ?`, for the same reason.
Malformed numbers, out-of-range values or extra characters → `ERR ROS:FOOT needs <drive>,<turn> from -127 to 127` (or the `ROS:DOME` equivalent), and nothing moves.

The Mega also prints the state by itself every time it changes:

```
AUTO OFF boot          at start-up
AUTO ON <mode>         a mode combo (PS + L2 on the foot Nav -> goto by default)
AUTO OFF <reason>      reason: button | stick | controller | pi
TRACK OFF boot         at start-up
TRACK ON               PS + L2 on the dome Nav
TRACK OFF <reason>     reason: button | controller | pi
```

`FOOT_AUTO_ON_MD_FUNC` / `FOOT_AUTO_OFF_MD_FUNC` play a MarcDuino function (a sound, for example)
when the mode goes on or off; 0 = silent.

### Virtual PS3 Navs (`ENABLE_VIRTUAL_PAD`)

The ROS2D2 web console's **Remote** window drives a foot and a dome PS3 Nav through the Pi, to try
the droid at home without the real controllers. The sketch takes them exactly as real Navs: the
same buttons do the same things (MarcDuino actions, the modes, face tracking, the sticks). Needs
`ENABLE_ROS2D2`; with `#define ENABLE_VIRTUAL_PAD 0` (in `ShadowMDLite.ino`) the sketch is exactly as before. The pure logic is in `VirtualPad.h`, tested on a PC
(`test/VirtualPadTest.cpp`, `test/PreferRealTest.cpp`).

| Command | What it does | Reply |
|---|---|---|
| `ROS:PAD:<F\|D>,<buttons>,<x>,<y>` | One Nav's whole state: `F` foot, `D` dome; `buttons` 4 hex digits (upper case), `x` and `y` the stick 0..255 (128 = centre) | None |
| `ROS:PAD:?` | Which Nav drives each slot | `PAD F:<real\|virtual\|none> D:<real\|virtual\|none>` |

Button bits (as `DroidButton`): bit 0 UP, 1 DOWN, 2 LEFT, 3 RIGHT, 4 CROSS, 5 CIRCLE, 6 L1, 7 L2,
8 L3, 9 PS. Example: foot PS + L2 is `ROS:PAD:F,0280,128,128`.

Like a real Nav, the console sends each Nav's state all the time (20 a second) while its window is
open, at rest too. The safety comes from that:

- **A real Nav in use always wins**: a real Nav moved in the last 0.5 s takes the slot, and the
  virtual one is ignored until the real one is still.
- **Silence lets go**: 300 ms without a `ROS:PAD` for a Nav and its buttons are let go and its stick
  centred; after 2 s it counts as switched off, so the sketch's own "controller lost" paths stop the
  feet and the dome and switch the modes and face tracking off.
- The virtual Nav has no Bluetooth address: the address check of `onInit` lets it through, and
  dropping it never touches a real Nav.

The Mega prints `PAD F:<...> D:<...>` every time a slot changes, and answers `ROS:PAD:?` the same
way (the console asks on connecting, to know whether the firmware has the virtual Navs).
When a virtual press (buttons held, not at rest) does not get through because the real Nav is in
use, the Mega prints `PAD CUT F` or `PAD CUT D` once for that press: the Pi (Gestures) then knows
the combo it pressed was cut and does not count it as done.
Errors: `ERR PAD form`, `ERR PAD F|D`, `ERR PAD buttons`, `ERR PAD x,y`, `ERR PAD end` (short on
purpose: every string costs Mega RAM); nothing changes on that Nav.

## Replies

On valid `HELP` / `PING` / `S1` / `S3` / `MD`, the firmware may print lines such as:

- `ShadowMD PC Serial forwarding ON`
- `PONG`
- `OK forwarded to Serial1` / `OK forwarded to Serial3`
- `OK marcDuinoButtonPush(1, mdFunc)`

On bad input (exact text is firmware-defined), for example:

- `ERR formato…` — use `S1:` / `S3:` for Marcduino, or local `HELP` / `PING` / `MD:<n>` / `DT:…`
- `ERR Missing mdFunc`, `ERR Invalid mdFunc`, `ERR mdFunc out of range (0-89)`, etc.
