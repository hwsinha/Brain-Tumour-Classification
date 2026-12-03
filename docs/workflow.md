
# Project Workflow

## Brain Tumour Classification Pipeline

```mermaid
flowchart TD
    A["MRI Image Dataset"]
    B["Training and Testing Directories"]
    C["Image Loading and Shuffling"]
    D["Train / Validation Split<br/>85% / 15%"]
    E["Image Preprocessing"]
    F["Brightness and Contrast Augmentation"]
    G["VGG16 Transfer Learning"]
    H["Model Training"]
    I["Early Stopping and Checkpointing"]
    J["Model Evaluation"]
    K["Classification Report"]
    L["Confusion Matrix"]
    M["ROC Curve and AUC"]
    N["MRI Classification Demonstration"]

    A --> B --> C --> D
    D --> E --> F --> G
    G --> H --> I --> J
    J --> K
    J --> L
    J --> M
    J --> N
```

## Workflow Description

1. Load the MRI dataset from training and testing directories.
2. Shuffle image paths and labels.
3. Split the training data into training and validation subsets.
4. Resize and normalize images, applying brightness and contrast augmentation.
5. Extract image features using pretrained VGG16.
6. Train the classification head and selected VGG16 layers.
7. Monitor validation performance using callbacks.
8. Evaluate classification performance using multiple metrics.
9. Demonstrate MRI image classification.

