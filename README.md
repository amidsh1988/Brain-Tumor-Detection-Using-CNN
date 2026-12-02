# Brain Tumor Detection in MRI Images Using CNN

A master's thesis research project on **binary brain MRI tumor classification**. The central contribution is a **custom convolutional neural network (CNN) designed and trained from scratch by the researcher** for this dataset. Three pretrained CNN architectures were then used through transfer learning as comparison baselines.

The purpose of the experiments was to evaluate the proposed custom CNN against established pretrained architectures on the same brain MRI classification task. Both notebooks download the same dataset source, but each notebook creates its own randomized train/validation/test split. Therefore, the saved notebook test metrics are not a strictly controlled head-to-head comparison on an identical held-out test set.

## Research design

The project follows two complementary experimental tracks:

### 1. Proposed model: custom CNN trained from scratch

A six-convolution-layer CNN was designed for this research and trained on the brain MRI dataset. Its convolutional feature extractor uses increasing filter counts (16, 32, 64, 128, 256 and 512), followed by a 1,024-unit dense layer, dropout, and a sigmoid output for binary classification.

This is the **researcher's own model** and the primary method proposed in the thesis. It is not a pretrained architecture and does not start from ImageNet weights.

Implementation: [`notebooks/01_custom_cnn_from_scratch.ipynb`](notebooks/01_custom_cnn_from_scratch.ipynb)

### 2. Comparison models: three pretrained CNN architectures

To compare the custom CNN with transfer-learning approaches, the thesis also evaluates these three pretrained architectures:

1. **ResNet-v2-152**
2. **Inception-v3**
3. **Inception-ResNet-v2**

These are pretrained architectures used as transfer-learning comparison models, not the original proposed CNN. In the supplied TensorFlow Hub notebook, the selected backbone provides image features and a task-specific classification head is trained for binary classification. In the saved Inception-v3 run, the pretrained feature extractor is frozen (`do_fine_tuning = False`), so only the added classification head is trained.

Implementation: [`notebooks/02_transfer_learning_pretrained_cnn.ipynb`](notebooks/02_transfer_learning_pretrained_cnn.ipynb)

The supplied transfer-learning notebook's TensorFlow Hub selector includes all three thesis architectures (`resnet_v2_152`, `inception_v3` and `inception_resnet_v2`). Its saved execution selected **Inception-v3**. The recorded test metrics in that notebook therefore belong only to the Inception-v3 run. Although the thesis reports results for ResNet-v2-152 and Inception-ResNet-v2, the supplied project files do not contain saved execution outputs or separate result logs for those two architectures. Selecting either model in the notebook would be a new experiment, not a reproduction of a saved run.

## Results reported in the thesis

The thesis abstract reports the following rounded accuracy comparison:

| Model | Role in the research | Accuracy reported in thesis abstract |
|---|---|---:|
| Custom CNN | Proposed model trained from scratch | 99% |
| ResNet-v2-152 | Pretrained comparison model | 98% |
| Inception-v3 | Pretrained comparison model | 98% |
| Inception-ResNet-v2 | Pretrained comparison model | 97% |

These values are transcribed from the thesis abstract. The thesis's experimental-results chapter also includes training/validation figures and a broader metrics table. Results from different sections should not be assumed to use identical splits or evaluation conditions.

## Metrics in the supplied notebook executions

The uploaded notebooks contain saved outputs from two runs:

| Notebook execution | Test accuracy | ROC-AUC | Test images |
|---|---:|---:|---:|
| Custom CNN trained from scratch | 96.90% | 0.9879 | 226 |
| Inception-v3 transfer-learning run | 98.67% | 0.9958 | 226 |

The saved outputs also show the following confusion matrices:

**Custom CNN**
```text
[[109   4]
 [  3 110]]
```

**Inception-v3**
```text
[[111   2]
 [  1 112]]
```

The notebook test metrics above are copied from the saved notebook outputs; they are not claimed to be a fresh reproduction. The abstract's rounded accuracy figures and the saved notebook test metrics are reported separately to avoid conflating them.

## Dataset and preprocessing

The notebooks use a brain MRI image dataset with two class folders:

- `no`: no tumor
- `yes`: tumor

The source archive contains 3,000 images: 1,500 in each class (`yes` and `no`). Images are resized to 299 × 299 pixels for the saved Custom CNN and Inception-v3 experiments, and pixel values are rescaled to [0, 1]. Data augmentation is disabled in the saved runs. The saved notebook outputs show 2,550 training images, 224 validation images and 226 test images (with 113 images from each class in the test set).

The split is randomized and the splitting function does not set a fixed random seed. Each notebook performs its own split; the two saved experiments should therefore not be interpreted as having been evaluated on an identical test set. A new run can produce a different split and different metrics. The thesis identifies the dataset with Ahmed Hamada's brain-tumor MRI dataset; the supplied notebooks download an archive using a Google Drive file ID. Verify the dataset's provenance, access permissions, license and terms of use before downloading or using it. The dataset itself is not redistributed in this repository.

## Repository structure

```text
Brain-Tumor-Detection-Using-CNN/
├── README.md
├── requirements.txt
├── .gitignore
├── CITATION.cff
├── notebooks/
│   ├── 01_custom_cnn_from_scratch.ipynb
│   └── 02_transfer_learning_pretrained_cnn.ipynb
├── docs/
│   └── research_summary.md
├── results/
│   └── README.md
└── assets/
    └── README.md
```

## Run the notebooks

The notebooks were originally developed for Google Colab.

1. Open the notebook in Google Colab.
2. Select a runtime (GPU acceleration is recommended, but not guaranteed to be available).
3. Run the cells in order.
4. Confirm that the dataset download works and that you are authorized to use the dataset.
5. For the transfer-learning notebook, select the desired TensorFlow Hub backbone. The saved run uses `inception_v3`; select `resnet_v2_152` or `inception_resnet_v2` only when conducting a separate comparison run and save its results separately.

The notebooks retain the original experiment approach while their explanatory text, comments and prediction examples have been cleaned up. The saved experiments used TensorFlow 2.7.0 and TensorFlow Hub 0.12.0 in the original Colab environment. Modern Colab environments may require dependency/API compatibility adjustments; the current notebooks have not been fully re-executed in a modern runtime as part of this repository review.

## Limitations and responsible use

- This is an academic image-classification experiment, not a clinically validated diagnostic system.
- The task is binary classification only. The models do not perform tumor localization, segmentation, grading or subtype diagnosis.
- The supplied material does not establish patient-level separation, duplicate-image checks or external clinical validation.
- High accuracy on this dataset must not be interpreted as evidence of clinical readiness.
- The repository does not include the full thesis PDF or patient images.

## Thesis metadata

See [`docs/research_summary.md`](docs/research_summary.md) for the thesis title, author, degree, institution and supervisor. The full thesis is intentionally not included; this repository provides metadata and a research summary only.

## Citation

See [`CITATION.cff`](CITATION.cff) for repository citation metadata.

## License

No software license has been selected for this repository. Until a license is added, standard copyright restrictions apply; do not assume that the code may be reused, modified or redistributed.
