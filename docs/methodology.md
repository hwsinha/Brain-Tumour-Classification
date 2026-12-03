
# Project Methodology

## 1. Introduction

This project explores multi-class brain tumour classification using MRI images and deep learning. The methodology uses transfer learning with a pretrained VGG16 architecture.

## 2. Dataset Preparation

The dataset is organized into separate training and testing directories, with four categories:

- No Tumor
- Glioma
- Meningioma
- Pituitary

Image paths and their corresponding labels are collected from the directory structure.

The training dataset is shuffled and divided into training and validation subsets using an 85:15 split with stratification.

The testing dataset is maintained separately for model evaluation.

## 3. Image Preprocessing

The original implementation performs the following operations:

- Resizes images to 128 × 128 pixels.
- Applies random brightness adjustments.
- Applies random contrast adjustments.
- Normalizes pixel values to the range [0, 1].
- Converts categorical labels into numerical representations.

Images are processed using a batch-based data generator.

## 4. Transfer Learning

VGG16 pretrained on ImageNet is used as the feature extraction backbone.

Most pretrained layers are frozen, while the last three layers are made trainable for fine-tuning.

A custom classification head is added:

1. Flatten layer
2. Dropout (0.3)
3. Dense layer (128 neurons, ReLU)
4. Dropout (0.2)
5. Dense output layer (4 neurons, Softmax)

## 5. Model Training

The model is compiled using:

- Optimizer: Adam
- Learning rate: 0.0001
- Loss: Sparse Categorical Crossentropy
- Metric: Sparse Categorical Accuracy

Training uses mini-batches with a batch size of 20 and a maximum of 20 epochs.

Early stopping monitors validation accuracy with a patience of three epochs. Model checkpointing saves the best validation-performing model.

## 6. Model Evaluation

The original notebook includes the following evaluation techniques:

- Classification report
- Confusion matrix
- Class-wise ROC curves
- Area Under the Curve (AUC)

These methods provide different perspectives on multi-class classification performance.

## 7. Prediction Demonstration

A prediction function is implemented to accept an individual MRI image and display:

- Predicted classification category
- Prediction confidence percentage
- Original MRI image

## 8. Limitations and Reproducibility

The original dataset and trained model weights are currently unavailable.

Consequently, the original experiment cannot presently be reproduced or independently validated.

The original implementation also has areas that could be improved in a future version:

- Use consistent class-index mappings.
- Avoid random augmentation during test evaluation.
- Apply preprocessing appropriate to the pretrained VGG16 model.
- Separate training and inference pipelines.
- Record dataset provenance and exact dependency versions.

## 9. Conclusion

This academic project demonstrates the application of transfer learning using VGG16 for four-class brain MRI classification.

It provides an implementation and methodological foundation for further exploration of deep learning in medical image analysis.
