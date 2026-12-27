[SAQG](../README.md) · Reproduction

# Verify and rebuild

The seventh edition consists of the [15-page framework paper](../papers/overview/) and [266-page technical paper](../papers/theory/). The release ZIP contains both PDFs, standalone TeX files, a reading guide and checksums. The separate radiation, clock and scattering manuscripts remain available in the repository. All five paper folders are checked by the same tool.

Both papers were rebuilt with TeX Live 2025 and shell escape disabled. All 281 pages were rendered. The delivery checks cover references, bookmarks, embedded fonts and integrity. They do not reproduce the derivations.

## Check the distributed files

From the repository root, using Python 3.9 or later, run

```sh
python tools/papers.py
```

The script checks the ten manuscript files, Lean source and formal guide against [SHA256SUMS](../SHA256SUMS). Use the original bytes of the release or checkout. A checksum identifies a file and says nothing about the soundness of a physical assumption. The checker does not invoke Lean.

## Rebuild one paper

Use a full TeX Live installation with pdfLaTeX, NewPX, titlesec, needspace, Latin Modern, AMS, mathtools, tabularx, etoolbox, mathrsfs, bm, geometry, microtype, booktabs, xcolor, fancyhdr, hyperref and bookmark. Choose one command below, or pass `--build all` for the full checkout, including the two archival papers.

```sh
python tools/papers.py --build overview
python tools/papers.py --build theory
python tools/papers.py --build return
python tools/papers.py --build clock
python tools/papers.py --build scattering
```

The script runs three passes with shell escape disabled and writes the results under `build/<paper>/`. It preserves the PDFs under `papers/`. For an intentional source change, use `--skip-check` together with the selected build. The final `main.log` identifies unresolved references or citations. PDF identifiers and timestamps can vary between builds.

## Check the formal statements

The [Lean guide](../formal/README.md) covers the full project and earlier companion. In the [V6 directory](../formal/v6/), run `python3 verify.py --hashes` for the local distribution, `python3 verify.py --six` for the joint chain, `python3 verify.py --sections-25-31` for the [eight incremental entry points](../formal/v6/checks/SECTIONS-25-31.md), `python3 verify.py --dec22` for [§§2–8, 10–12 and 32–36](../formal/v6/checks/DEC22.md), `python3 verify.py --section-09` for [§9](../formal/v6/checks/SECTION-09.md) or `python3 verify.py` for the complete check. The project has its own [checksum manifest](../formal/v6/SHA256SUMS).

[Review questions](REVIEW.md) · [Provenance](PROVENANCE.md)
