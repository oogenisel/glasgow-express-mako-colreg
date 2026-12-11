# Glasgow Express – Mako: a COLREG.kif case study

Supplementary material for the paper:

> Jonathan Goohs, Onur Orkut Genisel, and Benjamin Schwierking. *The Open World Model as a Commons: What a Collision Reconstruction Shows About Challenging a Decision.* CS4340 Trustworthy and Responsible AI, Naval Postgraduate School, December 2026.

The repository holds the case files, proof records and outcomes of 42 theorem-prover tests. The tests reconstruct one moment of the 2017 collision between the container ship *Glasgow Express* and the fishing vessel *Mako*, investigated by the Australian Transport Safety Bureau (ATSB): [Marine Investigation 333-MO-2017-007](https://www.atsb.gov.au/investigations/333-mo-2017-007).

## Contents

| Path | What it holds |
|---|---|
| `GM/` | The 42 test files (`.kif.tq`), one query each. Every file lists the scenario facts, cites the ATSB page for each fact, marks each assumption, and states the query and the expected answer. `GM/README.md` describes the facts in detail and the development runs. |
| `proofs/` | Records of the runs (PDF). Each file name begins with the identifier of its test. Files ending in `_TPTP` are SystemOnTPTP runs; the others are SigmaKEE runs. |
| `results.csv` | The outcome of all 42 tests. |

## The case

The tests model the encounter at 22:34 local time on 12 August 2017, 12 minutes before the collision. Glasgow Express was on a course of 299° at about 12 knots. Mako was 3 nautical miles away, 2.5 points (28°) on the starboard bow, at about 6 knots (ATSB pp. 3, 7). The ATSB documents two accounts of the encounter:

| Chain | Account | Mako's course | Computed closest approach |
|---|---|---|---|
| A | The bridge team's belief: Mako on a similar course, being overtaken | 295° (an assumption: the report gives no number) | 1.22 NM in 27.3 minutes |
| B | The investigation's reconstruction: a crossing | about 210° (ATSB p. 7) | 0.06 NM in 13.5 minutes |

The base thresholds are 2 NM for the closest distance and 20 minutes for the time to closest approach. The variants change one input each:

| Variant | Change |
|---|---|
| T10 | Chain B with a 10-minute time threshold |
| HA, HB | Chains A and B with no record of the previous instant (history unavailable) |
| F | Chain B with Mako taken to be engaged in fishing. This is hypothetical: the ATSB found that Mako was transiting and not fishing (pp. 1, 11). |

## Test names

`GM_<chain>_<STEP|LINK><n>_<query>`

- **STEP** tests are proved from the scenario facts alone.
- **LINK** tests also use the results of earlier tests as lemmas. Each file names the test that proved each lemma, and a LINK result counts only if those tests are proved.
- Names with `no_` are **negative controls**. They are expected to give no proof in the time of the test. A timeout does not show that the query is false.

## Results

All 34 positive tests were proved, and none of the 8 negative controls gave a proof.

- 32 positive tests were proved with Vampire through SigmaKEE.
- `GM_B_STEP4` and `GM_HA_STEP1` gave no proof in SigmaKEE. They were proved with Vampire's portfolio mode on SystemOnTPTP, using the prover input that SigmaKEE generated.
- The 8 controls gave no proof in SigmaKEE and timed out on SystemOnTPTP (60-second CPU limit).
- `GM_A_STEP3` and `GM_HA_LINK2` were also run on SystemOnTPTP. Both runs found a proof.

The results used in the paper:

| Result | Test |
|---|---|
| Glasgow Express gives way in the overtaking account (Rule 13) | `GM_A_LINK3` |
| Glasgow Express gives way in the crossing reconstruction (Rule 15) | `GM_B_LINK4` |
| Glasgow Express gives way if Mako is fishing (Rule 18(a)) | `GM_F_LINK1` |
| Collision risk with the 20-minute threshold | `GM_B_STEP1` |
| No collision risk with the 10-minute threshold | `GM_T10_STEP1` |
| No collision risk in the bridge team's picture | `GM_A_STEP3` |
| Glasgow Express shall avoid crossing ahead of Mako (crossing only) | `GM_B_LINK8` |

## Rules

The rules are in `development/COLREG.kif` in the SUMO repository ([ontologyportal/sumo](https://github.com/ontologyportal/sumo)). They were added by [pull request #781](https://github.com/ontologyportal/sumo/pull/781), merged on 1 December 2026 (merge commit `7206776be0c3a2d761afe16e71f890c824f49873`). The test files load them with `(file COLREG.kif)` on top of SUMO.

## Rerunning the tests

The simplest way is SigmaKEE at [sigmakee.dev](https://sigmakee.dev):

1. Open **Inference Tests** and choose **Import…**.
2. Choose **GitHub** and enter user `oogenisel`, repository `glasgow-express-mako-colreg`, branch `main`.
3. Tick the tests to run and run them with Vampire.

The files can also be run in a local SigmaKEE installation with SUMO and COLREG.kif loaded. Exact replay of the recorded runs needs the same loaded rules and prover settings. sigmakee.dev loads the current SUMO (`ontologyportal/sumo@master`), so a new run may differ from the recorded ones if SUMO or COLREG.kif has changed since.

Some files contain notes about `--vampire-portfolio` and time limits. These notes come from a separate command-line run during development. The outcomes above are from the SigmaKEE and SystemOnTPTP runs recorded in `proofs/`.

## License

Unless noted otherwise, the files in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). SUMO and COLREG.kif are distributed under the license of the SUMO repository. The ATSB report is not included; it is available from the ATSB link above.
