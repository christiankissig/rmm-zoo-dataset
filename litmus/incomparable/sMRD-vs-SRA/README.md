# sMRD ‖ SRA

Each model allows a behaviour the other forbids.

| test | outcome | sMRD (MoRDor) | SRA (herd7, MoRDor) | RC11 (herd7) |
|---|---|---|---|---|
| `CoRR+rlx` | `r1=2, r2=1` | forbid | Sometimes 1 8 | Never 0 6 |
| `2+2W` / `2+2W+rel+acq.lit` | `r0=r1=1` | allow | Never 0 5 | Sometimes 1 8 |

- **SRA allows, sMRD forbids: `CoRR+rlx`.** As for RA (`../../strictly-weaker/sMRD-vs-RA/`):
  a relaxed `rf` does not synchronise, so SRA's `hb` is `po`; sMRD's coherence is
  RC11's and covers every access.
- **sMRD allows, SRA forbids: 2+2W.** The outcome forces `mo` against `po` on both
  locations and closes a cycle in `hb ∪ mo`, which SRA's strong-write-coherence
  forbids (Lahav et al., POPL 2016; Lahav & Boker Ex. 3.6). sMRD's coherence is
  RC11's, which allows it, as does RA.

```sh
herd7 -model ../../models/sra.cat      CoRR+rlx.litmus   # Sometimes 1 8
herd7 -model ../../models/sra.cat      2+2W.litmus       # Never 0 5
herd7 -model ../../models/cpp/rc11.cat 2+2W.litmus       # Sometimes 1 8
mordor run --single CoRR+rlx.lit         # forbid [sMRD, RC11], allow [RA, SRA, WRA]: all hold
mordor run --single 2+2W+rel+acq.lit     # allow [..., RA, WRA, sMRD], forbid [..., SRA]: all hold
```

The `.lit` files are MoRDor's `litmus-tests/rmm-zoo/models/ra-sra-wra/` tests.

**References:** Ori Lahav, Nick Giannarakis, Viktor Vafeiadis, *Taming
Release-Acquire Consistency*, POPL 2016 (doi:10.1145/2837614.2837643); Ori Lahav
and Udi Boker, *What's Decidable about Causally Consistent Shared Memory?*, TOPLAS
44(2), 2022 (doi:10.1145/3505273); Jay Richards, Daniel Wright, Simon Cooksey,
Mark Batty, *Symbolic MRD*, PACMPL 9 (OOPSLA1), 2025 (doi:10.1145/3721089).
