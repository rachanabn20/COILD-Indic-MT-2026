# COILD-INDIC-MT 2026: Direct Neural Machine Translation for Indian Languages

This repository contains the experimental pipeline developed by **TokenX** for the **COILD-INDIC-MT 2026 Shared Task at ICON 2026**. The work investigates direct neural machine translation between neighbouring Indian languages across six bidirectional language pairs, covering twelve translation directions.

The central objective is to develop Indic-to-Indic translation systems without relying on an intermediate pivot language such as English or Hindi. Two complementary approaches were explored: a constrained neural translation system trained from scratch and an open-track system built around a pretrained Indic machine translation model.

**Team:** TokenX  
**System description paper:** *TokenX: Neural Machine Translation for Low-Resource Indian Languages*  
**Paper ID:** 508  
**Shared Task:** COILD-INDIC-MT, ICON 2026

---

## 1. Shared Task Overview

COILD-INDIC-MT focuses on direct translation between six bidirectional language pairs:

| No. | Language Pair | Language Family |
|:---:|---|---|
| 1 | Assamese ↔ Bodo | Indo-Aryan ↔ Tibeto-Burman |
| 2 | Kannada ↔ Malayalam | Dravidian |
| 3 | Bengali ↔ Odia | Indo-Aryan |
| 4 | Gujarati ↔ Marathi | Indo-Aryan |
| 5 | Dogri ↔ Punjabi | Indo-Aryan |
| 6 | Urdu ↔ Sindhi | Indo-Aryan |

The task covers twelve translation directions and multiple writing systems, presenting challenges associated with limited parallel data, morphological variation, script diversity, and differences in lexical and syntactic structure.

The organizers provide training and development data for all language pairs. The test set contains source sentences, while the corresponding reference translations remain hidden for final evaluation.

