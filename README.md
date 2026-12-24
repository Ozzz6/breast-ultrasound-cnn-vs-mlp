# Breast Ultrasound Classification: CNN vs MLP

**Özlem Molu | CENG 599 — Generative AI for Interdisciplinary Research | İzmir Institute of Technology (Fall 2026–2027)**

## Research question

Does a convolutional neural network exploit spatial structure more effectively than a flattened-image multilayer perceptron at comparable model capacity?

This study uses BreastMNIST (MedMNIST v2), a 28 × 28 grayscale ultrasound dataset for malignant versus normal/benign classification. Official train, validation and test partitions are retained. The comparison evaluates CNN inductive bias, model size and computational cost rather than proposing a diagnostic system.

## Methods

- Flattened-image MLP (108,866 parameters) and small CNN (16/32 filters, 105,394 parameters).
- Three seeds (42, 7, 2026) with identical training conditions and validation-based early stopping.
- CNN filter-count ablation: 8/16, 16/32, 32/64.
- Accuracy, Macro-F1, AUROC, malignant-class sensitivity, specificity and timing.

## Recorded results (mean across three seeds)

| Model | Accuracy | Macro-F1 | ROC-AUC | Malignant sensitivity |
|---|---:|---:|---:|---:|
| Flattened-image MLP | 0.8141 | 0.7257 | 0.8352 | 0.4603 |
| CNN (16/32) | 0.8397 | 0.7873 | 0.8664 | 0.6349 |

The reference CNN improved the average Macro-F1 and malignant-class sensitivity, reaching comparable parameter count with greater computational cost. The wider CNN reached mean Macro-F1 0.7990 and ROC-AUC 0.8888; the result is descriptive rather than proof of superiority.

![Learning curves](results/figures/learning_curves.png)

[CNN architecture](results/figures/cnn_architecture.png) · [ROC curves](results/figures/roc_curves.png) · [Filter ablation](results/figures/filter_ablation.png)

**Study-specific limits:** Small, downsampled images and a limited dataset restrict clinical generalization. The official test split was used for reported comparisons, not external validation.

## Repository structure

```text
data/          # sources, download instructions and fingerprints (inputs excluded)
notebooks/     # breastmnist_cnn_vs_mlp.ipynb
results/       # recorded aggregate metrics and figures
requirements.txt
README.md
```

## Data and running the project

See [data/README.md](data/README.md) for exact dataset and model references, download links, expected filenames and original file hashes.
The recorded environment used Python 3.13.11, Windows and CPU-based PyTorch. The provided requirements retain the original recorded pins; install them in an isolated environment. Compatibility with every newer platform is not verified.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open the notebook from `notebooks/`, restart the kernel and run cells in order. Input files are discovered in the project's `data/` directory, and regenerated outputs are written under `local_outputs/` (ignored by Git).

## Reproducibility and limitations

These are recorded results from the original course research experiments. Running the notebooks repeats an already evaluated partition and does not create a new independent test. The portfolio preparation did not retrain the models or re-run the entire benchmark. This is an educational research project, not a clinically validated decision system.

The saved notebook outputs were cleared to avoid distributing raw data, identifiers, article text, predictions and transient execution logs. The `results/` directory contains selected original aggregate results and figures; generated outputs are kept separate. Do not commit locally generated row-level data, raw model responses, or credentials.

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) were used in the original work for code development, debugging, experimental workflow organization, and report drafting/editing. Numerical results came from the recorded experiments on real datasets. AI assistance was also used to prepare this portfolio edition.

## References

- Yang et al. (2023). MedMNIST v2: A large-scale lightweight benchmark for 2D and 3D biomedical image classification. [Scientific Data](https://doi.org/10.1038/s41597-022-01721-8).
- Al-Dhabyani et al. (2020). Dataset of breast ultrasound images. [Data in Brief](https://doi.org/10.1016/j.dib.2019.104863).
