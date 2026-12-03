
# Model Architecture

## VGG16-Based Brain Tumour Classification

```mermaid
flowchart TD
    A["MRI Input<br/>128 × 128 × 3"]
    B["VGG16 Backbone<br/>ImageNet pretrained"]
    C["Flatten"]
    D["Dropout (0.3)"]
    E["Dense (128, ReLU)"]
    F["Dropout (0.2)"]
    G["Dense (4, Softmax)"]

    H["No Tumor"]
    I["Glioma"]
    J["Meningioma"]
    K["Pituitary"]

    A --> B --> C --> D --> E --> F --> G
    G --> H
    G --> I
    G --> J
    G --> K
```

### Architecture Details

- Backbone: VGG16
- Pretrained weights: ImageNet
- Input resolution: 128 × 128
- Fine-tuning: Last three convolutional layers
- Classification head: Flatten, Dropout and Dense layers
- Output: Four-class Softmax classification
