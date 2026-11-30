# `em_ir` notes for the analog macro

`em_ir` is recorded as **FAIL** (`recorded/gate-em_ir.json`). Nothing is
waived, and the check and its limits are unchanged. The release gate fails
on this record.

The record of what is still flagged on this layout is
[issue #68](https://github.com/Hive-RSI-Lab/ece298a-pll/issues/68). It has:

- the six places that are worse than `main` by the check, each a named
  exception with a bound on the current it can really carry;
- the worst flag per net, kind and measure against `main`;
- every flagged place, DC wires over the limit first;
- what the run did with `a_19434_n100`, which the extraction does not always
  resolve the same way (hive-chip-flow#614);
- two via edits moved out of the 1 um charge rule, with the flag before;
- the note on that rule (hive-chip-flow#621).

The bounds per corner are in `em_ir-bounds-tran.json` and
`em_ir-bounds-op.json` (mA).

For a follow-up layout: a second via at (0.37, 43.82), and the `vbp_vco`
contact at (15.94, 15.78), bounded at 0.141 to 0.152 mA against the 0.14 mA
limit.

It refers to the analog GDS with sha256 starting `4059427c`. If the layout
changes, the issue no longer describes it.
