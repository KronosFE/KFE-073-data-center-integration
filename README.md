# KFE-073: Data-Center Integration of a D–³He Tandem-Mirror Burner: Four-Nines Uptime Against Plasma Transients, the PUE-Reduction Pathway, and Waste-Heat Reuse for Behind-the-Meter Dispatch

- **Paper:** [10.5281/zenodo.24546891](https://doi.org/10.5281/zenodo.24546891)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A compact D-3He tandem-mirror burner sited next to the load it serves is not merely a reactor but a facility, and a critical facility is held to reliability, efficiency, and heat-management standards that no plasma-physics result answers. This record formalises the facility-integration problem for the Kronos MetroVolt burner (design point about 850 MW net electric at a recirculating fraction 0.76; burner physics Q_E 1.318, plug field 26.49 T, direct-conversion efficiency 0.70 (design basis; 0.49 floor)) integrated with a co-located data center, and resolves three questions with explicit mathematics and a GPU-accelerated Monte-Carlo campaign. Reliability: the fleet-availability model is a repairable k-out-of-M system whose leading unavailability exposes exactly two levers, per-module reliability and redundancy order; a 2500-trial Monte-Carlo model resolves the Tier-IV service level of 99.995 percent, a baseline N+1 fleet of 2000-hour-MTBF modules clears it only 13 percent of the time while higher-reliability modules (about 8000-hour MTBF, 85 percent) or an N+2 configuration (77 percent) meet it, so four-nines availability is engineered, grid-tied, with an honest islanded ceiling near 99.9 percent. Placement: behind-the-meter delivery raises delivered availability by 6.3 points (98.5 against 92.2 percent) and cuts time-to-power from 78 to 30 months by skipping the interconnection queue. Efficiency and heat: a composed lever stack takes facility power usage effectiveness from 1.35 to 1.17, reaching energy-reuse effectiveness about 0.92 at a 25 percent reuse uptake; a double-effect LiBr absorption chiller covers the full 100 MWth facility cooling load on 74 MWth of the roughly 800 MWth reject, cutting electric cooling by 91 percent (16.7 to 1.5 MWe); and direct-liquid capture at 55 C lifted to 75 C at a heat-pump coefficient 8.7 delivers a useful-heat reuse factor near unity. The burner integrates as a facility that meets its service standards, at competitive efficiency, and that exports rather than dumps its heat. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`data-center-integration-of-a-d-3he-tandem-mirror-burner-four.pdf`](data-center-integration-of-a-d-3he-tandem-mirror-burner-four.pdf) | The paper, print-clean PDF |
| [`data-center-integration-of-a-d-3he-tandem-mirror-burner-four.html`](data-center-integration-of-a-d-3he-tandem-mirror-burner-four.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-073%20%E2%80%94%20data-center-integration-of-a-d-he-tandem-mirror-burner-/data-center-integration-of-a-d-3he-tandem-mirror-burner-four.html)) |
| [`KFE-073_package/`](KFE-073_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-073_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-073_LICENSE-DATA`](KFE-073_package/KFE-073_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-073_package
sh KFE-073_verify.sh       # check every file against its SHA-256 checksum
sh KFE-073_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-073_REPRODUCE.md`](KFE-073_package/KFE-073_REPRODUCE.md).
Provenance and validation: [`KFE-073_PROVENANCE.md`](KFE-073_package/KFE-073_PROVENANCE.md).
Field definitions: [`KFE-073_DATA_DICTIONARY.md`](KFE-073_package/KFE-073_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Data-Center Integration of a D–³He Tandem-Mirror Burner: Four-Nines Uptime Against Plasma Transients, the PUE-Reduction Pathway, and Waste-Heat Reuse for Behind-the-Meter Dispatch*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546891

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