For the complete task description, language-pair definitions, and dataset information, refer to the [official COILD-INDIC-MT website](https://coildsharedtask.github.io/home/).

---

## 2. System Design

The TokenX submission explores two complementary approaches under the shared task's two evaluation tracks.

### Track 1: Primary (Constrained)

The constrained track requires systems to be developed from scratch using only the data released by the organizers. No pretrained translation models or external training resources are permitted.

The approach uses a **BART-based encoder-decoder architecture trained from scratch**, with SentencePiece tokenization adapted to the language pairs.

The experimental configurations investigate:

- Unigram and BPE-based SentencePiece tokenization.
- Different vocabulary sizes.
- Encoder-decoder configurations with varied model dimensions.
- Training configurations involving learning rate, dropout, and regularization.
- Validation-based checkpoint selection and early stopping.
- Beam-search decoding and length-penalty tuning.

The implementation includes multiple scratch-model configurations to examine the effect of tokenization and model capacity under the constrained-data setting.

### Track 2: Open (Unconstrained)

The open track permits the use of publicly available pretrained models and additional resources.

The primary model family explored in this track is **IndicTrans2-Indic-Indic 320M**. The pipeline also includes support for NLLB-200 Distilled 600M and LoRA-based experimentation.

The principal configurations include:

- Fine-tuning IndicTrans2-Indic-Indic 320M.
- Comparing standard and tuned training configurations.
- Exploring pretrained-model adaptation strategies.
- Generating multiple translation candidates through beam search.
- Evaluating candidate-level ensemble strategies.

The submitted open-track systems primarily use IndicTrans2-320M configurations.

---

## 3. Translation Pipeline

The implementation is organized as a modular pipeline covering data preparation, model training, validation, decoding, and submission generation.

### 3.1 Data Preparation

The pipeline loads the organizer-provided parallel data and prepares it independently for each language pair.

The preprocessing operations include:

1. Unicode NFC normalization.
2. Removal of control characters and redundant whitespace.
3. Handling of empty or invalid text entries.
4. Filtering of examples containing replacement characters.
5. Removal of examples without valid alphabetic content.
6. Filtering of extreme source-target length ratios.
7. Removal of excessively long sentence pairs.
8. Duplicate parallel-pair removal.

The data preparation stage also identifies the observed writing system for each language. This is particularly relevant for languages such as Sindhi, for which script selection affects language-code handling during model inference.

### 3.2 Training and Validation

Training examples are prepared separately for each translation direction. The pipeline creates internal training, early-stopping, calibration, and held-out validation subsets.

Model selection is performed using validation performance. The test references are not available to the system during development.

The training implementation includes:

- Reproducible random seed configuration.
- Gradient accumulation and mixed-precision computation where supported.
- Learning-rate scheduling.
- Gradient checkpointing where applicable.
- Checkpoint saving and resumption.
- Early stopping.
- GPU memory management and batch-size handling.

### 3.3 Translation and Decoding

The inference pipeline generates translation candidates using beam search. It supports configurable beam sizes, multiple candidate outputs, and length-penalty settings.

For the constrained track, length-penalty tuning is included in the validation workflow. For the open track, the model-specific decoding and post-processing procedures are applied before submission generation.

### 3.4 Candidate Selection and Ensembling

The pipeline evaluates individual model outputs and explores candidate-level ensemble selection.

For ensemble construction, candidate translations from selected systems are pooled. The implementation combines model-based candidate scores with Minimum Bayes Risk (MBR) selection using sentence-level chrF similarity.

The resulting candidate-selection strategy is evaluated on the calibration and held-out development subsets before being used to prepare submission runs.

---

## 4. Evaluation

The pipeline supports the following machine translation evaluation metrics:

| Metric | Purpose |
|---|---|
| BLEU | Measures n-gram precision with a brevity penalty. |
| chrF | Evaluates character n-gram similarity. |
| chrF++ | Extends character-based evaluation with word-level information. |
| TER | Estimates the number of edits required to transform a hypothesis into a reference. |

The notebook records individual experiment results, direction-wise evaluation matrices, pair-level averages, and primary-run summaries.

**Important:** Development-set metrics generated by the notebook are internal evaluation results. They should not be interpreted as official test-set scores.

---

## 5. Shared Task Results

TokenX participated in both evaluation tracks.

| Track | System approach | Overall result |
|---|---|---|
| Primary (Constrained) | BART-based model trained from scratch with SentencePiece tokenization | **Rank 2 overall** |
| Open (Unconstrained) | IndicTrans2-320M-based translation systems | **Rank 5 overall** |

In the Primary track, TokenX achieved first place in four translation directions and second place in the remaining eight directions.

These rankings refer to the official shared-task results. For the complete leaderboard and direction-wise rankings, consult the [official results page](https://coildsharedtask.github.io/home/).

---

## 6. Repository Structure

```text
COILD-Indic-MT-2026/
│
├── README.md
│
└── coild_pipeline_v2.ipynb
```

| File | Description |
|---|---|
| `coild_pipeline_v2.ipynb` | Main implementation containing data preparation, model configurations, training, validation, decoding, candidate selection, and submission generation. |
| `README.md` | Project overview, methodology, evaluation approach, and shared-task results. |

The notebook contains the main experimental workflow for both evaluation tracks.

---

## 7. Reproducibility and Execution

### Requirements

The implementation uses Python and the PyTorch-based machine learning ecosystem.

The principal dependencies include:

- Python
- PyTorch
- Transformers
- Hugging Face Datasets
- SentencePiece
- IndicTransToolkit
- SacreBLEU
- NumPy
- Pandas
- PyArrow
- tqdm

The notebook records the execution environment and software versions as part of its reproducibility workflow.

### Execution

1. Clone the repository.
2. Open `coild_pipeline_v2.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required dependencies.
4. Obtain the organizer-provided datasets through the official registration and access procedure.
5. Configure the local dataset paths.
6. Select the required evaluation track and language pairs.
7. Execute the notebook cells in sequence.
8. Inspect the validation results and generated submission files.

The dataset is not redistributed in this repository. Access to the official data is subject to the organizers' registration and data usage policy.

**Track-specific resource restrictions must be maintained during reproduction.** The constrained track must use only organizer-provided data and models trained from scratch. External pretrained models or additional datasets belong exclusively to the open track.

---

## 8. Limitations and Considerations

The experiments address several practical challenges in low-resource Indic machine translation:

- Limited parallel training examples for certain language pairs.
- Differences in script representation and tokenizer coverage.
- Variation in linguistic relatedness across language pairs.
- Computational constraints when training models from scratch.
- Differences in pretrained-model support across languages.
- Translation quality variation between directions within the same language pair.

The performance of a translation system may vary substantially across language pairs. Consequently, aggregate results should be considered alongside direction-wise evaluation.

---

## 9. Acknowledgements

We acknowledge the COIL-D project and the COILD-INDIC-MT organizing committee for providing the shared-task framework, multilingual parallel data, evaluation infrastructure, and opportunity to investigate direct machine translation between Indian languages.

We also acknowledge the ICON 2026 shared-task organizers and the open-source communities behind PyTorch, Hugging Face Transformers, IndicTrans2, SentencePiece, and SacreBLEU.

---

## 10. References and Resources

- **Official shared-task website:** https://coildsharedtask.github.io/home/
- **Official task description and dataset information:** https://coildsharedtask.github.io/home/
- **Official results and rankings:** https://coildsharedtask.github.io/home/
- **IndicTrans2:** https://github.com/AI4Bharat/IndicTrans2
- **NLLB:** https://github.com/facebookresearch/fairseq/tree/nllb

---

## Citation

If you use this implementation or refer to the TokenX system, please cite the system description paper:

**TokenX: Neural Machine Translation for Low-Resource Indian Languages.** COILD-INDIC-MT 2026 Shared Task at ICON 2026. Paper ID 508.

For the complete publication details, please refer to the accepted-paper listing on the [official shared-task website](https://coildsharedtask.github.io/home/).

---

**Repository:** https://github.com/rachanabn20/COILD-Indic-MT-2026  
**Shared Task:** COILD-INDIC-MT 2026  
**Team:** TokenX
