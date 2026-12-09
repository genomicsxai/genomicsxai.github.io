---
post_id: "2026-016"
title: "Benchmarking recent context-aware sequence-to-function models"
image: "cover_deviation.png"
math: false

authors: ["Yue Wu", "Alan Murphy", "Peter K. Koo"]

authors_display:
  - name: "Yue Wu"
    affiliation: "Cold Spring Harbor Labs (CSHL)"
    orcid: "0009-0001-5769-044X"
    contact: "yuewu@cshl.edu"
  - name: "Alan Murphy"
    affiliation: "Cold Spring Harbor Labs (CSHL)"
    orcid: "0000-0002-2487-8753"
  - name: "Peter K. Koo"
    affiliation: "Cold Spring Harbor Labs (CSHL)"
    orcid: "0000-0001-8722-0038"

editor: ""
submitter_github: "originalhandsanitizer"

tags: ["genomics", "bolero", "scooby", "alphagenome2", "borzoi", "flashzoi", "seq2func", "context-seq2func", "single-cell", "benchmarking"]
categories: ["Blog Post"]

scope: ["insights"]
audience: ["technical"]
labs: ["Koo lab"]

status: "submitted"
revision: 1

date_submitted: 2026-11-12
date_accepted:
date: 2026-11-12

doi: ""
zenodo_url: ""
revision_history:
  - version: 1
    date: 2026-11-12
    notes: "Initial submission"
    doi: ""
    zenodo_url: ""
---

{{< summary >}}
We benchmarked three recent context-aware sequence-to-function models, Scooby, Bolero and AlphaGenome 2, on the same held-out DNA of NeurIPS BMMC. Without extra input, Bolero matches Scooby on both ATAC and RNA, and AlphaGenome 2 is ahead of both. Bolero reaches AlphaGenome 2 on ATAC only when it is given the reference signal, which is the ATAC signal at the test locus summed over the metacells of the dataset. On the three stimulation datasets from Bolero's Hugging Face repository that we could test, Bolero beats copying the control profile only for ATAC, and only when it receives the stimulated cells' own embedding plus the reference signal. Its AP-1 input adds almost nothing.
{{< /summary >}}

---

## Motivation

Classical sequence-to-function models predict a fixed set of tracks from DNA. Each output is one cellular context, so a new cell state needs new training data and a new output.

Context-aware sequence-to-function models condition the prediction from DNA on a measurement or a representation of the cell state [1]. One model can then be asked about any cell state it can represent. The promise is prediction for combinations of DNA sequence and cell state that were never measured together. This has two parts, unseen DNA in a seen cell state, and a cell state that was never seen.

Scooby [2], Bolero [3] and AlphaGenome 2 [4] are three recent models of this kind. Scooby was an early model that adds a cell embedding to a large long-range sequence model. It adapts Borzoi to one single-cell dataset, and the cell embedding sets the output layer. Bolero keeps this recipe, a Borzoi-family trunk, LoRA and a cell embedding, but lets the embedding set the LoRA weights of the whole trunk, and trains one model on many datasets. AlphaGenome 2 uses a cell encoder trained on scRNA-seq from many studies, so one model can take new cells without retraining. Both Bolero and AlphaGenome 2 use Scooby as a baseline. We did not try to cover every context-aware model.

Each paper tests its model with its own split, baselines and metrics. Scooby and Bolero use different DNA folds, Bolero compares with its own re-implementation of Scooby, and AlphaGenome 2 uses a third split. The numbers in the three papers cannot be put side by side.

All three models were trained on NeurIPS BMMC [5], so we scored them on the same held-out peaks and genes of this dataset. We then tested unseen cell states, which was done for Bolero only.

## Overview of the models

Scooby adapts Borzoi [6] to single-cell multiome data with LoRA [7]. Each cell has a 14-dimensional embedding from Poisson MultiVI [9], fitted on the RNA and ATAC counts of the same dataset. Genes and peaks in the validation and test regions were excluded when fitting the embedding. A small MLP decodes the embedding into the weights of the output layer, so each cell gets its own readout. Scooby predicts RNA coverage and ATAC signal in 32 bp bins.

