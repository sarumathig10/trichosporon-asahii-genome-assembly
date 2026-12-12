
# Repeat Identification and Masking

## Tools
- RepeatModeler
- RepeatMasker

## Objective

To identify repetitive genomic regions and mask them before downstream gene prediction.

## Results

| Parameter | Result |
|---|---:|
| Masked sequence | 649,495 bp |
| Percentage masked | 2.57% |
| Reported GC content | 59.44% |

## Workflow

1. RepeatModeler was used to identify repetitive elements and develop a custom repeat library.
2. RepeatMasker used the custom library to identify and mask repetitive regions in the genome assembly.

## Significance

Repeat masking helps reduce the possibility of repetitive genomic regions being incorrectly interpreted as protein-coding genes during gene prediction.

## Verification
Values should be checked against the original RepeatMasker report before final publication.
