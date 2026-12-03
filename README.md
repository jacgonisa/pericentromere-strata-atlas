# Pericentromere Strata Atlas

Interactive companion to our paper on centromeric and pericentromeric chromatin
strata across Viridiplantae.

**Live:** https://jacgonisa.github.io/pericentromere-strata-atlas/

## What the page shows

- **Species** (click a tip on the time tree, or *Luzula sylvatica* below it):
  - the telomere→centromere profile in the Fig. 2 palette, grouped into genomic
    (gene, transposon, satellite) and epigenomic (CENH3, H3K9me2, mCG) annotation.
    Tracks toggle from the legend, and extra marks are hidden until switched on.
    The shaded band marks where the v2 pericentromere starts on the folded axis
    (median and IQR across chromosome arms);
  - per-chromosome pericentromere calls: v2 interval (blue), centromeric
    satellite arrays (red; none for TE-based cores) and the v1 interval (outline);
  - summary numbers: pericentromere share of the chromosome, wall contrast
    (Cohen's *d*), sizes, and v1–v2 agreement.
- **Compass** (same encoding as Fig. 3b): x = pericentromere breadth (median
  fraction of each chromosome inside the v2 call), y = satellite share of the
  centromere core, point size = wall contrast (Cohen's *d*), colour = clade. The
  quadrant tints split at 0.25 / 0.25 are a visual guide, not a threshold.
  *Luzula* (holocentric) has no single wall and is not placed. Click a point to
  open the species. Deep links: `#Arabidopsis_thaliana`, `#compass`.

## Data and caveats

Pericentromere calls come from the pericentromere mapper by Piotr Wlodzimierz
(v2; v1 kept for comparison). The code is not public yet. The inputs are
approximations:
- where an assembly has no classified TE annotation, the soft-masked fraction
  minus tandem arrays stands in for LTRs;
- gene spans stand in for CDS;
- tandem arrays are from TRASH 2.7.2 (FasTAN for *Triticum aestivum*), and the
  centromeric satellite is each species' dominant monomer band, using arrays
  ≥10 kb (≥1 kb for *Luzula*);
- the satellite lines of the profiles and the core satellite share of the
  compass still use FasTAN arrays.

`data.js` is generated; don't edit it by hand. Rebuild it from the analysis
repository with `python3 scripts/build_atlas.py` (reads `tracks/*.tsv`,
`data/pericentromere_*.tsv` and `config/pericen_species.tsv`), then commit it here.

Static page: `index.html` + `data.js`, with d3 7.9.0 and plotly.js 2.35.2 from
jsDelivr. The `figs/` SVGs belong to the earlier static version and are no
longer used by the page.