Bolero keeps its trunk frozen. The trunk is Flashzoi [8], a faster version of Borzoi with the same training data and the same DNA folds. A hypernetwork turns a condition vector *e* into LoRA weights for every layer of the trunk. Three encoders are concatenated into *e*. The cell encoder takes the mean Poisson MultiVI embedding of the pseudobulk's metacells [10], plus the mean embedding of about 1,000 background metacells of the dataset. The condition encoder takes the experimental condition of the pseudobulk, such as tissue, for datasets that have one. The shared encoder takes the species and, in the AP-1 model, the pseudobulk's AP-1 motif chromVAR score [11]. From 524 kb of DNA, Bolero predicts the pseudobulk's ATAC signal per 32 bp and one count per gene.

Bolero also takes a reference signal, the ATAC signal at the locus summed over 1,000 metacells sampled from the dataset and scaled to 5 M fragments. In training, the reference signal is given but dropped on a random 20% of batches. At inference it is optional. With it, Bolero runs in signal-aware mode. Without it, it is in DNA-only mode.

Bolero proposes using the AP-1 score to set the trans environment. To predict a stimulated state, it keeps the control embedding and turns the AP-1 score up or down.

AlphaGenome 2 takes 1 Mb of human or mouse DNA and predicts many modalities. The cell state enters as a condition embedding that modulates the intermediate sequence representations. It can be given in two ways. Cell-type lookup uses an embedding learned for each condition in the training data. Cell expression uses an scVI-like autoencoder trained on more than 100 million human scRNA-seq profiles. It encodes the scRNA-seq profiles of the given cells, and the average of their embeddings is mapped to the condition embedding. AlphaGenome 2 is available through an API only and was trained on a much larger corpus.

## Seen cell type, unseen DNA

### Methods

Scooby, Bolero and AlphaGenome 2 were all trained on the NeurIPS BMMC multiome dataset. Every model in the evaluation below saw all 21 cell types during training, so only the DNA is unseen (the Scooby paper also trained a model with normoblasts held out, but its weights are not public). The comparison is therefore fair with respect to cell types.

For Scooby, we directly used the published model weights trained on this dataset. This is not the Scooby baseline of the Bolero preprint. The preprint also compares Bolero with Scooby on ATAC (Figure 1c, d of the preprint), but it uses its own re-implementation. Its Methods say that “a hypernetwork head reproduces the published Scooby model”. In Bolero's code, the “Scooby” preset puts a Scooby-style head on Bolero's framework, with plain rank-8 LoRA instead of Bolero's cell-state-conditional LoRA. Our comparison uses the published Scooby model instead.

For AlphaGenome 2, we used the fold-1 model through the API. AlphaGenome 2 can be conditioned on a cell type in two ways. We ran both. For cell-type lookup, we named the bone-marrow cell type it saw in training. For cell expression, we gave it the scRNA-seq profiles of 256 cells of the cell type.

For Bolero, we had to retrain. The released Bolero-10M configuration validates on fold 0 and tests on fold 1. Its frozen trunk is Flashzoi replicate 0, which was trained on every fold except fold 3 (test) and fold 4 (validation). Bolero-10M's test and validation regions were therefore in the trunk's training data, so there is potential data leakage (Table 1).

To avoid this, we retrained Bolero on the same split as Scooby and its trunk, test fold 3 and validation fold 4. Neither the trunks nor any retrained model saw the test regions.

| Fold | Scooby LoRA | Bolero-10M LoRA | Scooby trunk (Borzoi) | Bolero trunk (Flashzoi) | AlphaGenome 2 (fold-1 model) | Bolero retrained |
|---|---|---|---|---|---|---|
| 3 | Unseen | Trained | Unseen | Unseen | Validation | Unseen |
| 4 | Validation | Trained | Validation | Validation | Unseen | Validation |
| 1 | Trained | Unseen | Trained | Trained | Trained | Trained |
| 0 | Trained | Validation | Trained | Trained | Trained | Trained |
| 2, 5, 6, 7 | Trained | Trained | Trained | Trained | Trained | Trained |

*Table 1. How each model and each trunk used the eight DNA folds of the Borzoi split. Bolero-10M tests on fold 1 and validates on fold 0, but its Flashzoi trunk was trained on both folds, so its test regions leak through the trunk. The retrained Bolero has no such overlap.*

