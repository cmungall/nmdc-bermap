# Enrichment snapshot — Microbial Carbon Transformations in Wet Tropical Soils (`nmdc:sty-11-076c9980`)

Recovers the per-microcosm treatment/isotope map that the NMDC ingest did not
carry as structured fields.

**Study:** Microbial Carbon Transformations in Wet Tropical Soils — Great Redox Experiment (GRE)
**PI:** Jennifer Pett-Ridge (LLNL — Microbes Persist SFA)
**NMDC:** `nmdc:sty-11-076c9980`
**GOLD:** `Gs0128850`
**Site:** El Verde Field Station, Luquillo Experimental Forest, Puerto Rico

## Why this snapshot exists

Per `schemas/studies/sty-11-076c9980.qc.md` (audit 2026-06-18), the experimental
design — treatment (static/oscillating), incubation duration, isotope label,
replicate — lives only in the free-text `description` column of the 105 NMDC
biosamples, with the sample-name hex codes (`GRE.SIPMG.052b4f22` …) offering no
direct treatment lookup.

The definitive per-microcosm treatment map is recoverable from the paired
MassIVE metabolomics deposit (`MSV000093271`). Its 425 mzML filenames follow the
convention `..._GRE-MB-<microcosm>_<treatment>-<isotope>-<phase>-<days>-<sub>_<rep>...`,
which resolves microcosm → (treatment, isotope, incubation-day, replicate)
unambiguously for **all 22 NMDC microcosms** (18 SIP + 4 unique bulk-MG barcodes) and
99 more microcosms in the metabolomics-only time-course.

## Files

| File | Rows | What |
|---|---:|---|
| `microcosm_treatment_map.tsv` | 117 | Per-microcosm treatment / isotope / duration / replicate |
| `riley2023_supplementary_table_s3.tsv` | 95 | Riley et al. 2023 Table S3 — 95-sample bulk/SIP grouping (verbatim) |
| `riley2023_supplementary_table_s4.tsv` | 95 | Riley et al. 2023 Table S4 — SAMN / BioProject / SRR for each metagenome |

## Recovery method

1. **Riley et al. 2023 Table S3** (PMC10434106) gives the 95-sample bulk-vs-SIP
   grouping and confirms treatment for the 10 bulk MGs. Fetched via Europe PMC's
   `/supplementaryFiles` REST endpoint (which is unencumbered by the ASM Cloudflare
   wall on `/doi/suppl/…`):

   ```
   https://www.ebi.ac.uk/europepmc/webservices/rest/PMC10434106/supplementaryFiles
   ```

2. **MassIVE MSV000093271** metabolomics deposit — the paired metabolomics
   experiment lists each microcosm's treatment inline in the mzML filename.
   Listed via anonymous FTPS (`ftplib.FTP_TLS`) at
   `ftp://massive-ftp.ucsd.edu/v06/MSV000093271/raw/20190103_KBL_JP_502924_Soil_13CFlux_QE-139_HILIC_USHGX01163/rawdata`.
   Parsed with `GRE-MB-(\d+)_([A-Za-z][A-Za-z0-9]*)-([0-9A-Z]+)-([a-z]+)-(\d+)-(\d+)_(\d+)`.

3. **Cross-validation.** Every NMDC bulk-MG treatment (Riley 2023 Table S3) was
   independently re-derived from the MassIVE filenames — all 8 agree (AN↔statanox,
   OX↔statoxic, HF↔flux4day, LF↔flux8day).

## Cross-referencing NMDC ↔ MassIVE microcosm codes

- NMDC bulk MG names (`GRE.bulkMG.AN108`, `HF170`, …) → microcosm number is the
  trailing integer.
- NMDC SIP names (`GRE.SIPMG.052b4f22`) → microcosm number is the leading three
  digits of the hex code; the `b#f##` suffix encodes the SIP block and density
  fraction (heavier fraction = higher `f##`).
- NMDC `flux4day.12C.…`, `statoxic.12C.…` (companion bulk MGs) → microcosm
  number is the trailing integer.

MassIVE uses `GRE-MB-NNN` (zero-padded) for the same microcosm barcodes.

## Treatment / isotope cell structure (NMDC-included microcosms only)

| Treatment | ¹²C reps | ¹³C reps |
|---|---|---|
| **flux4day** (HF, 4d anoxic / 4d oxic) | 169, 170, 171, 172 | 117, 166, 168 |
| **flux8day** (LF, 4d anoxic / 8d oxic) | 174, 176, 178 | 52, 53 |
| **statanox** (AN, static anoxic) | 108, 109, 111 | 88, 89 |
| **statoxic** (OX, static oxic) | 80, 82, 84 | 65, 66 |
| **pretreat** (T=0) | T000H (NMDC only) | — |

## Regen

```python
# from the parent /tmp/gre workspace layout (see recovery method above)
python scripts/build_microcosm_treatment_map.py \
  --massive MSV000093271 \
  --out db/agentic_ingests/sty-11-076c9980/microcosm_treatment_map.tsv
```

Runs off anonymous FTPS to MassIVE; no auth required. The script is not yet
checked in — the current snapshot was produced ad hoc, recorded here as a
reproducibility record.

## References

- Riley R. et al. (2023). *Terabase-Scale Coassembly of a Tropical Soil Microbiome.*
  Microbiol Spectr. `10.1128/spectrum.00200-23` (PMC10434106).
- Bhattacharyya A. et al. (2018). *Redox Fluctuations Control the Coupled Cycling of
  Iron and Carbon in Tropical Forest Soils.* Environ Sci Technol.
  `10.1021/acs.est.8b03408` — companion 44-day incubation paper defining the
  `statanox` / `statoxic` / `flux4day` / `flux8day` naming.
- Pett-Ridge J. & Firestone M.K. (2005). *Redox fluctuation structures microbial
  communities in a wet tropical soil.* Appl Environ Microbiol.
  `10.1128/AEM.71.11.6998-7007.2005` — seminal 4-day fluctuation design at
  the same site (T-RFLP, no metagenomes).
- Nuccio E. et al. (2022). *HT-SIP: a semi-automated stable isotope probing
  pipeline …* Microbiome. `10.1186/s40168-022-01391-z` — the LLNL density-
  fractionation pipeline used for the SIP samples.
- MISIP data standard: Wanke et al. (2024). GigaScience. `10.1093/gigascience/giae071`
  — Pett-Ridge lab's data standard for reusable SIP metadata (isotope, buoyant
  density, replicate). The recovered map here is compatible.
