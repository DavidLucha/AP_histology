# Brief: AP_histology fork (DavidLucha, branch clean_tiffs)

Last updated 14 Dec 2026. Keep under ~8 KB. How the probe-reconstruction workflow fits together
is in NP-Analysis `probe_recon/BRIEF.md`; this brief covers only what this fork changes.

## What this fork is

A fork of `petersaj/AP_histology` (v2), used to register slide-scanned sections to the Allen CCF
and trace Neuropixels probe tracks. The traced tracks go to the UniversalProbeFinder fork
(`DavidLucha/UniversalProbeFinder`, branch `APv2_loader`) and from there to unit CCF positions in
NP-Analysis. `master` follows upstream; all changes are on `clean_tiffs`.

## Where things live

| What | Where |
|---|---|
| Branches | `master` == upstream (last synced 11 Sep 2026); `clean_tiffs` = the fork (6 commits, upstream merged in) |
| TIFF fixer | `custom_functions/clean_tiffs.m`, called by `AP_histology.m` on load (the one upstream file changed, +3 lines) |
| Figure export | `custom_functions/+dlh/` (image + vector SVG of CCF boundaries and annotations); launch with `dlh.histology` or `dlh.attach`; test with `dlh.selftest` |
| Path setup | `addpath(.../custom_functions); dlh.setup_path` |
| Old-MATLAB shim | `custom_functions/compat/hex2rgb.m` (only used before R2024a) |
| Upstream fix | `gui_functions/+ap_histology/choose_histology_atlas.m`: `'Indeterminate'` (capital I) in `uiprogressdlg` |
| Full notes | `custom_functions/README.md` |
| Mac clone | `~/Code/AP_histology` on `clean_tiffs` |

Input: one OME-TIFF per section from NP-Analysis's `czi_to_aphist.py`
(`<mouse>_<NNN>_<czi>_<A1..B3>.ome.tif`, exactly one page per channel, 2.5 um/px) in
`~/Data/probe_recon/<mouse>/histology/ap_histology_tiffs/`. Output: `AP_histology_processing.mat`.

## Current state (14 Dec 2026)

- `clean_tiffs` is committed and pushed (last: 16 Nov, `bac0d28`).
- All histology is done: tracks for all 8 mice are final (David, 14 Dec).
- Pushes from cloud Claude sessions to this fork are refused (the Claude GitHub App is not installed on it); commit from the Mac.

## Decisions in force

- Customisations stay additive in `custom_functions/` so pulling upstream never conflicts; the only upstream files touched are `AP_histology.m` (calls `clean_tiffs`) and the `'Indeterminate'` fix.
- Probe annotations are labelled `Probe N`, with N = the recording number (rec1 = Probe 1). (David)
- The upstream "Export -> IBL probe coordinates" is not used (UPF cannot read it; it also looks like it swaps the AP and ML bregma offsets).

## Gotchas

- Do not `genpath` the whole repo: it puts `compat/hex2rgb.m` on the path and shadows the R2024a+ built-in. Use `dlh.setup_path`.
- Remove NP-Analysis `matlab_functions/` from the MATLAB path: its old `clean_tiffs.m` shadows this one.
- AP_histology v2 loads every `*.tif*` in one folder in natural-sort order, treats every page as a channel, holds all slices in RAM, takes colour limits from the global min/max and never reads the pixel size: the CZI export is shaped for that.
- `AP_histology_processing.mat` refers to one slice set: re-exporting the TIFFs invalidates it.
- Sections of different widths are just wider ZEN tile regions at the same um/px; "Rotate + center" equalises the canvas.
- `AP_histology.asv` (a MATLAB autosave) is committed on `clean_tiffs` by mistake.

## Open / next

- Delete `AP_histology.asv` from the branch.
- Offer the `'Indeterminate'` fix (and the IBL export axis question) upstream.

## Deeper docs

`custom_functions/README.md`; NP-Analysis `probe_recon/BRIEF.md`; upstream wiki in `wiki/`.