Bolero has a published single-dataset training configuration (tutorial 06) [12]. We used that configuration to retrain Bolero on NeurIPS BMMC. We rebuilt Bolero's pseudobulks so that each contains one cell type only and no metacell is shared between pseudobulks, matched to Scooby's 21 cell types.

Bolero's code builds the reference signal from 1,000 sampled metacells. NeurIPS BMMC has only 931 metacells, so all of them are used and nothing is sampled. When we rebuilt the pseudobulks, we removed 70 metacells. These are metacells with a cell-type purity below 0.9, metacells with most of their cells outside Scooby's cell set, and metacells of a cell type that Scooby does not have. The reference signal of the retrained Bolero is summed over the remaining 861 metacells.

No hyperparameter sweep was done. Neither Scooby nor Bolero reports a hyperparameter search. Scooby states that “due to computational constraints, extensive hyperparameter optimization was not performed”, and the Bolero preprint does not mention hyperparameter tuning.

AlphaGenome 2's fold-1 model holds out folds 3 and 4, with fold 3 for validation and fold 4 for testing, the reverse of Scooby, Flashzoi and the retrained Bolero. We therefore scored every model on folds 3 and 4 separately and report the average, so each model has one test fold and one validation fold. AlphaGenome 2 returns no prediction for a few genes (21 in fold 3, 28 in fold 4), which are either longer than its 1 Mb input window or absent from its gene list, mostly lncRNAs, so we removed them for every model.

For ATAC, the ground truth is the counts in each held-out peak for each cell type. For RNA, because Bolero predicts gene counts rather than the RNA coverage that Scooby predicts, we set the ground truth to be whole-gene 10x counts, matching Bolero's training target.

To match Bolero's whole-gene count, we also converted Scooby's output to a whole-gene readout. For each gene, we summed Scooby's predicted coverage on the gene's strand across the entire gene body, exons and introns, using the same gene span as Bolero. Genes longer than Scooby's 196 kb output window are covered with adjacent windows, and the results are summed.

AlphaGenome 2 needs no conversion for RNA. Its single-cell expression head already reports one value per gene, so we used that value directly. With cell-type lookup, we read the 10x multiome track of the cell type on the gene's strand. With cell expression, we read the denoised expression head. For ATAC, we summed its predicted scATAC signal over each peak.

All scores are computed on log2(CPM + 1) values, with CPM normalised within each cell type. For across-peak *r*, we take one cell type at a time and compute the Pearson *r* between predicted and observed values over all held-out peaks. We then average the *r* of the 21 cell types. Across-gene *r* is the same over the held-out genes.

Deviation *r* is the Pearson *r* after subtracting the peak (or gene) mean and the cell-type mean from both predictions and observations, so it measures cell-type-specific prediction only. Scores are computed inside each fold and then averaged.

We included two baselines. The dataset-average baseline gives every cell type the same value, so it carries no cell-type-specific information and its deviation *r* is 0. Bolero-10M is shown for reference only, since it saw both folds during training.

### Comparison of the three models

![Cell-type-specific prediction on held-out DNA of NeurIPS BMMC with 21 cell types.](fig1_deviation.png "width=900 Cell-type-specific prediction on held-out DNA of NeurIPS BMMC with 21 cell types. (a) Deviation r for chromatin accessibility (left) and gene expression (right). Bars are the mean of folds 3 and 4. Open circles are fold 3 (upper) and fold 4 (lower). (b, c) Predicted against observed deviations for ATAC peaks (b) and genes (c), after subtracting the peak or gene mean and the cell-type mean. Each panel pools the 21 cell types and both folds. Colour is the number of points per hexagon on a log scale. The dashed line is y = x. r is the deviation r averaged over the two folds, with each fold below.")

For ATAC, Bolero with the reference signal and AlphaGenome 2 are nearly tied (0.82, 0.81 and 0.78). They outperform Scooby and Bolero in DNA-only mode, which are also closely tied to each other (0.69 and 0.71).

For RNA, AlphaGenome 2 is clearly the best (0.50 and 0.49), signal-aware Bolero is in the middle (0.38), and DNA-only Bolero and Scooby are tied (0.31).

The two ways of conditioning AlphaGenome 2 have little effect on its performance. Each model scores nearly the same on the two folds.

