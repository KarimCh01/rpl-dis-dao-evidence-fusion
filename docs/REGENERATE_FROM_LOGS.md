# Regenerate every result from the stored logs

Every number, statistical test, table and figure in `manuscript_full.pdf` can be
rebuilt from the raw simulation logs stored in this folder. No simulator, Docker
or network connection is needed after the Python packages are installed.
What the proposal promised and where each item is delivered:
[`PROPOSAL_CHECKLIST.md`](PROPOSAL_CHECKLIST.md).

## 1. Setup (once)

Get the `twin-attack-rpl/` folder, from the zip package

```bash
unzip AEF-RPL_reproduction.zip
cd twin-attack-rpl
```

or from the repository

```bash
git clone https://github.com/KarimCh01/rpl-dis-dao-evidence-fusion.git twin-attack-rpl
cd twin-attack-rpl
```

Both give the same content. Then, with Python 3.12 and GNU Make:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

The steps were tested on Ubuntu 24.04. On a fresh Ubuntu, first run
`sudo apt install python3-venv make unzip`. On Windows, use an Ubuntu terminal
(WSL). About 2.5 GB of free disk space is needed, and an internet connection
for the `pip install` step only.

The folder must be complete, including `output/`. The logs are in
`output/runs/*/COOJA.testlog.gz` (main campaign) and
`output/experiments/journal_extension/` (second campaign).

## 2. Check the main campaign (about 5 minutes)

```bash
make reproduce
```

This checks all 1960 raw logs against `output/MANIFEST.sha256`, reparses each
one into `output/repro/`, rebuilds the result tables, the Wilcoxon tests and the
Attack Resilience Index, and compares each rebuilt file byte for byte with the
published one in `output/results/`. Expected last line:

```
ALL 8 OUTPUT FILES MATCH
```

Changing a single byte of any log makes this check fail and names the log.

## 3. Regenerate the whole paper (about 10 minutes)

```bash
make reproduce-paper
```

This runs step 2, reparses the 740 logs of the second campaign and the 20 fresh
benign runs, decides hypotheses H1 to H5 with the decision rules stated in the
proposal (`analysis/test_hypotheses.py`), counts which rule isolated each honest
node (`analysis/false_isolation_reasons.py`), and
rebuilds every table and figure used by the paper in `full_paper/generated/`.
Expected last line:

```
COMPLETE: stored-log analysis and paper figures/tables regenerated. No simulations executed.
```

The 20 benign logs are checked against
`output/preliminary/learning_fp_extension/MANIFEST.sha256` before they are
parsed, in the same way as the main campaign. The second campaign keeps the
hashes of its 740 logs, plans, provenance record and analysis tables in
`output/experiments/journal_extension/MANIFEST.sha256`. To check them, run from
the `twin-attack-rpl/` folder:

```bash
sha256sum -c --quiet output/experiments/journal_extension/MANIFEST.sha256
```

It prints nothing when every file matches, and names each file that differs.

The command writes one log per step and a `report.json` with the exit code and
duration of each step into `output/paper_reproduction/`. These files are
produced locally on each run (they contain local paths and timings) and are
not tracked in the repository; `report.json` ends with `"complete": true`.
Then rebuild the PDF:

```bash
TEXINPUTS=tex: pdflatex manuscript_full.tex
TEXINPUTS=tex: pdflatex manuscript_full.tex
```

## 4. Check the mathematical analysis

```bash
make theory
```

Expected last line: `ALL HOLD`. It checks the detection-delay interval, the
false-alarm bound, the learned policy threshold and the Q-value bound of
Section V, without simulation.

## Where each paper result comes from

| Paper item | File |
|---|---|
| Table IV (seven-attacker comparison) | `full_paper/generated/main_table.tex` from `output/results/all_runs.csv` |
| Table V (tests in all six conditions) | `full_paper/generated/primary_tests_table.tex` |
| Table VII (hypothesis decisions) | `full_paper/generated/hypothesis_table.tex`; evidence in `output/hypotheses/evidence.json` |
| Wilcoxon and Holm results | `output/results/stats_rq2_combined_vs_single.csv`, `output/results/stats_rq3_rq4_proposed_vs_baselines.csv`, `output/hypotheses/ari_tests.csv` |
| ARI and recovery time per run | `output/results/resilience.csv` |
| Fresh-seed replication, ablations, rate and reception loss | `output/experiments/journal_extension/analysis/summary.csv`, `paired_comparisons.csv` |
| Benign learning comparison | `output/preliminary/learning_fp_extension_summary.csv` |
| Policy stabilization (greedy-action changes per 10 minutes) | `output/hypotheses/evidence.json`, key `H4.policy_changes_last_10min` |
| Rule that isolated each honest node (Sec. VII-D) | `output/hypotheses/false_isolation_reasons.csv` |

## Notes

* Numerical outputs match exactly: after `make reproduce-paper`, every table
  and data file is byte for byte equal to the stored one. Each regenerated PDF
  figure carries a new creation date, so those files differ from the stored
  ones in a few bytes; the drawings and their numbers do not. Figure files can
  also differ between Matplotlib or LaTeX versions.
* The stored CPU-time values are measurements from the original host; they are
  reparsed, not re-measured.
* Rerunning the simulations themselves takes about 235 run-hours and needs
  Docker and the pinned Contiki-NG tree; see `docs/REPRODUCE.md`. It is not
  needed to check the paper.
