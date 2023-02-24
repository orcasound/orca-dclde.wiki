## Evaluation Dataset

The evaluation dataset should consist of continuous data collected across different times and locations. Ideally this should cover samples from a long time-range allowing for a good idea of the ability of the classifiers to generalize.  For the true positive detections, data should include visual confirmations of the ecotype. 

## Comparing Algorithms
The goal of the algorithms is to produce working detection and classification models of current and historical killer whale calls. I (KJP) propose a two level scoring system. The first level would be precision/recall where the target is killer whale calls vs anything else. The F1 scores are ranked and and added to the classification score. In the classification task, a single classification value should be provided for each acoustic encounter (15 min spacing?).  Metrics might include micro-or macro F1 scores could be an option for evaluation. Alternatively, given the dire conservation condition of Southern Residents, a per-class F1 score could be calculated for the SRKW class.  

