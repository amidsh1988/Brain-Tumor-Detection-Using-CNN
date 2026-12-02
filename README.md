# Brain Tumor Detection Using Convolutional Neural Networks

A research project accompanying the M.Sc. thesis **“Brain Tumor Detection in MRI Images Using Convolutional Neural Networks.”** The project investigates binary classification of brain MRI images into the `tumor` (`yes`) and `no_tumor` (`no`) classes.

The repository preserves the original research notebooks. The notebooks have been renamed and organized for clarity; their model code and recorded experiment outputs have not been rewritten.

## Research overview

The thesis investigates a CNN-based approach to brain MRI image classification and compares a CNN trained from scratch with transfer learning using pretrained image feature extractors.

The thesis compares the proposed CNN with **three pretrained architectures** using transfer learning:

1. **ResNet-v2-152**
2. **Inception-v3**
3. **Inception-ResNet-v2**

The thesis abstract reports accuracy figures of 98% for ResNet-v2-152, 98% for Inception-v3 and 97% for Inception-ResNet-v2, compared with 99% for the proposed CNN. These are figures reported by the thesis and are not independently reproduced by the supplied notebooks.

Two experiment notebooks are included:

| Notebook | Experiment | Recorded test accuracy | Recorded ROC-AUC |
|---|---|---:|---:|
| `01_custom_cnn.ipynb` | CNN trained from scratch | 96.90% | 0.9879 |
| `02_transfer_learning_inception_v3.ipynb` | TensorFlow Hub Inception-v3 feature extractor with a task-specific classifier | 98.67% | 0.9958 |

**Important:** These values are taken from the saved outputs in the uploaded notebooks. They are not claims of independently reproduced results. The thesis abstract reports different rounded/comparative results; consult the original experimental setup before treating the thesis and notebook figures as directly comparable.

## Repository structure

```text
Brain-Tumor-Detection-Using-CNN/
├── README.md
├── requirements.txt
├── .gitignore
├── CITATION.cff
├── notebooks/
│   ├── 01_custom_cnn.ipynb
│   └── 02_transfer_learning_inception_v3.ipynb
├── docs/
│   └── research_summary.md
├── results/
│   └── README.md
└── assets/
    └── README.md
```

## Experiments

### 1. CNN trained from scratch

The first notebook defines and trains a sequential convolutional neural network. Its active model path uses convolutional layers with increasing filter counts (16, 32, 64, 128, 256 and 512), ReLU activations, max-pooling, and a binary classification output. The notebook also contains helper functions for residual blocks, but those blocks are commented out in the active model definition.

Recorded test evaluation:
- Test accuracy: **0.9690**
- ROC-AUC: **0.9879**
- Test samples: **226**
- Confusion matrix (as printed in the notebook): `[[109, 4], [3, 110]]`

### 2. Transfer learning with pretrained architectures

The thesis compares three pretrained CNN architectures:

- **ResNet-v2-152** — a 152-layer residual network.
- **Inception-v3** — an Inception-family convolutional architecture.
- **Inception-ResNet-v2** — combines Inception modules with residual connections.

The supplied transfer-learning notebook implements **Inception-v3** using the TensorFlow Hub feature-vector module (`inception_v3/feature_vector/5`). The feature extractor is configured as non-trainable (`do_fine_tuning = False`); a task-specific classifier is placed on top and trained for binary classification.

The thesis also reports experiments with ResNet-v2-152 and Inception-ResNet-v2, but separate runnable notebooks for those two architectures were not among the files supplied for this repository. They are documented as thesis experiments, not as runnable implementations included here.

Recorded test evaluation:
- Test accuracy: **0.9867**
- ROC-AUC: **0.9958**
- Test samples: **226**
- Confusion matrix (as printed in the notebook): `[[111, 2], [1, 112]]`

### Pretrained-model accuracy reported in the thesis abstract

| Architecture | Thesis-reported accuracy |
|---|---:|
| ResNet-v2-152 | 98% |
| Inception-v3 | 98% |
| Inception-ResNet-v2 | 97% |
| Proposed custom CNN | 99% |

These rounded figures are transcribed from the thesis abstract. The thesis's experimental-results chapter also includes training/validation results and a broader evaluation table; these figures should not be assumed to represent the same evaluation split as the saved notebook test metrics.

## Dataset and preprocessing

The notebooks download a brain-tumor image archive from a Google Drive file ID embedded in the original code. The archive is expected to contain `yes` and `no` image folders.

The notebooks:
- discard zero-length files;
- randomly split each class into training, validation and test subsets;
- resize images to **299 × 299** pixels;
- rescale pixel values by `1./255`;
- use binary class labels (`no`, `yes`).

The saved notebook outputs show 3,000 images in total before splitting, with 2,550 training images, 224 validation images and 226 test images.

**Reproducibility note:** the split uses Python's random sampling without a fixed random seed in the split function. Consequently, a fresh run may produce different subsets and different metrics. The original notebooks are retained unchanged; this repository does not claim deterministic reproduction.

**Dataset note:** the dataset is not redistributed in this repository. Users must verify the dataset's source, license, terms of use and continued availability before downloading or using it. The Google Drive download reference in the original notebooks may no longer be available.

## Run in Google Colab

The notebooks were authored for a Google Colab workflow.

1. Clone or download this repository.
2. Open either notebook in Google Colab.
3. Select a runtime with GPU acceleration if available.
4. Review the dataset download cell and verify that the dataset source is still accessible and permitted for your use.
5. Run the notebook cells in order.

The notebooks contain environment-specific paths and legacy package/API usage. A modern Colab runtime may require dependency or code compatibility adjustments. Such adjustments have intentionally not been applied to the original notebooks in this repository.

## Dependencies

The transfer-learning notebook records TensorFlow **2.7.0** and TensorFlow Hub **0.12.0**. See `requirements.txt` for a starting point. These are historical notebook dependencies, not a guarantee that the notebooks will run unchanged in current environments.

## Scope and limitations

- This is an academic image-classification experiment, not a clinically validated diagnostic system.
- The task is binary classification (`yes` vs. `no`); the notebooks do not provide tumor localization, segmentation, grading or subtype diagnosis.
- The saved outputs are reported as recorded, and have not been independently re-evaluated.
- The dataset provenance, patient-level separation, duplicate-image overlap and external validation have not been established by the supplied files.
- High accuracy on this dataset should not be interpreted as evidence of clinical performance.

## Thesis information

See [`docs/research_summary.md`](docs/research_summary.md) for bibliographic metadata and a concise description of the thesis. The full thesis PDF is intentionally not included in this repository; the project page provides metadata rather than redistributing the thesis.

## Citation

If you use or refer to this repository, cite it using the metadata in [`CITATION.cff`](CITATION.cff). The thesis details are provided for identification; no DOI or publication URL has been supplied.

## License

No software license has been selected for this repository yet. Until a license is added, the default copyright restrictions apply; do not assume that the code may be reused, modified or redistributed.
