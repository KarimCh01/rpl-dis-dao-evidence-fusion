# Proposal checklist: what was promised and where it is

Each item from the research proposal (submitted 2026-10-08) and from the
proposal's final revision, with its status and the file or paper section that
shows it.

## Objectives

| Objective | Status | Evidence |
|---|---|---|
| O1 Reproduce DIS-FDM | Done; overhead trends reproduced, delivery losses not (always-on MAC) | Paper Sec. VII-A; `output/results/reproduction_vs_paper.csv`; `output/hypotheses/h1_reproduction_checks.csv` |
| O2 Combined DIS + DAO attack from the same node | Done | `firmware/attack.c`; paper Sec. IV-A, VII-B |
| O3 Self-calibrated DAO evidence and DIS thresholds | Done, with one change: the per-node discount of the DIS and parent-change belief masses (proposal Eq. 8) was not implemented. The DIS threshold is calibrated on each node and the parent-change thresholds are derived from attack-free runs, separately for stationary and moving nodes. The logs show that 98% of mobile false isolations come from counter rules that do not use the belief masses (`output/hypotheses/false_isolation_reasons.csv`) | `firmware/defense.c`; paper Sec. IV-B, IV-C, IX |
| O4 Compare with DIS-FDM, Secure-RPL, RPL-MRC, Li-MSD; cost and robustness | Done at 30 nodes (attack rate, reception loss, CPU cost). Not done from the extended plan: TSCH with Orchestra (only a pilot without defenses, `output/preliminary/tsch/`), intermittent DAO forgers, memory on a mote platform; stated in paper Sec. IX | Paper Sec. VII-C to VII-F; `output/experiments/journal_extension/` |
| O5 Statistics over paired seeds, static and mobile | Done: 10 seeds, Wilcoxon, Holm, rank-biserial | `analysis/aggregate.py`; `output/results/stats_*.csv` |
| O6 On-node Q-learning, math before simulation | Done for the first learner: its analysis was checked before its first run. After those results, two rules were added to the proposed learner (explore only with evidence; release after two calm windows), stated in paper Sec. IV-F; the proposal-exact version is kept as defense 6 | `firmware/rl.c`; `analysis/check_theory.py` (`make theory`: ALL HOLD); paper Sec. IV-F, V |
| O7 Attack Resilience Index and recovery time; 30, 500 and 1000 nodes | ARI and DRT done at 30 nodes; 500 and 1000 nodes not done (see below) | `analysis/metrics.py`; `output/results/resilience.csv`; paper Sec. V-E |

## Items added in the proposal's final revision (2026-10-09)

| Item | Status |
|---|---|
| Intelligence on each node, math first then simulation | Done for the first learner (O6). The DAO-channel analysis was written after the first 1330 runs |
| Our own metric | Done: ARI and DRT (O7) |
| Fourth gap about intelligence | Done: Gap 4, paper Sec. II-E |
| Analysis reproducible from logs with identical results | Done: `make reproduce` (ALL 8 OUTPUT FILES MATCH) and `make reproduce-paper` (COMPLETE); see `docs/REGENERATE_FROM_LOGS.md` |
| Research questions that are not yes/no | Done: RQ1 to RQ5, paper Sec. I |
| 500 to 1000 nodes | Not done. Attack-free pilots at 500 and 1000 nodes did not form stable bidirectional routes in the simulated stack, so the comparison was carried out at 30 nodes. Pilots are in `output/diagnostics/`, analysis in `docs/SCALE_FAILURE_DIAGNOSIS.md`. Stated in paper Sec. IX. |

## Order of the study

| Date (2026) | Step |
|---|---|
| 29 September | Statements of H1 to H3, and of consistency across seeds and mobility (numbered H4 then, H5 now), drafted before the main campaign |
| 29 September to 1 October | First 1330 runs, including 200 with the fixed-rule version of AEF-RPL; results and statistics produced |
| 4 October | Measurements and decision rules of H1 to H3 and of the consistency hypothesis, and the DAO-channel bounds, written |
| 9 October | ARI, DRT, H4 with its rule, and the 500 and 1000 node part of H5 added; learning analysis checked; then first learning runs (defense 6) and, after their results, the final learner (defense 7, runs until 10 October) on the same ten seeds |
| 20 October | 740 runs of the second campaign and the 20 benign mobile runs on fresh seeds |

The rules of H1 to H3 and the static and mobile part of the H5 rule are therefore
not pre-specified.

## Hypotheses (decided with the rules in the final revision of the proposal)

| Hypothesis | Decision | Evidence |
|---|---|---|
| H1 | Partly supported | 4 of 8 effect directions |
| H2 | Partly supported | Downward PDR and ARI vs DIS 6/6; DIO vs DAO 5/6 |
| H3 | Not supported for detection accuracy; resilience improved (RQ3) | TPR higher 0/6, precision higher 0/6, FPR higher 0/6; downward PDR 6/6, ARI 6/6 |
| H4 | Not supported (FPR did not decrease) | FPR lower 0/8; ARI lower 0/6; latency lower 5/6; policy stabilization (greedy-action changes per 10 min) reported in paper Sec. VII-D |
| H5 | Partly supported | Service gain 6/6 conditions, latency gain 5/6; 10 of 12 rate and loss cells; 500 and 1000 nodes not tested |

All counts are in `output/hypotheses/evidence.json`, written by `analysis/test_hypotheses.py`.
