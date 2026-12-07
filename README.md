![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/check/badge.svg)

# Charge-pump PLL for Tiny Tapeout (GF180)

The ECE 298A term project: a charge-pump phase-locked loop on one Tiny Tapeout
GF180 tile. A current-starved ring VCO is locked to the reference on `clk`, at
8 × N times the reference (N = 1 to 5), with a lock detector.

- **To review it** (where it stands, pictures, the decisions waiting for
  you): [docs/review/README.md](docs/review/README.md). Every stage's recorded
  result, and the command to see it work yourself:
  [docs/review/stages.md](docs/review/stages.md)
- The paper (design and results, with figures): [docs/paper/paper.pdf](docs/paper/paper.pdf)
- The datasheet: [docs/info.md](docs/info.md)
- Goals and their status: [GOALS.md](GOALS.md)

## Where it stands

Commit `18f129f` is the design submitted to Tiny Tapeout on 2026-12-06. On it
the tile hardens (setup worst slack +2.15 ns, hold +0.19 ns), passes full-tile
DRC, LVS and Tiny Tapeout's precheck, and the gds, docs, test and check
workflows pass. The extracted analog macro passes its post-layout bounds at all
31 corners, and the loop locks at 100 MHz at all six bounding corners with the
extracted macro and the gate-level digital (all 2026-12-01; the records are
listed in [docs/review/stages.md](docs/review/stages.md), which does not list
the analog `em_ir` and release records; both are FAIL).

Still open on that commit:

- `em_ir` on the analog macro is recorded as FAIL and nothing is waived, so
  the analog release gate fails on that one record. What is still flagged,
  and why the checker charges current to cuts that carry none, is in
  [blocks/pll/analog/reports/em_ir-notes.md](blocks/pll/analog/reports/em_ir-notes.md)
  (chip-flow issue #621; issue #68 was closed by #72 on 2026-12-01, and
  em_ir is still recorded FAIL after it).
- Sign-off H2-a9fad5 was presented on 2026-10-28 on the October layout and
  waits for the owner; no sign-off has been presented for the submitted
  layout.
- Issue #62 (the pump's net offset at mid-range vctrl) was measured before
  the pump fix and has not been re-measured since; issue #66 (13 standby
  holds not yet declared in `spec.yaml`) is open.

## Where things are

| Path | What |
|---|---|
| `blocks/pll/analog` | the analog half: netlist, spec, benches, the layout generator and its GDS |
| `blocks/pll/digital` | the digital half: RTL, formal, testbenches, the standalone harden |
| `blocks/pll/interface.yaml` | every signal between the two halves, and the two analog pads |
| `blocks/pll/tb` | the whole loop: linear model, RTL with a behavioural analog model, and the co-simulation with the transistor-level analog |
| `src/`, `test/`, `info.yaml` | what the Tiny Tapeout flow reads |
| `tests/check.sh` | the fast check every pull request passes |
| `tests/score.sh` | the share of GOALS.md's checkable done-lines that pass |

The design is built with [chip-flow](https://github.com/Hive-RSI-Lab/hive-chip-flow)
and the IIC-OSIC-TOOLS tree (ngspice, magic, netgen, klayout, LibreLane).

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that makes it easier and cheaper to get
digital and analog designs manufactured on a real chip. See
https://tinytapeout.com and, for analog projects, https://tinytapeout.com/specs/analog/.
