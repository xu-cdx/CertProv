# CertProv experimental data

This repository contains data for *Which File Access Records Are Complete After Audit Loss?*

All paths below are relative to [results/](results/).

| Paper | Data |
| --- | --- |
| Table 1 and Appendix C | `unified/example-0/` (A) and `unified/example-1/` (B). Each contains a SQLite snapshot and its query keys. |
| Tables 3–5 | `outcome/`, `signedcost/`, `signedbudget/`, `hybrid8/`, `unified/` and `review/` |
| Tables 6–7 and Figure 3 | `controlled-main/` contains the ten scheduling rounds, including 160 monitored tasks. |
| Table 8 | `sql-control/`, `hostvar/barrier.csv` and `pool-host/` |
| Table 9 | `hostvar/` and `hook-host/` |
| Table 10 | `controlled/`, `dispersion/`, `continuous/` and `sql-control/` |
| Table 11 | `controlled-main/binding.csv` and `sharedtest/` |

Memory measurements are in `staging-memory.json` and `scopecheck/`. The file `loss-sources.csv` separates ring losses from downstream omissions in the fault and rotation experiments.

In the CSV files, `rep` identifies a repetition within an experiment and `arm` identifies a configuration. Full host traces and application receipts are withheld for privacy.
