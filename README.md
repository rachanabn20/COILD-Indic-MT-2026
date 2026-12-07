# COILD-INDIC-MT 2026
## Bridging Indian Languages Through Direct Neural Translation

**A dual-track exploration of low-resource Indic machine translation | ICON 2026**

<p align="center">
  <strong>TokenX</strong><br>
  Primary Track: Rank 2 Overall &nbsp;|&nbsp; Open Track: Rank 5 Overall
</p>

---

## Beyond English-Centric Translation

India's linguistic diversity presents a distinctive challenge for machine translation. While translation involving English has received considerable research attention, direct translation between Indian languages remains difficult, particularly when parallel resources are limited.

**COILD-INDIC-MT 2026** addresses this challenge through direct Indic-to-Indic translation across six language pairs and twelve translation directions.

This repository presents the systems developed by **TokenX** for the shared task at ICON 2026. Rather than relying on a single modelling strategy, our work investigates two complementary approaches:

- **Learning from the ground up:** a BART-based encoder-decoder model trained from scratch under the constrained track.
- **Building on pretrained linguistic knowledge:** an IndicTrans2-based translation system developed under the open track.

The two tracks provide an opportunity to examine how data constraints, model initialization, tokenization, and decoding strategies influence translation across Indian languages.

---

## 01. The Translation Landscape

The shared task covers six bidirectional language pairs:

| Language Pair | Translation Directions |
|---|---|
| Assamese ↔ Bodo | Assamese → Bodo, Bodo → Assamese |
| Kannada ↔ Malayalam | Kannada → Malayalam, Malayalam → Kannada |
| Bengali ↔ Odia | Bengali → Odia, Odia → Bengali |
| Gujarati ↔ Marathi | Gujarati → Marathi, Marathi → Gujarati |
| Dogri ↔ Punjabi | Dogri → Punjabi, Punjabi → Dogri |
| Urdu ↔ Sindhi | Urdu → Sindhi, Sindhi → Urdu |

These language pairs introduce challenges involving script variation, morphological complexity, lexical differences, limited parallel resources, and direction-dependent translation quality.

