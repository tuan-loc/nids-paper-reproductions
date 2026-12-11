# NIDS paper reproductions

Reading notes and reproduction attempts for recent research papers on **network intrusion detection (NIDS)**. Every paper has its own repository with a structured analysis, a reproduction notebook and the results of running it. This repository is the index: it lists the papers and links to each repository.

The papers are read for a research project on **trustworthy, open-world NIDS**: representations that stay stable across networks and datasets, calibrated detection of unknown (zero-day) attacks, and continual learning under drift.

## Papers

| Paper | DOI | In short | Repository | Status |
|---|---|---|---|---|
| **Enhancing network security using knowledge graphs and large language models for explainable threat detection** (KLAGE)<br>Belcastro et al., *Future Generation Computer Systems*, 2026 | [10.1016/j.future.2025.108160](https://doi.org/10.1016/j.future.2025.108160) | Turns flow logs into knowledge graphs, classifies them with Graph-BERT, explains each decision with LIME and has GPT-4o write a threat report for an analyst. | [klage-reproduction-rt-iot2022](https://github.com/tuan-loc/klage-reproduction-rt-iot2022) | Not reproduced. Classification only, one seed, on CPU. |
| **SNI-CIDS: Collaborative intrusion detection using modified ensemble stacking deep neural networks for new network integration in heterogeneous networks**<br>Wardana et al., *Future Generation Computer Systems*, 2026 | [10.1016/j.future.2025.108252](https://doi.org/10.1016/j.future.2025.108252) | Trains one small DNN per network, stacks them under a meta-model and retrains the meta-model on a few labelled flows of a newly joined network. It reports 89.23 % accuracy for the new-network case. | [sni-cids-reproduction-nf-v2](https://github.com/tuan-loc/sni-cids-reproduction-nf-v2) | Not reproduced. One seed, on CPU; the held-out network overlaps the others. |
| **Enhancing intrusion detection generalization via diversity-driven multi-view ensemble learning in industrial systems** (DIME-IDS)<br>Espindola et al., *Future Generation Computer Systems*, 2026 | [10.1016/j.future.2026.108458](https://doi.org/10.1016/j.future.2026.108458) | Detects attacks in a SCADA testbed with four XGBoost classifiers, one per view of the traffic (Linux network, Linux host, Windows user and system activity), whose feature subsets NSGA-II chooses for accuracy and disagreement. It reports 86 % accuracy and a 6.51 % miss rate on four unseen attack behaviours. | [dime-ids-reproduction-scada](https://github.com/tuan-loc/dime-ids-reproduction-scada) | Partly reproduced. Baselines match, the ensemble gain does not; one seed, on CPU. |
| **Enhancing cybersecurity in Agriculture 4.0: A high-performance hybrid deep learning-based framework for DDoS attack detection** (Hybrid AE + HDBSCAN)<br>Kaliyaperumal et al., *Computers and Electrical Engineering*, 2025 | [10.1016/j.compeleceng.2025.110431](https://doi.org/10.1016/j.compeleceng.2025.110431) | Detects DDoS attacks in the traffic of an Agriculture 4.0 network with a basic autoencoder that compresses 85 flow features to 18, a deep autoencoder trained on benign flows only and HDBSCAN, which groups the flagged flows into attack types. It reports 99.06 % binary accuracy and 98.88 % multiclass accuracy on CIC-DDoS2019. | [hybrid-ae-hdbscan-reproduction-cic-ddos2019](https://github.com/tuan-loc/hybrid-ae-hdbscan-reproduction-cic-ddos2019) | Not reproduced. Recall 58.9 % against 99.1 %; one seed, on CPU, on a smaller copy of the data. |

More papers are added here as their repositories are published.

## What each paper repository contains

| Folder or file | Content |
|---|---|
| `README.md` | Short introduction, the video walkthrough and the main results |
| `docs/` | Twelve analysis notes: summary, motivation and novelty, related work, dataset and protocol, model and baselines, ablation, metrics and statistics, continual learning and drift, threat model, reproducibility and deployment, limitations and gaps, extension |
| `notebooks/` | The reproduction notebook (`source/`) and the executed copy with its outputs (`executed/`) |
| `outputs/`, `figures/` | Run configuration, comparison against the paper's numbers, tables and plots |
| `assets/` | Images used by the README |

## Status labels

| Label | Meaning |
|---|---|
| Analysed | The paper was read and the analysis notes are published in its repository |
| Reproduced | The reproduction notebook reached the paper's headline result |
| Partly reproduced | Some results were reached, others were not |
| Not reproduced | The notebook did not reach the headline result in the setting described in the repository |
| Not run | There is no reproduction notebook yet |

## Disclaimer

These are independent, unofficial reproduction attempts, not affiliated with the authors of the papers. "Not reproduced" means the reported numbers were not reached with the public information and the setup described in the repository (hardware, seeds and scope are stated there). It is not a claim that a paper is wrong.