![Predicted against observed log2(CPM + 1) for ATAC peaks and genes.](fig2_across.png "width=900 Predicted against observed log2(CPM + 1) for ATAC peaks (a) and genes (b). Each panel pools the 21 cell types and both folds. Colour is the number of points per hexagon on a log scale. The dashed line is y = x. r is the across-peak or across-gene r averaged over the two folds, with each fold below.")

Across peaks, Bolero with the reference signal is the most accurate (0.92), closely followed by AlphaGenome 2 (0.89 and 0.88). Scooby and Bolero in DNA-only mode are closely tied to each other (0.83 and 0.84).

Across genes, the closely tied Bolero with the reference signal and AlphaGenome 2 (0.84 and 0.85) outperform Bolero in DNA-only mode and Scooby (0.81 and 0.80), which are closely tied to each other. The dataset-average baseline scores highest here (0.92) because across-gene *r* mostly reflects which genes are highly expressed overall, not cell-type differences. This is why we use deviation *r* as the main score.

Note that Bolero's gene-count head rarely predicts values near zero, so unexpressed genes are systematically over-predicted.

Spearman correlation leads to the same conclusions.

### The reference signal in Bolero

To see where Bolero's gain comes from, we also trained Bolero without the reference signal. This ablation never sees the reference signal, in training or at inference, so its input matches Scooby's exactly. We compared it with Scooby, with Bolero in its DNA-only mode (trained with the reference signal, run without it) and with Bolero in its signal-aware mode (the same model, run with the reference signal). Bolero-10M is shown for reference only.

![Scooby and four Bolero settings on held-out DNA.](fig4_reference_signal.png "width=900 Scooby and four Bolero settings on held-out DNA. (a) ATAC, across peaks. (b) ATAC, deviations. (c) RNA, across genes. (d) RNA, deviations. Panels from left to right are the published Scooby, Bolero trained and run without the reference signal, Bolero in DNA-only mode, Bolero in signal-aware mode, the published Bolero-10M, which saw both folds in training, and the dataset average (a and c only). Each panel pools the 21 cell types and both folds. r is the mean of folds 3 and 4, with each fold below.")

For ATAC, Bolero clearly outperforms Scooby only when the reference signal is added at inference (deviation *r* 0.82 against 0.69). With or without the reference signal during training, Bolero has roughly the same performance as Scooby (0.70 and 0.71 against 0.69).

Note that the published Bolero-10M model, which saw folds 3 and 4 of this dataset during training, has nearly the same ATAC performance as the retrained Bolero model, which did not. Thus, the retrained Bolero model's performance is not underestimated here.

For RNA, a similar conclusion is observed. Without the reference signal at inference, the retrained Bolero's DNA-only performance is approximately the same as Scooby's (0.31 for both). When the reference signal is added, Bolero outperforms Scooby (0.38).

The reference signal is the ATAC signal at the test locus summed over the metacells of the dataset. Scooby and AlphaGenome 2 do not receive such a measurement. A benchmark on held-out DNA should state whether a model had access to readouts of the test locus through its cellular inputs [1]. Here signal-aware Bolero does.

Spearman correlation leads to the same conclusions.

## Unseen cell state

A test of unseen cell states needs a model that was trained with these states held out. On NeurIPS BMMC, no such model is public. Scooby trained a model with normoblasts held out, and Bolero trained 18 models with held-out cell states (Figure 2g–j of the preprint), but none of these weights are public.

Bolero's Hugging Face repository has five activity datasets (Table 2). Their control groups were used in training, and their stimulated groups were held out. Only Fear (Figure 4b) and Stress (Figure 4c) appear in the preprint. KA, MS and EE are not reported. With the released Bolero-10M, these stimulated groups are unseen cell states that we could test.

All five are mouse datasets. The published Scooby model was trained on human bone marrow only, and its cell embedding is specific to that dataset. AlphaGenome 2 can take new cells through its cell encoder, but only human cells. This section is therefore about Bolero alone.

| Dataset | Tissue | Experiment | Control group | Stimulated groups |
|---|---|---|---|---|
| KA | Hippocampal formation | Kainic acid injection, which induces intense neural activity | Buffer injection | 2 h after kainic acid |
| Fear | Hippocampal formation | Fear conditioning | Trap− (unlabelled cells) | Trap+ (engram cells, labelled because they were active during conditioning) |
| MS | Spinal cord | Mouse model of multiple sclerosis [13] | Control | Early, peak and late disease |
| EE | Hippocampal formation | Enriched environment | Control | 1 h and 6 h |
| Stress | Hippocampus | Restraint stress | Handling | 0, 15, 45 and 180 min after restraint |

