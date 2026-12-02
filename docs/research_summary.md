# Thesis metadata and research summary

## Bibliographic information

- **Thesis title:** Brain Tumor Detection in MRI Images Using Convolutional Neural Networks
- **Author:** Seyed Amid Seyedhashemi
- **Degree:** M.Sc. in Information Technology
- **Institution:** Islamic Azad University, Kashan Branch
- **Faculty:** Computer Faculty
- **Supervisor:** Dr. Mehdi Esmaeili
- **Date shown in the thesis:** Winter 1400 (Persian calendar)

## Research objective

The thesis investigates binary classification of brain MRI images into tumor and non-tumor categories using convolutional neural networks.

## Proposed method

The main contribution is a custom six-convolution-layer CNN designed and trained from scratch by the researcher on the brain MRI dataset. This custom model is the proposed method in the thesis.

## Transfer-learning comparison

The proposed CNN is compared with three pretrained architectures:

1. ResNet-v2-152
2. Inception-v3
3. Inception-ResNet-v2

The supplied TensorFlow Hub notebook contains a model selector supporting these architectures. Its saved execution selected Inception-v3. The supplied files do not contain separate saved execution outputs for ResNet-v2-152 and Inception-ResNet-v2.

## Reported thesis abstract results

The thesis abstract reports 99% accuracy for the proposed custom CNN, 98% for ResNet-v2-152, 98% for Inception-v3 and 97% for Inception-ResNet-v2.

The saved notebook outputs separately report 96.90% test accuracy for the custom CNN and 98.67% for the Inception-v3 transfer-learning run. These are distinct reported results and should not be conflated.

## Repository contents

- `01_custom_cnn_from_scratch.ipynb`: the researcher's custom CNN training and evaluation workflow.
- `02_transfer_learning_pretrained_cnn.ipynb`: TensorFlow Hub transfer-learning workflow with a selector for pretrained CNN backbones.

The full thesis PDF is not included. This document provides metadata and a concise research summary only.
