
# Scientific Limitations and Responsible Use

## Scope

This research investigates infant cry classification
using sequential acoustic modelling and calibrated
posterior ensemble fusion.

The framework is intended for research and
experimental evaluation.

## Dataset Representativeness

The available datasets may not represent the full
variability of infant populations, recording
environments, acoustic conditions, or cry behaviors.

Performance on these datasets should not be
interpreted as universal population-level validity.

## Distribution Shift

Cross-domain evaluation provides evidence of
generalization under the evaluated conditions.

However, robustness to previously unseen hospitals,
devices, populations, and home environments remains
an important direction for further investigation.

## Annotation Uncertainty

Infant cry categories may exhibit overlapping
acoustic characteristics and imperfect labels.

Classification targets depend on the annotation
protocols used by the original dataset providers.

## Predictive Uncertainty

Posterior calibration and entropy-based weighting
can support uncertainty-aware model evaluation.

However, calibrated confidence does not guarantee
prediction correctness, particularly under
distribution shifts.

## Computational Efficiency

Efficient sequential architectures provide
opportunities for resource-constrained inference.

Additional device-specific evaluation is required
to establish practical latency, memory consumption,
energy efficiency, and deployment reliability.

## Clinical Validity

This research does not establish clinical diagnostic
validity or clinical effectiveness.

Additional prospective evaluation, external
validation, and appropriate regulatory assessment
would be necessary before clinical use.

## Future Research Directions

- Larger and more diverse acoustic datasets.
- External population-level validation.
- Self-supervised audio foundation models.
- Low-resource and semi-supervised learning.
- Generative acoustic data augmentation.
- Robustness to unseen recording conditions.
- Out-of-distribution detection.
- Selective prediction and abstention.
- Efficient and privacy-preserving inference.

## Responsible Use

The associated models and research materials
should be used for scientific investigation and
not as standalone medical diagnostic systems.
