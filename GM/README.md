# Glasgow Express - Mako: tests for development/COLREG.kif

42 inference tests (34 expect yes, 8 expect no) that apply `development/COLREG.kif` to the collision of the container ship *Glasgow Express* and the fishing vessel *Mako*, 12 August 2017, about 15 NM south of Cape Woolamai (ATSB investigation MO-2017-007). They are for the CS4340 course project and are **not** part of the repository: they follow the conventions of `tests/COLREG` (facts, chains of STEP and LINK tests, lemmas), and its README applies to them.

Constants: `GlasgowExpress` is own vessel, `Mako` the target vessel, `TimeNow` is 2234 AEST, 12 minutes before the collision. Page numbers are the printed page numbers of the ATSB report.

## The question

The bridge team of Glasgow Express believed they were overtaking Mako. The investigation found a crossing situation. Each test asks what COLREG.kif concludes from one set of premises, so that a disputed premise can be changed while the rest is held fixed.

## The facts

Every test has all of these. The facts of the two versions differ in one premise, Mako's course; cpa and cpat are recomputed from it.

| Fact | Value | Source |
|---|---|---|
| Glasgow Express course, speed | 299, 12 kn | ATSB p. 7 |
| Mako speed | 6 kn | ATSB p. 7 |
| Relative bearing of Mako | 28 (2.5 points to starboard), unchanged for 25+ min | ATSB p. 3, p. 10 |
| Range at 2234; in sight of each other | 3 NM; clearly visible | ATSB p. 7 |
| Both power-driven, no special status | Mako transiting, not engaged in fishing | ATSB p. 1, p. 11 |
| **Mako course, version A** | **295** | ASSUMPTION: "similar course" (ATSB p. 3, p. 9), no number given |
| **Mako course, version B** | **210** | ATSB p. 7 |
| cpa, cpat (computed) | A: 1.22 NM, 27.3 min. B: 0.06 NM, 13.5 min | from the facts above; A agrees with the crew's estimate "more than 1 NM" (p. 3); B: collision at 2246 (p. 7) |
| cpaThresh, cpaTThresh | 2.0 NM, 20 min | ASSUMPTION: the report gives none (2.0 as in tests/COLREG, 20 as in Timberlake's TFF) |
| Record | no overtaking duty at the instant before, either direction | ASSUMPTION: courses steady for 2+ hours (p. 7); a real ship has no state memory |
| canAvoidCrossingAhead (Glasgow Express) | asserted, own assessment | ASSUMPTION: open water, 15 NM offshore (p. 7) |
| Mako's Rule 17 assessments | no give-way failure apparent to her; collision still avoidable by Glasgow Express alone (attributed) | MODEL ASSUMPTION. The report says her deckhand had not seen the ship (p. 3); that does not show either assessment |

## The chains and variants

| Chain | Changes from B | Tests |
|---|---|---|
| A | Mako course 295 (the bridge team's belief) | 3 steps, 8 links |
| B | none (the investigation's facts) | 5 steps, 9 links |
| T10 | cpaTThresh 10 min instead of 20 | 1 step, 2 links |
| HA, HB | record: `historyUnavailable` both ways, on A and on B | 4 steps, 5 links |
| F | Mako `VesselEngagedInFishing` instead of `NoSpecialStatus` | 3 steps, 2 links |

## How to run them

Copy this folder to `tests/GM` of a SUMO clone, put `COLREG.kif` in `development/`, and use the commands of `tests/COLREG/README.md` with `tests/GM` in place of `tests/COLREG`.

## What was run, and with what

SUMO at commit 922a869, sigma-rs 2.3.1 (ea4c0be, built with features `ask,parallel`, subprocess backend), Vampire 5.0.1, Linux x86-64, 1 December 2026. Each command was run once on the whole folder; the portfolio was also run once before on the first version of the files (only comments and two time limits have changed since).

| Run | Passed | Not passed |
|---|---|---|
| default strategy (command 2 of tests/COLREG) | 39 / 42 | `A_STEP1`, `HA_STEP1` (stern aspect, 300 s), `B_STEP4` (not reciprocal, 60 s) |
| `--vampire-portfolio` (command 1) | 41 / 42 | `A_LINK1` (60 s; also in the earlier run) |

Every test passes with one of the two. Like `COLREG_S1_1_STEP4`, `B_STEP4` needs the portfolio; the two stern-aspect steps need the portfolio and 300 seconds. `A_LINK1` is the opposite case: the default strategy proves it in 7 seconds and the portfolio does not, so a single command does not pass the whole folder. The file heads say which setting each of these needs.

The printed proofs were checked by program for the facts of the scenario that they use (`gm_results.json`). The two decisive steps use the disputed premise: `A_STEP1` uses `(courseOverGround Mako 295 ...)`, `B_STEP3` uses `(courseOverGround Mako 210 ...)`. The check reads one-line facts only; negated facts such as the record are not listed by it. The proofs were not read one by one.

## Results

| Query | A belief | B evidence | T10 | H (no record) | F (fishing) |
|---|---|---|---|---|---|
| risk of collision | no (proved not) | yes | no (proved not) | yes (B) | yes |
| Mako shows | her stern | her port side | | (as A / B) | |
| overtakingSituation GE Mako | yes | not (proved) | | yes (A) | |
| overtakingDuty GE Mako | yes | not (proved) | | no proof (A): only `presumedOvertakingDuty` | |
| crossingSituation GE Mako | not (proved) | yes | not (proved) | no proof (B) | not (proved) |
| giveWayVessel GE Mako | yes, Rule 13 | yes, Rule 15 | no proof | no proof (A) | yes, Rule 18(a) |
| standOnVessel Mako GE | yes | yes | | | |
| Mako: MaintainCourseAndSpeed | yes | yes | | | |
| GE: PassAtASafeDistance | yes | no proof | | | |
| GE: CrossAhead prohibited | no proof | yes | | | no proof |

"no proof" is a negative control: no proof in 60 seconds, which does not show that the query is false. An empty cell: the query was not asked in that chain or variant. "not (proved)" and "no (proved not)": the negation was proved.

## What the results say

1. **Glasgow Express is the give-way vessel in A, B and F, on three different grounds**: as an overtaking vessel (Rule 13), as the vessel with the other on her starboard side (Rule 15), and as a power-driven vessel towards a vessel engaged in fishing (Rule 18(a)). The report says the same for A and B (p. 9-10). What changes with the disputed premise is the ground and what follows from it: in A her next action is to pass at a safe distance; in B she shall not cross ahead of Mako. In F the prohibition of crossing ahead was queried and no proof was found in 60 seconds (`GM_F_LINK2`); passing at a safe distance was not queried in F.
2. **The disputed premise is Mako's course, through her aspect.** With the same bearing and range, 295 puts Glasgow Express in Mako's sternlight sector and 210 in her red sidelight sector. This is what the bridge team misread: they took a light to be a sternlight (p. 9).
3. **Lowering the time threshold changes the model's risk classification.** With a 10-minute CPA-time threshold the model proves that there is no risk of collision at 2234 (`GM_T10_STEP1`). With the lower threshold, the prover found no proof of a give-way duty in 60 seconds (`GM_T10_LINK2`); this does not show that there is no such duty. Two times are to be kept apart: the collision came 12 minutes later (ATSB p. 7); 13.5 minutes is the time to CPA computed from the rounded inputs. Both are above 10 minutes, so the result does not depend on which is used.
4. **Without a record the model does not decide.** With encounter history unavailable, the model derives a presumed overtaking duty in A (`GM_HA_LINK2`). The prover found no proof of a confirmed overtaking duty or of a give-way duty within 60 seconds (`GM_HA_LINK3`, `GM_HA_LINK4`), and in B no proof of the crossing situation (`GM_HB_LINK1`). The crossing rule needs the proved absence of an overtaking duty, which the record supplies; this explains why no proof is expected, but the tests show only that none was found. A real ship has no state memory; the conclusions of A and B rest on a record that is an assumption here.

## Status of the evidence

- The logs in `logs/` were made with the files in `tests_as_logged/`, except that the head of `GM_A_LINK1` there carries the note on the strategy, added after the runs. The files of this folder differ from those only in comment lines (`;;`). `check_logic.sh` shows this: it compares every test with the comment lines removed and prints one line per test.

- The pass counts (default 39/42, portfolio 41/42) are those of the two logged runs in `logs/`, each made once on one machine. No independent rerun has been made.
- The 8 tests with the answer no pass because no proof was found in 60 seconds. That does not show that the query is false, and no countermodel was built.
- A LINK test shows its result from the facts only if every test named under its lemmas is proved, and every test that those name.
- Facts marked ASSUMPTION or MODEL ASSUMPTION in the test files are not findings of the report: Mako's believed course (295), the thresholds, the record, `canAvoidCrossingAhead`, and Mako's Rule 17 assessments.

## What these tests do not cover

- One instant, 2234. Nothing about 2200 or 2222, or about Mako's own view of the encounter.
- `giveWayActionDue` is not given, so the Rule 16 duty of a maneuver to avoid collision (`ManeuverToAvoidCollision`) is not derived for Glasgow Express at 2234; when her action was due is an assessment the file leaves to the mariner. Other next actions are derived without it: `PassAtASafeDistance` in A, from `overtakingDuty` (`GM_A_LINK5`), and the prohibition of `CrossAhead` in B (`GM_B_LINK8`).
- cpa and cpat are computed from "about" values; the report's 12 minutes to collision differs from the computed 13.5 minutes to CPA.
- One KB scope (Full SUMO + COLREG.kif), one translator/prover pairing.