*Table 2. The five mouse activity datasets in Bolero's data repository. Control groups were used to train Bolero-10M and stimulated groups were held out.*

In the preprint, Bolero predicts a stimulated state from the control. It keeps the control embedding and turns the AP-1 score up. For example, for the fear engram dataset, the preprint dials the AP-1 score from −1.5 to +8. We tested whether this prediction beats copying the control profile. We then changed the AP-1 score, the cell embedding and the reference signal one at a time to see how much each contributes.

### Ablations on KA, Fear and MS

Bolero's Hugging Face repository has the pseudobulks, metacells and group splits of all five datasets, but the preprint does not report results on the stimulated groups of KA, MS and EE.

In the repository, pseudobulks are not independent. Neighbouring pseudobulks, mostly of the same cell type, share metacells, and some mix metacells from control and stimulated samples. The preprint's Methods say that training pseudobulks were formed with “a maximum overlap of 0.1 between pseudobulks”. We dropped the mixed pseudobulks and kept only pseudobulks that share no metacell with any other.

We left out EE and Stress because, after this filtering, their stimulation effect does not replicate between two independent halves of the data.

We ran ablations on KA, Fear and MS. These use training-fold peaks, so the DNA was seen in training and only the cell state is new.

The authors publish a per-cell chromVAR score for each JASPAR motif [14], and we took the AP-1 motif (MA0478.2, the same motif the model uses). As Bolero was trained on AP-1 values that are z-scores across pseudobulks, we averaged this score over all cells in a pseudobulk and converted it to a z-score. The authors' own input file is not public, so this is what we reconstructed. For the fear engram dataset, the reconstructed scores are +0.70 for Trap+ and −0.31 for Trap− in the dentate gyrus, much smaller than the preprint's AP-1 setting of +8 against −1.5.

In the reconstructed setting, the model gets the stimulated pseudobulk's own reconstructed AP-1 score. In the shuffled setting, the same scores are permuted among pseudobulks within each dataset. The preprint only gives AP-1 settings for specific groups, not for each cell type, so in the random setting we drew one random AP-1 value per pseudobulk from the preprint's range of −3 to 8. For RNA with the control embedding, the shuffled and random values were set once per cell type and group, not once per pseudobulk. Bolero-10M has no AP-1 input at all.

We scored only high-coverage peaks and genes, those with at least 10 reads or UMIs on average. Below this, counting noise can dominate the profile.

The baseline copies the matched control profile without any model. The ceiling is the *r* between two random halves of each pseudobulk's metacells, corrected to full depth (Spearman–Brown, square root, mean of 100 splits).

![Prediction of stimulated cell states on KA, Fear and MS, for ATAC and RNA.](fig5_unseen_state.png "width=900 Prediction of stimulated cell states on KA, Fear and MS, for ATAC (top panel) and RNA (bottom panel). Light bars are without the reference signal (DNA-only mode) and dark bars are with it. The grey bar copies the matched control profile without any model, so it is the baseline to beat (dotted line). The red dashed line is the ceiling, how well the data agree with themselves. Moving left to right, the model gets more information about the stimulated state, first the control embedding, then the stimulated embedding. Each is run with Bolero-10M (no AP-1 input) and with the AP-1 model (Bolero-AP1-Score in the preprint) given reconstructed, shuffled or random AP-1 in the preprint's range. Coloured dots are the dataset means.")

For ATAC, AP-1 adds approximately nothing. Reconstructed, shuffled and random AP-1 give the same *r* (0.80, 0.79 and 0.78). Bolero-10M, which has no AP-1 input, also gives 0.80.

The reference signal helps in every setting. Only the stimulated embedding plus the reference signal beats copying the control (0.80 against 0.77, with a ceiling of 0.85). But the stimulated embedding comes from the measured stimulated cells, so the answer is already in the input.