For the official task definition and dataset information, visit the [COILD-INDIC-MT website](https://coildsharedtask.github.io/home/).

---

## 02. Two Tracks, Two Learning Paradigms

Our participation explores two distinct approaches to the same multilingual translation problem.

<details>
<summary><strong>Track A | Primary: Learning Without Pretrained Translation Models</strong></summary>

The Primary track follows the constrained setting, in which the translation model is trained from scratch using the data permitted by the organizers.

**Core architecture:** BART-based encoder-decoder model  
**Tokenization:** SentencePiece

The experiments investigate:

- SentencePiece tokenization configurations, including vocabulary-size variations.
- BART-based encoder-decoder configurations.
- Model capacity and training hyperparameters.
- Learning-rate scheduling and regularization.
- Validation-based checkpoint selection.
- Beam-search decoding and length-penalty tuning.

The objective is to investigate how a translation model can learn direct mappings between Indic languages when pretrained translation knowledge is unavailable.

</details>

<details>
<summary><strong>Track B | Open: Adapting Pretrained Multilingual Knowledge</strong></summary>

The Open track allows pretrained models and additional permitted resources.

**Primary model family:** IndicTrans2-Indic-Indic 320M

The experimental pipeline also includes NLLB-200 Distilled 600M and LoRA-based experimentation.

The principal investigations include:

- Fine-tuning pretrained Indic translation models.
- Comparing model configurations and training strategies.
- Adapting pretrained representations to individual translation directions.
- Generating multiple translation candidates through beam search.
- Exploring candidate-level ensemble selection.

The submitted open-track systems primarily use IndicTrans2-320M configurations.

</details>

---

## 03. From Parallel Sentences to Translated Output

The implementation follows a modular workflow, connecting data preparation, model development, translation generation, and evaluation.

```text
           ORGANIZER-PROVIDED PARALLEL DATA
                         |
                         v
               DATA PREPARATION
          Unicode normalization and cleaning
          Length filtering and deduplication
                         |
                         v
             LANGUAGE-PAIR PREPARATION
             Twelve translation directions
                         |
              +----------+----------+
              |                     |
              v                     v
       PRIMARY TRACK            OPEN TRACK
       BART from scratch        IndicTrans2
       SentencePiece            Pretrained models
              |                     |
              v                     v
         MODEL TRAINING        MODEL ADAPTATION
              |                     |
              +----------+----------+
                         |
                         v
                 TRANSLATION DECODING
                  Beam search and tuning
                         |
                         v
             CANDIDATE GENERATION
                         |
                         v
            CANDIDATE SELECTION
             MBR-based experimentation
                         |
                         v
                 EVALUATION
             BLEU | chrF | chrF++ | TER
                         |
                         v
               SUBMISSION GENERATION
```

### 3.1 Data preparation

Parallel sentence pairs are prepared independently for each language pair and translation direction.

The preprocessing pipeline includes:

- Unicode NFC normalization.
- Control-character and redundant-whitespace handling.
- Empty and invalid text filtering.
- Replacement-character detection.
- Alphabetic-content validation.
- Extreme source-target length-ratio filtering.
- Excessively long sentence-pair filtering.
- Duplicate parallel-pair removal.

Script-sensitive processing is considered where the language representation requires it.

### 3.2 Model development

Each translation direction is handled through the corresponding model configuration and data preparation procedure.

The training pipeline supports:

- Reproducible random seeds.
- Mixed-precision computation where supported.
- Gradient accumulation.
- Learning-rate scheduling.
- Gradient checkpointing where applicable.
- Checkpoint saving and resumption.
- Early stopping.
- GPU memory management.

Validation results guide model selection and configuration decisions.

### 3.3 Decoding and candidate selection

Beam search is used to generate translation hypotheses, with configurable beam sizes and length penalties.

Beyond selecting a single model output, the implementation explores candidate-level selection. Candidate translations from selected systems are pooled and evaluated using a Minimum Bayes Risk (MBR) selection strategy based on sentence-level chrF similarity.

This provides an additional mechanism for comparing alternative translations rather than relying exclusively on one model's highest-scoring hypothesis.

---

## 04. Evaluation: Measuring Translation Quality

Translation quality is examined using complementary evaluation metrics.

| Metric | Evaluation perspective |
|---|---|
| BLEU | N-gram precision with a brevity penalty |
| chrF | Character n-gram similarity |
| chrF++ | Character and word-level similarity |
| TER | Translation edit distance |

The notebook supports direction-wise evaluation, pair-level summaries, experiment comparisons, and submission preparation.

**Evaluation protocol:** Internal development metrics are used for experimentation and model selection. Official shared-task results are reported separately in the results section.

---

## 05. Shared Task Performance

<box>
  <title size="2xl" color="success" tabularNums>Rank 2</title>
  **Primary Track | Overall**
  <text color="secondary" size="sm">First place in four translation directions and second place in the remaining eight.</text>
  <divider color="subtle"/>
  <title size="2xl" color="success" tabularNums>Rank 5</title>
  **Open Track | Overall**
  <text color="secondary" size="sm">IndicTrans2-based translation systems.</text>
</box>

| Evaluation Track | Main Approach | Official Overall Rank |
|---|---|:---:|
| Primary | BART trained from scratch with SentencePiece | **2** |
| Open | IndicTrans2-320M-based systems | **5** |

The Primary track result demonstrates the effectiveness of a from-scratch approach within the constrained shared-task setting. Its direction-wise performance includes four first-place and eight second-place finishes.

The Open track explores the use of pretrained Indic translation representations for direct translation across the participating language pairs.

For the official leaderboard and complete shared-task results, refer to the [organizers' website](https://coildsharedtask.github.io/home/).

*The rankings above refer to the official shared-task results, not internal validation scores.*

---

## 06. Repository at a Glance

```text
COILD-Indic-MT-2026/
│
├── README.md
│
└── coild_pipeline_v2.ipynb
```

| Component | Role |
|---|---|
| `coild_pipeline_v2.ipynb` | Main experimental notebook covering data preparation, model configurations, training, validation, decoding, candidate selection, and submission generation. |
| `README.md` | Project documentation and system overview. |

The notebook is the primary implementation artifact for the experiments described here.

---

## 07. Reproducing the Experiments

### Environment and dependencies

The implementation is based on the Python and PyTorch ecosystem, with the following principal libraries:

- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- SentencePiece
- IndicTransToolkit
- SacreBLEU
- NumPy
- Pandas
- PyArrow
- tqdm

### Execution workflow

1. Clone this repository.
2. Open `coild_pipeline_v2.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required dependencies.
4. Obtain the official shared-task datasets through the organizers' prescribed access procedure.
5. Configure the dataset and output paths.
6. Select the intended evaluation track and translation directions.
7. Execute the corresponding notebook sections.
8. Review the validation outputs and generated submission files.

The training data is not redistributed through this repository. Users should obtain it from the official shared-task source and follow the applicable usage conditions.

**Track compliance is essential:** the Primary track must remain within the organizers' constrained data and model requirements. Pretrained models and additional resources are used only in the Open track.

---

## 08. Research Considerations

The experiments highlight several issues relevant to low-resource Indic machine translation:

- **Resource imbalance:** Parallel data availability differs across language pairs.
- **Script diversity:** Tokenization and text normalization must account for different writing systems.
- **Directional variation:** Translation quality may differ between the two directions of the same language pair.
- **Model initialization:** Training from scratch and adapting pretrained models represent different resource assumptions.
- **Candidate diversity:** Alternative translation hypotheses can provide useful choices during candidate-level selection.
- **Computational constraints:** Training and inference configurations must account for available hardware resources.

These considerations motivate evaluating each translation direction independently in addition to reporting aggregate performance.

---

## 09. Acknowledgements

We thank the COILD-INDIC-MT organizing committee and the ICON 2026 organizers for providing the shared-task framework, parallel translation resources, and evaluation infrastructure.

We acknowledge the open-source communities and contributors behind PyTorch, Hugging Face Transformers, IndicTrans2, SentencePiece, and SacreBLEU, whose tools supported the development and evaluation of these systems.

---

## 10. References and Further Reading

1. [COILD-INDIC-MT 2026: Official Shared Task](https://coildsharedtask.github.io/home/)
2. [IndicTrans2: AI4Bharat](https://github.com/AI4Bharat/IndicTrans2)
3. [NLLB: No Language Left Behind](https://github.com/facebookresearch/fairseq/tree/nllb)

---

## Citation

For reference to the TokenX shared-task system, cite the corresponding system description paper:

**TokenX.** *Neural Machine Translation for Low-Resource Indian Languages.* COILD-INDIC-MT 2026 Shared Task, ICON 2026. Paper ID: 508.

Please consult the official shared-task website for the final publication details.

---

## Project Information

| Field | Details |
|---|---|
| Project | COILD-INDIC-MT 2026 |
| Research area | Indic Machine Translation |
| Shared task | ICON 2026 |
| Team | TokenX |
| Primary track | Rank 2 |
| Open track | Rank 5 |
| Implementation | Python, PyTorch, Transformers |
| Main artifact | `coild_pipeline_v2.ipynb` |

**Repository:** [rachanabn20/COILD-Indic-MT-2026](https://github.com/rachanabn20/COILD-Indic-MT-2026)

**Official shared task:** [COILD-INDIC-MT](https://coildsharedtask.github.io/home/)

*Advancing direct translation across Indian languages, one language pair at a time.*
