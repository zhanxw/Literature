# Uncovering remote antibiotic resistance genes from metagenomics with geometric deep learning

## Bibliographic info

- **Year** 2026, published online on 28 November.
- **Authors** Xingqiao Lin, Jiahui Guan, Yue Hong, John A. Lees, Yilin Guo, Yutao Yang, Peilin Xie, Zhihao Zhao, Xingchen Liu, Yixian Huang, Yujing Ye, Yun Tang, Tzong-Yi Lee, Ying-Chih Chiang, Leyi Wei, Xiangrong Liu, Junwen Wang, Yi Pan, Jijun Tang, Yao Pei, and Lantian Yao.
- **Venue** *Nucleic Acids Research*, 54(22), gkag1257. [DOI 10.1093/nar/gkag1257](https://doi.org/10.1093/nar/gkag1257)

## Keywords

- Antimicrobial resistance surveillance
- Metagenomics
- Protein structure
- Knowledge distillation

## Main idea

Sequence matching can miss proteins that retain a similar fold after their sequences diverge. GeoARG tests whether protein structure can help interpret resistance signals in metagenomic surveys.

## Main novelty

A teacher model learns from both sequence and structure. A smaller student learns from the teacher and can subsequently evaluate sequence data alone.

## Datasets used for evaluation

- GeoARG-DB supplied 28,437 training, 4,062 validation, and 8,125 test proteins. Two benchmarks paired the same positive examples with different background proteins drawn from UniProt or bacterial genomes (Figure 2).
- Experimentally annotated proteins from ResFinderFG provided an external test across degrees of similarity to the reference data.
- The Global Microbial Gene Catalog supplied an application dataset for evaluating the model on environmental metagenomes.

## Experimental procedure

1. Compare annotation performance on held-out complete sequences and fragments using the Matthews correlation coefficient (MCC).
2. Compare the teacher and student with a student of equal size trained without teacher guidance.
3. Assess performance on an external functional benchmark, then report metagenomic predictions and follow-up phenotypic results.

## Evidence supporting the main idea

- On the UniProt benchmark, MCC reached 0.9904 for the teacher, 0.9869 for the student, and 0.9670 for the unguided model. The student retained much of the gain with 5% of the teacher’s parameters (Supplementary Table S16).
- On genome-derived inputs, MCC fell from 0.9916 for long nucleotide sequences to 0.9175 for short fragments. Fragmentation carried a measurable cost even for the best-performing model (Results, Figure 3).

- In the metagenomic analysis, the authors reported 1,485 high-confidence predictions. They observed increased minimum inhibitory concentrations for three experimentally assessed candidates, with the largest increase exceeding 128-fold (abstract and Results).

## Limitations and caveats

Both primary benchmarks balance positives and negatives. The proportion of correct alerts in a surveillance sample will depend on how common resistance genes are in that sample. The three experimental confirmations cannot establish the validation rate across the full candidate set. Establishing resistance in a particular isolate requires independent phenotypic evidence.
