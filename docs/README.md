# Docs index

Every written document in this repository, in one list. Most of them live
beside the design files they describe, because the chip-flow and Tiny Tapeout
tools read them there, so this page points to them rather than moving them.

## Start here

| Doc | What it is |
|---|---|
| [../README.md](../README.md) | the repository: what the PLL is, where it stands, where things are |
| [review/README.md](review/README.md) | the review: where it stands, pictures, and the decisions with their reasons |
| [review/stages.md](review/stages.md) | every gate, its recorded result, and the command to see it work (written by `review/stages.py`) |
| [PLL_Present.pdf](PLL_Present.pdf) | the presentation page as a PDF: key graphs, the loop, block by block, loop analysis, layout, decisions (from the design site's Present page; ends with the manual tests and versions) |
| [paper/paper.pdf](paper/paper.pdf) | the paper: design and results, with figures ([paper/README.md](paper/README.md) says how it is built) |
| [info.md](info.md) | the datasheet (Tiny Tapeout's docs workflow reads it) |
| [../GOALS.md](../GOALS.md) | the goals and how each closed |

## The design site as PDFs

Each page of the design site, printed as a document with a title page, numbered contents and page numbers. Links inside go to the public site. Rebuilt with `tools/site_pdf.py` in the site repo.

| Doc | What it is |
|---|---|
| [site/01_Start.pdf](site/01_Start.pdf) | Start: where the design stands, where it is weak, where to find each part, manual tests and versions (Dhyey's hand-built VCO and inverter dry run, doc and server tool versions) |
| [site/02_Blocks.pdf](site/02_Blocks.pdf) | Blocks: how the loop works and every block, with its sizing and why |
| [site/03_Results.pdf](site/03_Results.pdf) | Results: lock, dividers, VCO tuning, every measure at every corner, Monte Carlo |
| [site/04_Real_Sims.pdf](site/04_Real_Sims.pdf) | Real simulations: plots from the simulation runs on the submitted design |
| [site/05_Datasheet.pdf](site/05_Datasheet.pdf) | Datasheet: loop behaviour, output spectrum, jitter and every measured value |
| [site/06_Gates.pdf](site/06_Gates.pdf) | Gates: every check the design had to pass and where it stands |
| [site/07_Review.pdf](site/07_Review.pdf) | Review: the decisions made, how to evaluate them, what changing each would cost |
| [site/08_Verify.pdf](site/08_Verify.pdf) | Verify: every claim checked step by step, with evidence and how to reproduce it |

## Team notes (Dhyey)

| Doc | What it is |
|---|---|
| [PLL_Design_Workbook_v4.2.pdf](PLL_Design_Workbook_v4.2.pdf) | v4.2 (Dec 10), the workbook for designing the PLL on paper: the basics, each block (VCO, divider, PFD, charge pump), the loop with C1, R and C2, noise, then building it in simulation and Magic and measuring spectrum, jitter and specs; ends with a design sheet |
| [PLL_Tapeout_Learnings.pdf](PLL_Tapeout_Learnings.pdf) | what the tapeout taught us; this version adds the VCO layout notes (placement, snake resistor, taps, vias, extraction) |
| [PLL_Tapeout_Error_Log.pdf](PLL_Tapeout_Error_Log.pdf) | the errors hit during tapeout and how each was fixed, now in design-flow order (tools and setup, the inverter dry run, then the VCO) with a contents page and rules of thumb |

## Design

| Doc | What it is |
|---|---|
| [../blocks/pll/brief/proposal-classic-pll.md](../blocks/pll/brief/proposal-classic-pll.md) | the proposal: architecture, hand analysis of the loop, the three verification layers |
| [../blocks/pll/analog/spec/spec.md](../blocks/pll/analog/spec/spec.md) | what the analog half must do (bounds in `spec.yaml` beside it) |
| [../blocks/pll/analog/spec/topology.md](../blocks/pll/analog/spec/topology.md) | the analog circuit, block by block |
| [../blocks/pll/digital/spec/spec.md](../blocks/pll/digital/spec/spec.md) | what the digital half must do (bounds in `spec.yaml` beside it) |
| [../blocks/pll/tt/README.md](../blocks/pll/tt/README.md) | how the tile is assembled in Tiny Tapeout's analog-project shape |
| [../blocks/pll/top.override.md](../blocks/pll/top.override.md) | the top harden's config override, and why |

## Verification and results

| Doc | What it is |
|---|---|
| [../blocks/pll/tb/README.md](../blocks/pll/tb/README.md) | the whole-loop verification: linear model, co-simulation, corners, gate level |
| [../test/README.md](../test/README.md) | the cocotb RTL test Tiny Tapeout's test workflow runs |
| [../blocks/pll/analog/jitter/RESULT.md](../blocks/pll/analog/jitter/RESULT.md) | VCO and PLL jitter on the extracted layout |
| [../blocks/pll/analog/mc/README.md](../blocks/pll/analog/mc/README.md) | Monte Carlo mismatch on the analog benches (charge pump, overlap, start-up, VCO) |
| [../blocks/pll/analog/reports/em_ir-notes.md](../blocks/pll/analog/reports/em_ir-notes.md) | the open em_ir FAIL on the analog macro |
| [../blocks/pll/log/cosim_cov/README.md](../blocks/pll/log/cosim_cov/README.md) | where the cosim_cov run files came from |

## Sign-off records and run history

| Doc | What it is |
|---|---|
| [../blocks/pll/analog/log/H1-signoff.md](../blocks/pll/analog/log/H1-signoff.md), [H2-proceed.md](../blocks/pll/analog/log/H2-proceed.md) | the analog sign-off records: H1 approved (H1-ada9eb); H2 presented, not approved |
| `blocks/pll/log/P*-digest.md`, `blocks/pll/*/log/P*-digest.md` | chip-flow's per-phase run digests (analog, digital and the block) |
| [../blocks/pll/analog/log/fixer/it11/proposal.md](../blocks/pll/analog/log/fixer/it11/proposal.md) | one fixer iteration's notes (VCO stall at low vctrl) |
| [../blocks/pll/digital/log/precheck_run/precheck/reports/results.md](../blocks/pll/digital/log/precheck_run/precheck/reports/results.md) | an early precheck run (2026-10-05), not the submitted tile's; that record is `blocks/pll/reports/recorded/gate-precheck.json` |

## Superseded: kept for the record, read the newer one

| Older doc | Read instead |
|---|---|
| [../blocks/pll/analog/brief/spec.md](../blocks/pll/analog/brief/spec.md) (the brief the analog run started from) | [../blocks/pll/analog/spec/spec.md](../blocks/pll/analog/spec/spec.md) |
| [../blocks/pll/digital/brief/spec.md](../blocks/pll/digital/brief/spec.md) (the brief the digital run started from) | [../blocks/pll/digital/spec/spec.md](../blocks/pll/digital/spec/spec.md) |
| [../blocks/pll/analog/log/scratch/jitter/RESULT.md](../blocks/pll/analog/log/scratch/jitter/RESULT.md) (one-off schematic jitter run) | [../blocks/pll/analog/jitter/RESULT.md](../blocks/pll/analog/jitter/RESULT.md) |
| [../blocks/pll/analog/log/scratch/h1/digest.md](../blocks/pll/analog/log/scratch/h1/digest.md) (the digest of an earlier H1 challenge, H1-101694) | [../blocks/pll/analog/log/H1-signoff.md](../blocks/pll/analog/log/H1-signoff.md) |
| `paper/data/`, `paper/sims/` (an earlier revision's VCO curves and TSPC waveform) | [paper/paper.pdf](paper/paper.pdf), as [paper/README.md](paper/README.md) says |

## Not about the design

`../WORKSPACE.md` (the host machine's note about the workspace), `.hive/`,
`.dispatch/` (agent notes) and each workspace's `state.json` and
`state_snapshots/` (chip-flow's bookkeeping).
