# Brain Tumour Classification Using Deep Learning

An academic deep learning project focused on classifying brain tumours from MRI images using **VGG16 Transfer Learning**, TensorFlow and Keras.

## Overview

Brain tumour classification from MRI scans is an important application of medical image analysis. This project explores a deep learning approach to classify MRI images into four categories using a pretrained VGG16 convolutional neural network.

The project was developed as part of an academic mini-project.

## Classification Categories

The model was designed to classify MRI images into four categories:

- No Tumor
- Glioma
- Meningioma
- Pituitary

## Model Architecture

This project uses **VGG16**, pretrained on ImageNet, as its feature extraction backbone.

The original implementation includes:

- VGG16 pretrained convolutional base
- Transfer learning with selected deeper layers unfrozen
- Flatten layer
- Dense layer with 128 neurons and ReLU activation
- Dropout regularization
- Softmax output layer for four-class classification

### Configuration

| Parameter | Value |
|---|---|
| Architecture | VGG16 |
| Framework | TensorFlow / Keras |
| Input dimensions | 128 × 128 × 3 |
| Optimizer | Adam |
| Learning rate | 0.0001 |
| Loss function | Sparse Categorical Crossentropy |
| Output classes | 4 |
| Dropout | 0.3 and 0.2 |

## Evaluation

The original experiment included:

- Classification report
- Confusion matrix
- Multi-class ROC curves
- AUC evaluation
- Training and validation accuracy/loss plots

The notebook contains historical evaluation outputs. The original trained weights and dataset are currently unavailable, so the experiment has not been independently reproduced.


## Documentation

Explore the detailed project documentation:

| Document | Description |
|---|---|
| [Model Architecture](docs/architecture.md) | VGG16 architecture and classification layers |
| [Project Workflow](docs/workflow.md) | Complete classification pipeline |
| [Methodology](docs/methodology.md) | Dataset preparation, preprocessing, training and evaluation |
| [Implementation Notebook](notebooks/dl_classification.ipynb) | Original Google Colab implementation |


## Repository Structure

```text
Brain-Tumour-Classification/
│
├── notebooks/
│   └── dl_classification.ipynb
│
├── LICENSE
└── README.md
```

## Technologies Used

- Python
- TensorFlow
- Keras
- VGG16
- NumPy
- Matplotlib
- Scikit-learn
- PIL

## Getting Started

The original notebook was developed in Google Colab.

To explore the implementation, open:

`notebooks/dl_classification.ipynb`

**Note:** Running the notebook requires access to the original MRI dataset and appropriate Google Drive paths. These resources are not currently included in this repository.

## Limitations

- Original dataset is no longer available.
- Trained model weights were permanently lost.
- Original experimental results have not been independently reproduced.
- This project is intended for educational and research purposes only and is not a medical diagnostic tool.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Developed by [Harshwardhan Sinha](https://github.com/hwsinha)**