For RNA, Bolero does not beat the copy-control baseline (0.85 at best against 0.88). Gene expression changes little after stimulation, so the control profile is already very close. The reference signal helps. The stimulated embedding helps a little (+0.01 without the reference signal, +0.02 with it). Again AP-1 adds approximately nothing, as reconstructed, shuffled and random AP-1 all give 0.85.

### On cell representation and encoder

We then explored the cell representation and the encoder output *e* of all cell types between the fear engram groups.

We used the fear engram dataset because it is the only one where the preprint's AP-1 dial can be reproduced exactly. Figure 4 of the preprint shows the dial on five datasets, fear engram, novel environment, stress, mouse visual experience and human visual experience. The last two have all their pseudobulks seen during training. For novel environment and stress, the input pseudobulk is defined, but the cells in the highest- and lowest-AP-1 groups are not published, and the preprint does not specify how they were split. For the fear engram dataset, the published cell metadata (sample, experimental group, subclass) defines the input and comparison groups exactly (24 h Trap− against Trap+).

Each dot is a metacell, and each panel highlights one cell type, with blue for its 24 h Trap− metacells and red for the “after” version over a grey background of all cell types. In the first two figures, red is that cell type's Trap+ metacells, and in the third it is the same Trap− metacells with AP-1 raised to +8.

**Cell embedding**

![](fear_embedding.png "width=900")

<br>

***e* of embedding**

![](fear_condition_vector.png "width=900")

<br>

***e* with AP-1 dial**

![](fear_ap1_dial.png "width=900")

<br>

*Cell-state representation in the fear engram dataset, on the first two principal components. Top, the Poisson MultiVI cell embedding. Middle, the condition vector e made from that embedding. Bottom, the condition vector e when only AP-1 is changed. Each dot is a metacell and each panel highlights one cell type over a grey background of all cell types. Blue is its 24 h Trap− metacells. Red is its Trap+ metacells (top and middle) or the same Trap− metacells with AP-1 raised to +8 (bottom).*

AP-1 only changes *e*. It moves every metacell by exactly the same vector regardless of cell type. The moving direction is almost orthogonal to PC1 and PC2.

The bar graph of normalised distances sums this up. Stimulation moves a cell type about half as far as its average distance to other cell types.

![Distances between cell-type centroids in the fear engram dataset.](fear_distance_summary.png "width=500 Distances between cell-type centroids in the fear engram dataset, in the Poisson MultiVI embedding and in the condition vector e. Blue is the mean distance from a cell type to the other cell types within Trap−. Red is the shift of the same cell type from Trap− to Trap+. Distances are divided by the overall standard deviation of the Trap− metacells and averaged over 11 cell types.")

The same pattern holds on KA, Fear and MS, that stimulation moves a cell type about half as far as its average distance to other cell types (0.40 to 0.63 of that distance).

## Limitations

The benchmark on unseen DNA uses one dataset, and every model saw all 21 cell types. It says nothing about unseen cell types.

AlphaGenome 2 is available through the API only and was trained on far more data than the other two models, so the comparison is not like for like. Its cell encoder also saw the scRNA-seq of NeurIPS BMMC.

No model was tuned for this benchmark.

Signal-aware Bolero receives a measurement of the test locus, which the other models do not.

Unseen cell states were tested on three mouse datasets with Bolero only. Two of the five released datasets were excluded because their stimulation effect did not replicate. These tests use DNA that was seen in training, so we did not test an unseen cell state together with unseen DNA.

## Conclusion

On held-out DNA of NeurIPS BMMC, Scooby and Bolero in DNA-only mode are tied. AlphaGenome 2 is ahead of both. With the reference signal, Bolero reaches AlphaGenome 2 on ATAC but not on RNA. Bolero's gain over Scooby could come from the reference signal.

On the stimulated states of KA, Fear and MS, copying the control is a strong baseline (0.77 for ATAC, 0.88 for RNA). For ATAC, Bolero beats it only with the stimulated cells' own embedding plus the reference signal. For RNA, Bolero does not beat it. Its AP-1 input adds almost nothing.

For future benchmarks of context-aware models, we suggest reporting deviation *r* next to across-peak and across-gene *r*, including the dataset-average and copy-control baselines, and stating what the model was given about the test locus and the test cell state.

## Code availability

