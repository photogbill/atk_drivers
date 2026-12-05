# atk_drivers — the custom radio drivers ATK uses

One repository for every radio driver ATK **modifies or writes**. ATK itself stays Apache-2.0 Python; the
drivers here are native libraries under their own (mostly GPL) licenses, built on the operator's machine
and loaded by ATK at run time — never linked into it.

Started 2026-12-05. Plan: `docs/ATK_DRIVERS_PLAN.md`. First driver: **atkrtl** (RTL-SDR, V4-aware).

## The rule this repo serves

Bill, 2026-12-05: ATK's overall capabilities are built to the highest-end equipment, so a user who has it
gets all of it — and ATK *also* gets the most out of the inexpensive radios. Both, not one or the other.

## Layout

```
atk_drivers/
  README.md                  this file
  docs/ATK_DRIVERS_PLAN.md   what is here, why, the order, the tests
  build_all.bat              builds every driver present (exits 0, [OK]/[--] per driver)   — P0
  common/                    the shared build helpers (MSVC probe, SHA-256-pinned fetch, logging)   — P0
  rtl/                       atkrtl: librtlsdr fork (RTL-SDR Blog base, V4-aware)   — P1
    LICENSE                  GPL-2.0 (librtlsdr's)
    UPSTREAM.md              exact upstream commits merged, and every ATK change on top
    src/  build.bat  tests/
  tuners/r82xx/              the R820T / R828D tuner code, shared by atkrtl AND atkdaq (KrakenSDR)   — P2
```

Each driver folder carries its **own** LICENSE and an `UPSTREAM.md` (where it came from, at which commit,
and every change ATK made, one line each). Nothing in this repo is copied into ATK's tree: ATK's
`get_atk_drivers.bat` builds here and copies the DLLs to `ATK\vendor\<driver>\bin\`, which the ctypes
bindings in ATK (`atk/core/*_native.py`, Apache-2.0) look for first. Build output and fetched upstream
source go under `build\` and `vendor\` here, both outside git.

## What does NOT move here

- **Upstream libraries ATK only builds, unmodified** (libhackrf, libbladeRF, libusb): ATK's existing
  `get_hackrf.bat` / `get_bladerf.bat` keep fetching and building them. They come here only if ATK ever
  has to change them.
- **atkdaq** (the KrakenSDR DAQ program) and **atkuhd** (the UHD wrapper) stay their own repositories —
  they are programs with their own plans, not drivers. atkdaq takes the shared tuner code from
  `tuners/r82xx/` here (P2), so one fast-retune fix serves the RTL-SDR and all five Kraken channels.
"# atk_drivers" 
