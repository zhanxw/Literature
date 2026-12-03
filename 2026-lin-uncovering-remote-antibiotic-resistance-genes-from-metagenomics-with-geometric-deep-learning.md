# Paper Summary

*Uncovering remote antibiotic resistance genes from metagenomics with geometric deep learning*

### Authors

Xingqiao Lin, Jiahui Guan, Yue Hong, John A. Lees, Yilin Guo, Yutao Yang, Peilin Xie, Zhihao Zhao, Xingchen Liu, Yixian Huang, Yujing Ye, Yun Tang, Tzong-Yi Lee, Ying-Chih Chiang, Leyi Wei, Xiangrong Liu, Junwen Wang, Yi Pan, Jijun Tang, Yao Pei, and Lantian Yao.

### Journal

*Nucleic Acids Research*, volume 54, issue 22, article gkag1257.

### Publication Date

28 November 2026 (online).

### DOI

[10.1093/nar/gkag1257](https://doi.org/10.1093/nar/gkag1257)

## Keywords

- Antimicrobial resistance surveillance
- Metagenomics
- Protein structure
- Knowledge distillation

## Main Idea

Metagenomic surveys can miss resistance genes whose protein sequences have diverged from known examples. Lin and colleagues ask whether information about protein shape can help recognize those distant relatives. Their model, GeoARG, learns from sequence and structure during training and needs only sequence to annotate a new sample. Its clearest gain appeared on an independent collection of genes with experimentally established functions.

## Evidence Supporting the Main Idea

- **Distant relatives remained difficult.** On ResFinderFG proteins with at most 40% sequence identity to the reference set, GeoARG recovered **48%** of known positives. HMD-ARG recovered 11% and ARGNet 2%. Even with this improvement, GeoARG missed just over half of this group (Figure 4a).
- **The smaller model retained much of the teacher’s accuracy.** On the balanced UniProt benchmark, the Matthews correlation coefficient (MCC) was 0.9904 for the teacher, 0.9869 for the student and 0.9670 for an equally sized model trained without a teacher. The student used 5% of the teacher’s parameters (Supplementary Table S16, as reported in Results).
- **Fragment length mattered.** Across five partitions of the genome-derived benchmark, mean MCC fell from 0.9916 on long nucleotide inputs to 0.9175 on short fragments (Figure 3 and supplementary benchmark results).
- **The catalogue had limited experimental follow-up.** The human-gut analysis yielded 1,485 high-confidence predictions. Of five candidates selected for testing, three showed a reproducible resistance phenotype under the study conditions. Those five do not establish how many predictions across the catalogue are correct (Figures 4e and 6c).

## Main Novelty

GeoARG uses a larger model that sees both sequence and three-dimensional structure to teach a smaller sequence model. This lets a survey use information learned from folds without computing a structure for every new protein. The comparison with an equally sized student trained alone tests the benefit of that supervision.

## Datasets Used for Evaluation

- **GeoARG-DB** supplied 40,624 annotated proteins, with 28,437 used for training, 4,062 for validation and 8,125 for testing. Two benchmarks paired the positives with background proteins from UniProt or from bacterial genomes (Figure 2).
- **ResFinderFG v2.0** supplied independently validated positive examples. Its comparison across sequence-identity groups measures sensitivity. Estimating false positives requires a dataset that also contains negatives.
- **The human-gut subset of the Global Microbial Gene Catalog** supplied previously uncharacterized proteins. It illustrates how the model behaves on survey data where most predictions lack a known outcome.

## Experimental Procedure

1. Compare the teacher, the student and baseline models on held-out sequences, then repeat the evaluation on fragmented inputs.
2. Group independently annotated proteins by their similarity to known resistance genes and compare how often each method recovers them.
3. Apply the model to the human-gut catalogue and compare a small set of its predictions with phenotypic measurements.

## Key Biology Insights

Protein folds can remain similar after sequences diverge. The gain on distant homologues is consistent with structure retaining clues to function where sequence matching becomes unreliable. The remaining missed positives also show how much functional diversity still escapes annotation.

## Implications

GeoARG can help researchers decide which unannotated proteins merit closer review in resistance surveillance. The proportion of true alerts in a real sample depends on the prevalence of resistance genes there. A score for a single protein also leaves open whether a particular isolate is resistant, which requires phenotypic evidence.

*Source coverage for this summary includes the publisher’s abstract and indexed results describing the cited figures and tables.*
