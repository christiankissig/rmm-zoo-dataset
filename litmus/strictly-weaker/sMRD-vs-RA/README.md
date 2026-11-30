# sMRD → RA  (RA is strictly weaker)

**Distinguishing behaviour:** coherence and synchronisation for relaxed accesses
and fences.

sMRD takes RC11's coherence, atomicity and SC axioms unchanged; it departs from
RC11 in its no-thin-air axiom (over semantic dependencies rather than `po`) and in
its elaborations (forwarding and write elision). RA (Lahav & Boker, TOPLAS 2022,
Table 1) is stated over `hb = (po ∪ sw)⁺` with `sw = [W_rel];rf;[R_acq]`.

| | sMRD | RA |
|---|---|---|
| coherence | RC11's: `hb;eco?` irreflexive, over every access | `irreflexive mo;hb`, `irreflexive mo;hb;rf⁻¹` |
| synchronisation | RC11's `sw`, with release sequences and fences | release write to acquire read only |
| no-thin-air | `acyclic(dp ∪ ppo ∪ rf)` | none |

## Containment (argued)

RC11's `sw` contains RA's, so RA's `hb` is contained in RC11's, and RC11's
coherence then gives RA's `irr-hb`, write-coherence and read-coherence. An
sMRD-consistent execution without elaborations is therefore RA-consistent. With
elaborations, a forwarded read becomes a read from the forwarding write and an
elided write goes immediately `mo`-before the write that overwrites it; RA's
axioms accept both because neither elaboration crosses a release. That step is
argued, not proved.

## Strictness (machine-run)

| test | outcome | sMRD (MoRDor) | RC11 (herd7) | RA (herd7, MoRDor) |
|---|---|---|---|---|
| `CoRR+rlx` | `r1=2, r2=1` | forbid | Never 0 6 | Sometimes 1 8 |
| `CoRR2+rlx` | readers disagree | forbid | — | allow (MoRDor) |
| `MP+fences` | `r1=1, r2=0` | forbid | Never 0 3 | Sometimes 1 3 |

A relaxed `rf` adds nothing to RA's `hb` and RA has no fences, so RA's coherence
does not reach these reads. sMRD's coherence is RC11's and covers every access,
and its fences synchronise as RC11's.

```sh
herd7 -model ../../models/ra.cat      CoRR+rlx.litmus     # Sometimes 1 8
herd7 -model ../../models/cpp/rc11.cat CoRR+rlx.litmus    # Never 0 6
herd7 -model ../../models/ra.cat      MP+fences.litmus    # Sometimes 1 3
herd7 -model ../../models/cpp/rc11.cat MP+fences.litmus   # Never 0 3
mordor run --single CoRR+rlx.lit     # forbid [sMRD, RC11], allow [RA, SRA, WRA]: all hold
mordor run --single CoRR2+rlx.lit    # forbid [sMRD, RC11], allow [RA, SRA, WRA]: all hold
mordor run --single MP+fences.lit    # forbid [sMRD, RC11], allow [RA, SRA, WRA]: all hold
```

The `.lit` files are MoRDor's `litmus-tests/rmm-zoo/models/ra-sra-wra/` tests.

RA also allows out-of-thin-air load buffering, which sMRD forbids. Neither tool
here exhibits it: herd7 ties every read to a written value, and MoRDor checks RA
on sMRD's justified executions.

**References:** Ori Lahav and Udi Boker, *What's Decidable about Causally
Consistent Shared Memory?*, TOPLAS 44(2), 2022 (doi:10.1145/3505273); Ori Lahav,
Viktor Vafeiadis, Jeehoon Kang, Chung-Kil Hur, Derek Dreyer, *Repairing Sequential
Consistency in C/C++11*, PLDI 2017 (doi:10.1145/3062341.3062352); Jay Richards,
Daniel Wright, Simon Cooksey, Mark Batty, *Symbolic MRD: Dynamic Memory, Undefined
Behaviour, and Extrinsic Choice*, PACMPL 9 (OOPSLA1), 2025 (doi:10.1145/3721089).
