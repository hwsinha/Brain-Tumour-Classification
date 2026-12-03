
# Project Workflow

## Brain Tumour Classification Pipeline

```mermaid
flowchart TD
    %% Styling Definitions
    classDef data fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1,rx:6,ry:6
    classDef prep fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20,rx:6,ry:6
    classDef model fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c,rx:6,ry:6
    classDef eval fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#e65100,rx:6,ry:6
    classDef app fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f,rx:6,ry:6

    subgraph Data_Acquisition ["1. Data Acquisition & Partitioning"]
        direction TB
        A[("MRI Image Dataset")]:::data --> B["Training & Testing Directories"]:::data
        B --> C["Image Loading & Shuffling"]:::data
        C --> D{"Train / Validation Split<br/>(85% / 15%)"}:::data
    end

    subgraph Preprocessing ["2. Data Preprocessing & Augmentation"]
        direction TB
        E["Image Preprocessing<br/>(Resizing & Normalization)"]:::prep --> F["Data Augmentation<br/>(Brightness & Contrast)"]:::prep
    end

    subgraph Model_Development ["3. Model Architecture & Training"]
        direction TB
        G["VGG16 Transfer Learning<br/>(Feature Extraction / Fine-Tuning)"]:::model --> H["Model Training"]:::model
        H --> I["Callbacks: Early Stopping<br/>& Model Checkpointing"]:::model
    end

    subgraph Evaluation_Deployment ["4. Evaluation & Deployment"]
        direction TB
        J["Model Evaluation<br/>(Test Set Inference)"]:::eval
        J --> K["Classification Report<br/>(Precision, Recall, F1)"]:::eval
        J --> L["Confusion Matrix"]:::eval
        J --> M["ROC Curve & AUC"]:::eval
        J --> N(["MRI Classification Demo"]):::app
    end

    %% Cross-Subgraph Connections
    D --> E
    F --> G
    I --> J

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

