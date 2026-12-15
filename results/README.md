
# Experimental Results

This directory contains machine-readable numerical
results reported in our EMBC 2026 research paper.

## Available Benchmarks

| File | Description |
|---|---|
| architecture_benchmark.csv | Sequential architecture and baseline comparisons |
| domain_fusion.csv | Cross-domain calibrated posterior fusion results |
| feature_ablation.csv | Acoustic feature ablation experiments |
| deployment.csv | Model footprint and inference latency |

## Evaluation Protocol

The reported experiments use leakage-aware data splits
and held-out test sets.

Cross-domain fusion results are reported as mean and
standard deviation over five random seeds.

## Data Provenance

All numerical results are transcribed from the
associated research manuscript. They do not represent
newly conducted experiments.

## Reproducibility

The full training and deployment implementation,
model checkpoints, and raw recordings are not
distributed through this repository.

## Reference

Jazaeri et al. (2026).
LMU-Based Sequential Learning and Posterior Ensemble
Fusion for Cross-Domain Infant Cry Classification.

https://arxiv.org/abs/2603.02245