The code for all analyses in this post is available at [https://github.com/originalhandsanitizer/context-aware-s2f-benchmark](https://github.com/originalhandsanitizer/context-aware-s2f-benchmark).

This benchmark was possible only because the authors released their code, model weights, data and tutorials, including unpublished datasets.

## References

1. Murphy, A., Aksu, E. D., Jessa, S., Rastogi, R., Kyaw, W., Wong, E., Brbić, M., Kundaje, A. & Koo, P. K. Modeling gene regulation across cellular contexts with deep learning. *Genomics × AI blog* (2026). [https://genomicsxai.github.io/blogs/2026-017/](https://genomicsxai.github.io/blogs/2026-017/)
2. Hingerl, J. C. et al. scooby: modeling multimodal genomic profiles from DNA sequence at single-cell resolution. *Nature Methods* (2025). [https://doi.org/10.1038/s41592-025-02854-5](https://doi.org/10.1038/s41592-025-02854-5)
3. Liu, H., Mao, S. et al. Predicting cell-state-specific gene regulation from DNA across species. *bioRxiv* (2026). [https://doi.org/10.64898/2026.10.19.760026](https://doi.org/10.64898/2026.10.19.760026)
4. Gayoso, A., Mottram, A., Karollus, A. et al. AlphaGenome 2 predicts regulatory activity and variant effects across cell states. *bioRxiv* (2026). [https://doi.org/10.64898/2026.11.11.765857](https://doi.org/10.64898/2026.11.11.765857)
5. Luecken, M. D. et al. A sandbox for prediction and integration of DNA, RNA, and proteins in single cells. *NeurIPS Datasets and Benchmarks* (2021). [https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/158f3069a435b314a80bdcb024f8e422-Abstract-round2.html](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/158f3069a435b314a80bdcb024f8e422-Abstract-round2.html)
6. Linder, J., Srivastava, D., Yuan, H., Agarwal, V. & Kelley, D. R. Predicting RNA-seq coverage from DNA sequence as a unifying model of gene regulation. *Nature Genetics* 57, 949–961 (2025). [https://doi.org/10.1038/s41588-024-02053-6](https://doi.org/10.1038/s41588-024-02053-6)
7. Hu, E. J. et al. LoRA: Low-Rank Adaptation of large language models. *ICLR* (2022). [https://arxiv.org/abs/2106.09685](https://arxiv.org/abs/2106.09685)
8. Hingerl, J. C., Karollus, A. & Gagneur, J. Flashzoi: an enhanced Borzoi for accelerated genomic analysis. *Bioinformatics* 41, btaf467 (2025). [https://doi.org/10.1093/bioinformatics/btaf467](https://doi.org/10.1093/bioinformatics/btaf467)
9. Ashuach, T. et al. MultiVI: deep generative model for the integration of multimodal data. *Nature Methods* 20, 1222–1231 (2023). [https://doi.org/10.1038/s41592-023-01909-9](https://doi.org/10.1038/s41592-023-01909-9)
10. Persad, S. et al. SEACells infers transcriptional and epigenomic cellular states from single-cell genomics data. *Nature Biotechnology* 41, 1746–1757 (2023). [https://doi.org/10.1038/s41587-023-01716-9](https://doi.org/10.1038/s41587-023-01716-9)
11. Schep, A. N., Wu, B., Buenrostro, J. D. & Greenleaf, W. J. chromVAR: inferring transcription-factor-associated accessibility from single-cell epigenomic data. *Nature Methods* 14, 975–978 (2017). [https://doi.org/10.1038/nmeth.4401](https://doi.org/10.1038/nmeth.4401)
12. Bolero code [https://github.com/liuhlab/bolero](https://github.com/liuhlab/bolero), model weights [https://huggingface.co/arcinstitute/bolero-models](https://huggingface.co/arcinstitute/bolero-models), data [https://huggingface.co/datasets/arcinstitute/bolero-data](https://huggingface.co/datasets/arcinstitute/bolero-data)
13. Multiple sclerosis mouse model dataset, GEO accession GSE250589.
14. Rauluseviciute, I. et al. JASPAR 2024: 20th anniversary of the open-access database of transcription factor binding profiles. *Nucleic Acids Research* 52, D174–D182 (2024). [https://doi.org/10.1093/nar/gkad1059](https://doi.org/10.1093/nar/gkad1059)
