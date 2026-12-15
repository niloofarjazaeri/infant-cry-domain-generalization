
# Cross-Domain Infant Cry Classification

### Efficient Sequential Learning and Calibrated Posterior Fusion for Healthcare AI

[![arXiv](https://img.shields.io/badge/arXiv-2603.02245-B31B1B?style=flat-square)](https://arxiv.org/abs/2603.02245)
![Conference](https://img.shields.io/badge/IEEE-EMBC_2026-00629B?style=flat-square)
![Research](https://img.shields.io/badge/Research-Healthcare_AI-00897B?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Domain Generalization](https://img.shields.io/badge/Domain-Generalization-6A1B9A?style=flat-square)
![Status](https://img.shields.io/badge/Status-Publication_Companion-455A64?style=flat-square)

## Overview

Developing reliable infant cry classification systems remains challenging due to heterogeneous recording environments, limited annotated data, class imbalance, subjective annotations, and distribution shifts across datasets.

This research investigates efficient sequential learning and uncertainty-aware posterior fusion to improve cross-domain infant cry classification.

The proposed framework integrates complementary acoustic representations, convolutional feature learning, Legendre Memory Units (LMUs), and calibrated posterior ensemble fusion.

Our objective is to develop computationally efficient and generalizable acoustic intelligence for non-invasive infant monitoring while investigating the challenges of trustworthy machine learning under distribution shifts.

## Publication

**LMU-Based Sequential Learning and Posterior Ensemble Fusion for Cross-Domain Infant Cry Classification**

Niloofar Jazaeri, Hilmi R. Dajani, Marco Janeczek, and Martin Bouchard.

IEEE Engineering in Medicine and Biology Conference (EMBC), 2026 — Oral Presentation.

- [Research Paper](https://arxiv.org/abs/2603.02245)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2603.02245)
- [Citation Metadata](CITATION.cff)

## Key Research Highlights

| Research Outcome | Reported Result |
|---|---:|
| CNN-LMU macro-F1 on Baby2020 | **76%** |
| CNN-LMU macro-F1 on Baby_Crying | **85%** |
| Average macro-F1 across both test domains using calibrated fusion | **64%** |
| Improvement over joint training | **+7 percentage points** |
| Improvement over uncalibrated posterior averaging | **+3 percentage points** |
| Classifier model size | **Approximately 5 MB** |
| Classification latency per 10-second recording on AWS CPU | **Approximately 3 seconds** |

Results are reported in Tables III–VI and the application inference section of the associated research publication.

## Table of Contents

- [Research Contributions](#research-contributions)
- [Proposed Architecture](#proposed-architecture)
- [Methodology](#methodology)
- [Datasets and Data Availability](#datasets-and-data-availability)
- [Experimental Evaluation](#experimental-evaluation)
- [Computational Efficiency and Deployment](#computational-efficiency-and-deployment)
- [Research Documentation](#research-documentation)
- [Limitations](#limitations)
- [Future Research Directions](#future-research-directions)
- [Code Availability and Reproducibility](#code-availability-and-reproducibility)
- [Citation](#citation)

## Research Contributions

The main original contribution of this work is a calibrated posterior fusion framework for cross-domain infant cry classification.

The framework investigates:

- Multi-branch convolutional acoustic representation learning.
- Integration of MFCC, STFT, fundamental-frequency, pitch-confidence, and waveform-energy representations.
- Efficient temporal modelling using Legendre Memory Units.
- Temperature-calibrated posterior ensemble fusion.
- Entropy-gated weighting of domain-specific predictions.
- Fusion across partially overlapping label spaces.
- Leakage-aware cross-domain evaluation.
- Computational efficiency for deployment-oriented biomedical acoustic applications.

The proposed posterior fusion strategy preserves domain-specific predictive expertise without requiring naive merging of heterogeneous datasets.

## Proposed Architecture

<p align="center">
  <img src="assets/architecture.png"
       alt="LMU-based infant cry classification and calibrated posterior ensemble fusion framework"
       width="900">
</p>

<p align="center">
  <em>Figure 1. Overview of the proposed acoustic representation learning, LMU-based sequential modelling, and calibrated posterior ensemble framework.</em>
</p>

The architecture integrates three principal components:

1. Acoustic feature extraction and convolutional representation learning.
2. Efficient temporal modelling through an LMU-based sequential backbone.
3. Cross-domain prediction through calibrated posterior ensemble fusion.

For the complete architectural formulation, see the [research paper](https://arxiv.org/abs/2603.02245).

## Methodology

### 1. Acoustic Representation Learning

Complementary acoustic representations capture different spectral, temporal, prosodic, and amplitude characteristics of infant cries.

| Representation | Information Captured |
|---|---|
| MFCC | Spectral envelope and cepstral characteristics |
| STFT | Time-frequency structure |
| Fundamental frequency (F0) | Pitch and prosodic dynamics |
| Pitch confidence | Reliability of estimated fundamental frequency |
| Waveform energy | Amplitude and rhythmic information |

The acoustic representations are aligned to a common temporal grid of 233 frames, based on the median training-set frame length.

### 2. Convolutional Feature Encoding

A convolutional encoder extracts local spectro-temporal patterns while preserving temporal ordering for subsequent sequence modelling.

The reported architecture incorporates convolutional blocks with batch normalization, pooling, dropout, and regularization.

### 3. Efficient Sequential Learning

The Legendre Memory Unit represents temporal information through structured state-space memory dynamics based on orthogonal Legendre polynomials.

The discrete memory dynamics can be expressed as:

$$
m_{t+1} = A m_t + B u_t
$$

$$
h_t = C m_t + D u_t
$$

where:

- $m_t$ represents the temporal memory state.
- $u_t$ represents the input projection.
- $h_t$ represents the memory readout.
- $A$, $B$, $C$, and $D$ represent the structured state-space matrices.

The LMU is investigated as a computationally efficient alternative to conventional gated recurrent architectures.

### 4. Temperature Calibration

Domain-specific classifiers are calibrated using validation-set predictions.

For a model with logits $z_m$, the calibrated posterior is:

$$
p_m(y \mid x) =
\frac{\exp(z_m(y \mid x)/T_m)}
{\sum_j \exp(z_m(j \mid x)/T_m)}
$$

The temperature parameter $T_m$ is estimated by minimizing validation negative log-likelihood.

Calibration aims to reduce model overconfidence before posterior fusion.

### 5. Entropy-Gated Posterior Fusion

Predictive entropy is used to estimate the concentration of each domain-specific posterior:

$$
H(p_m) = -\sum_y p_m(y \mid x)\log p_m(y \mid x)
$$

Domain-specific model weights are computed as:

$$
w_m =
\frac{\exp(-\tau H(p_m))}
{\sum_k \exp(-\tau H(p_k))}
$$

where $\tau$ controls the sensitivity of the entropy-based weighting.

Calibrated predictions are projected into a shared union label space. Non-overlapping classes retain their domain-specific logits, while overlapping classes are combined using entropy-weighted log-sum-exp fusion.

This approach accommodates heterogeneous label spaces while preserving complementary domain expertise.

Predictive entropy is a confidence-related measure and does not independently guarantee prediction correctness.

## Datasets and Data Availability

The study evaluates two independently collected infant acoustic datasets with heterogeneous recording conditions, label distributions, and annotation protocols.

### Dataset Overview

| Property | Baby2020 | Baby_Crying |
|---|---|---|
| Recordings used | 2,190 | 371 |
| Recording duration | 1–7 seconds | 7–30 seconds |
| Sampling rate | 16 kHz | Resampled to 16 kHz |
| Background noise | Low | Moderate |
| Original classes | 3 | 5 |
| Identifier granularity | Infant and session | Session |
| Data access | Research request | Public dataset page |

Dataset characteristics are reported in Section II and Table I of the associated publication.

### Baby2020

The Baby2020 dataset was introduced by Dr. Chunyan Ji and colleagues for infant cry classification research.

Our study uses the 0–3-month infant subset containing 2,190 recordings.

#### Class Distribution

| Category | Recordings | Proportion |
|---|---:|---:|
| Hungry | 590 | 26.94% |
| Sleepy | 1,000 | 45.66% |
| Awake | 600 | 27.40% |
| **Total** | **2,190** | **100%** |

#### Dataset Access

Baby2020 is available for research purposes only, subject to approval from the original dataset provider and applicable data-sharing conditions.

Researchers interested in obtaining access should contact:

- **Dataset creator:** Dr. Chunyan Ji
- **Affiliation:** Beijing Normal-Hong Kong Baptist University
- **Email:** [chunyanji@bnbu.edu.cn](mailto:chunyanji@bnbu.edu.cn)
- **Academic profile:** [University Profile](https://staff.bnbu.edu.cn/chunyanji/en)
- **Original research:** [Infant Cry Classification with Graph Convolutional Networks](https://arxiv.org/abs/2102.02909)

### Baby_Crying

The Baby_Crying dataset provides a complementary acoustic domain characterized by longer recordings, heterogeneous acquisition conditions, and moderate background noise.

The dataset supports the investigation of acoustic variability, domain shift, and cross-dataset generalization.

- **Recordings used:** 371, as reported in our study.
- **Recording duration:** 7–30 seconds.
- **Average recording duration:** Approximately 20 seconds.
- **Source:** Baidu AI Studio.
- **Dataset access:** [Baby_Crying Database](https://aistudio.baidu.com/datasetdetail/84370)

Access and reuse are subject to the original provider's licensing and usage conditions.

### Responsible Data Usage

Neither dataset is hosted or redistributed through this repository.

Researchers must obtain data directly from the original providers and comply with applicable privacy, ethical, licensing, and data-sharing requirements.

For detailed dataset characteristics, preprocessing procedures, evaluation protocols, and limitations, see the [Dataset Card](docs/dataset_card.md).

## Experimental Evaluation

The experimental evaluation investigates:

- Sequential architecture performance.
- Cross-domain generalization.
- Calibrated posterior ensemble fusion.
- Acoustic feature ablation.
- Computational efficiency.

All numerical results presented below are transcribed from the associated research publication. They do not represent newly conducted experiments.

### Evaluation Protocol

The study uses group-level, leakage-aware data partitions.

- 20% of the data reserved for testing.
- 80% allocated to training and validation.
- 10% of the training portion reserved for validation.
- Infant-level or session-level grouping, depending on identifier availability.
- Early stopping and model selection based on validation macro-F1.
- Temperature calibration performed using validation predictions.
- Held-out test data reserved for final evaluation.
- Cross-domain fusion results reported over five independent random-seed splits.

### 1. Sequential Architecture Benchmark

The following comparison evaluates sequential learning architectures using the Baby2020 dataset and fused acoustic representations.

| Model | Dataset | Recordings | Macro-F1 |
|---|---|---:|---:|
| CNN | Baby2020 | 2,190 | 0.70 |
| CNN + LSTM | Baby2020 | 2,190 | 0.74 |
| CNN + GRU | Baby2020 | 2,190 | 0.71 |
| CNN + Transformer | Baby2020 | 2,190 | 0.67 |
| **CNN + LMU (ours)** | Baby2020 | 2,190 | **0.76** |

<p align="center">
  <img src="assets/model_comparison.png"
       alt="Macro-F1 comparison of CNN, LSTM, GRU, Transformer, and LMU architectures"
       width="800">
</p>

<p align="center">
  <em>Figure 2. Sequential architecture comparison on Baby2020.</em>
</p>

**Key findings:**

- CNN-LMU achieves the highest reported macro-F1 among the internal architecture baselines.
- The LMU improves macro-F1 by 2 percentage points over CNN-LSTM.
- The LMU improves macro-F1 by 5 percentage points over CNN-GRU.
- The LMU improves macro-F1 by 9 percentage points over CNN-Transformer.

The sequential architectures were evaluated with controlled layer depth and hidden-unit counts, as described in Table VI of the paper.

These differences are descriptive; statistical significance is not established by the reported table.

[Machine-readable results](results/architecture_benchmark.csv)

### 2. Cross-Domain Generalization

The central research contribution is evaluated by comparing calibrated posterior fusion with single-domain models, joint training, and uncalibrated posterior averaging.

Results are macro-F1, reported as mean ± standard deviation over five random seeds.

| Method | Baby2020 Test | Baby_Crying Test | Average |
|---|---:|---:|---:|
| Single Baby_Crying model | 0.27 ± 0.02 | 0.78 ± 0.03 | 0.53 ± 0.03 |
| Single Baby2020 model | 0.76 ± 0.03 | 0.26 ± 0.03 | 0.51 ± 0.03 |
| Majority vote (agreement) | N/A | N/A | N/A |
| Uncalibrated soft averaging | 0.61 ± 0.04 | 0.60 ± 0.03 | 0.61 ± 0.04 |
| Merged joint training | 0.58 ± 0.05 | 0.55 ± 0.04 | 0.57 ± 0.05 |
| **Calibrated fusion (ours)** | **0.62 ± 0.04** | **0.65 ± 0.03** | **0.64 ± 0.04** |

Values and averages are preserved as reported in Table III of the paper.

<p align="center">
  <img src="assets/cross_domain_results.png"
       alt="Average macro-F1 comparison of cross-domain adaptation and calibrated posterior fusion strategies"
       width="800">
</p>

<p align="center">
  <em>Figure 3. Comparison of cross-domain adaptation strategies. Error bars represent reported standard deviations.</em>
</p>

#### Improvement over Alternative Strategies

| Comparison | Absolute Improvement | Relative Improvement |
|---|---:|---:|
| Calibrated fusion vs. joint training | +7 pp | +12.3% |
| Calibrated fusion vs. uncalibrated averaging | +3 pp | +4.9% |
| Calibrated fusion vs. Baby_Crying-only model | +11 pp | +20.8% |
| Calibrated fusion vs. Baby2020-only model | +13 pp | +25.5% |

Relative improvements are calculated from the rounded average macro-F1 values reported in the manuscript.

#### Interpretation

The single-domain classifiers perform comparatively well within their source domains but exhibit substantial performance degradation when evaluated on the other dataset.

Calibrated posterior fusion achieves the highest reported average performance across both test domains, demonstrating a more balanced cross-domain prediction strategy.

However, the fusion model does not outperform every specialist within its own source domain. This illustrates the trade-off between domain-specific specialization and broader cross-domain generalization.

[Machine-readable results](results/domain_fusion.csv)

### 3. Acoustic Feature Ablation

Feature ablation experiments investigate the contribution of spectral, cepstral, and prosodic acoustic information using CNN-LSTM models.

#### Baby2020 Feature Ablation

| Acoustic Features | Macro-F1 |
|---|---:|
| F0 only | 0.54 |
| MFCC only | 0.58 |
| STFT only | 0.60 |
| **F0 + STFT + MFCC** | **0.76** |

<p align="center">
  <img src="assets/baby2020_ablation.png"
       alt="Acoustic feature ablation benchmark on Baby2020"
       width="750">
</p>

<p align="center">
  <em>Figure 4. Feature ablation on Baby2020, reported in Table V.</em>
</p>

#### Baby_Crying Feature Ablation

The reported experiment evaluates diaper, sleepy, and uncomfortable categories.

| Acoustic Features | Macro-F1 |
|---|---:|
| F0 only | 46.0% |
| MFCC only | 80.0% |
| STFT only | 82.0% |
| F0 + MFCC | 78.0% |
| F0 + STFT | 80.0% |
| MFCC + STFT + F0 | 79.5% |
| **MFCC + STFT** | **85.0%** |

<p align="center">
  <img src="assets/baby_crying_ablation.png"
       alt="Acoustic feature ablation benchmark on Baby_Crying"
       width="750">
</p>

<p align="center">
  <em>Figure 5. Feature ablation on Baby_Crying, reported in Table IV.</em>
</p>

#### Interpretation

The experiments highlight the dataset-dependent contribution of complementary acoustic representations.

- Spectral and cepstral features provide strong discrimination on Baby_Crying.
- Fundamental-frequency information alone produces weaker classification performance.
- Combining spectral, cepstral, and prosodic representations achieves the strongest reported feature-ablation result on Baby2020.
- On Baby_Crying, MFCC and STFT outperform the reported combinations involving F0.

These findings motivate future research into transferable acoustic representations and self-supervised audio foundation models.

[Machine-readable results](results/feature_ablation.csv)

### 4. External Literature Comparison

The following results provide context from previously published infant cry classification research.

| Model | Dataset | Reported Dataset Size | Macro-F1 |
|---|---|---:|---:|
| AlgNet + efficient graph structure | Baby_Crying | 918 | 0.93 |
| CRNN + efficient graph structure | Baby_Crying | 918 | 0.91 |
| **CNN-LMU (ours)** | Baby_Crying | 371 | **0.85** |

External baseline results are attributed to Qiao et al. (2024), as reported in Table VI of the associated paper.

**Comparison limitation:** These results involve different dataset sizes and potentially different label distributions and evaluation protocols. They should not be interpreted as a controlled head-to-head comparison or evidence of state-of-the-art superiority.

## Computational Efficiency and Deployment

The framework investigates computationally efficient acoustic classification for deployment-oriented healthcare AI.

The associated research reports an AWS CPU backend with an iOS Swift front end.

| Pipeline Component | Approximate Model Size | Inference per 10-second Recording |
|---|---:|---:|
| Cry detection | 300 MB | 3 seconds |
| Cry classification | 5 MB | 3 seconds |

The lightweight classification architecture demonstrates the potential of efficient sequential modelling for resource-constrained acoustic monitoring.

The reported latency measurements were obtained using an AWS CPU backend and should not be interpreted as direct on-device iPhone benchmarks.

Future device-specific evaluations should investigate:

- End-to-end inference latency.
- Peak memory consumption.
- Energy efficiency.
- Model compression and quantization.
- Streaming acoustic inference.

[Machine-readable deployment results](results/deployment.csv)

## Machine-Readable Experimental Results

The published numerical results are provided in CSV format to support transparent scientific reporting and independent analysis.

| Benchmark | File |
|---|---|
| Sequential architecture comparison | [architecture_benchmark.csv](results/architecture_benchmark.csv) |
| Cross-domain posterior fusion | [domain_fusion.csv](results/domain_fusion.csv) |
| Acoustic feature ablation | [feature_ablation.csv](results/feature_ablation.csv) |
| Computational efficiency and deployment | [deployment.csv](results/deployment.csv) |

These files contain publication-reported aggregate metrics rather than raw participant-level data or unpublished experimental artifacts.

## Research Areas

| Area | Research Focus |
|---|---|
| Biomedical Audio | Infant acoustic representation learning |
| Sequential Learning | Efficient temporal modelling |
| Domain Generalization | Cross-dataset predictive robustness |
| Trustworthy AI | Calibration and predictive uncertainty |
| Healthcare AI | Non-invasive acoustic monitoring |
| Research Engineering | Efficient inference and transparent evaluation |
| Multimodal Learning | Future extension to complementary physiological signals |

## Research Documentation

| Document | Description |
|---|---|
| [Research Paper](https://arxiv.org/abs/2603.02245) | Scientific methodology and experimental results |
| [Dataset Card](docs/dataset_card.md) | Dataset provenance, access, preprocessing, and evaluation |
| [Scientific Limitations](docs/limitations.md) | Generalization challenges and responsible-use limitations |
| [Experimental Results](results/) | Machine-readable publication results |
| [Research Figures](assets/) | Architecture and benchmark visualizations |
| [Citation Metadata](CITATION.cff) | Standardized scientific citation |

## Limitations

The reported findings demonstrate performance under the evaluated experimental conditions rather than universal clinical validity.

Important limitations include:

- Limited infant population and age coverage.
- Heterogeneous recording environments.
- Subjectivity and inconsistency in cry-cause annotations.
- Dataset-specific label distributions and partially overlapping label spaces.
- Potential distribution shifts across unseen populations and recording devices.
- Limited availability of infant-level identifiers in some datasets.
- Confidently incorrect predictions that may dominate entropy-gated fusion.
- The need for independent external and prospective validation.

Posterior calibration and entropy-based weighting do not guarantee prediction correctness under distribution shift.

For further discussion, see [Scientific Limitations](docs/limitations.md).

## Future Research Directions

This work motivates several directions in trustworthy and generalizable healthcare AI:

- Self-supervised audio foundation models.
- Transfer learning for data-scarce biomedical acoustic tasks.
- Generative biomedical audio and diffusion-based augmentation.
- Semi-supervised acoustic representation learning.
- Domain adaptation and out-of-distribution generalization.
- Uncertainty-aware selective prediction and abstention.
- Multimodal physiological and acoustic representation learning.
- Efficient on-device machine learning.

These directions represent potential future extensions rather than completed contributions of the current publication.

## Code Availability and Reproducibility

This repository serves as a scientific publication companion to our research on LMU-based sequential learning and calibrated posterior ensemble fusion.

The public repository provides:

- Research methodology and mathematical formulations.
- Published architecture documentation.
- Publication-reported experimental results.
- Benchmark and ablation visualizations.
- Machine-readable aggregate metrics.
- Dataset documentation and access information.
- Scientific limitations and responsible-use statements.

The full training and deployment implementation, private experimental notebooks, model checkpoints, and raw recordings are not distributed through this repository.

Independent end-to-end reproduction is therefore not currently supported by the public release.

Additional research artifacts may be made available subject to collaboration agreements, intellectual property considerations, and data-sharing permissions.

## Responsible AI Statement

This research investigates uncertainty-aware and generalizable machine learning for biomedical audio.

The associated research materials are intended for scientific and educational purposes.

The framework is not a clinically validated diagnostic system and should not be used as a substitute for professional medical assessment.

## Citation

If this research is relevant to your work, please cite the associated publication:

```bibtex
@article{jazaeri2026lmu,
  title={LMU-Based Sequential Learning and Posterior Ensemble Fusion for Cross-Domain Infant Cry Classification},
  author={Jazaeri, Niloofar and Dajani, Hilmi R. and Janeczek, Marco and Bouchard, Martin},
  journal={arXiv preprint arXiv:2603.02245},
  year={2026},
  doi={10.48550/arXiv.2603.02245},
  url={https://arxiv.org/abs/2603.02245}
}
```

See also [CITATION.cff](CITATION.cff).

## Acknowledgments

This research was conducted through collaborative work in biomedical signal processing and machine learning at the University of Ottawa and Crynostics Inc.

We acknowledge the support of the Natural Sciences and Engineering Research Council of Canada (NSERC) and Mitacs.

We gratefully acknowledge Dr. Chunyan Ji and colleagues for their contributions to the Baby2020 dataset, the original Baby_Crying dataset contributors, and the research participants whose contributions make infant acoustic research possible.

## Author

**Niloofar Jazaeri**

Ph.D. Candidate in Computer Science  
University of Ottawa, Canada

Machine Learning Researcher | AI for Health

Research interests:

Audio Foundation Models · Biomedical Signal Processing · Generative AI · Multimodal Learning · Domain Generalization · Trustworthy Machine Learning

[GitHub Profile](https://github.com/niloofarjazaeri)

---

*Research publication companion | IEEE EMBC 2026*
