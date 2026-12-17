# Color-Based Object Recognition

A custom Convolutional Neural Network (CNN), built and trained from scratch with TensorFlow/Keras, that classifies object images as **Blue**, **Yellow** or **Purple** as a step toward automated object sorting.

Deep Learning (AIC-401), BS(AI)-6A, Bahria University, Karachi Campus.

## Results

| Metric | Value |
|---|---|
| Test accuracy | 100% (12 images) |
| Validation accuracy, final epoch | 83.3% (12 images) |
| Validation accuracy, best epoch | 100% (epoch 6 of 10) |

The validation and test sets hold only 12 images each, so one image changes accuracy by about 8 points. These results show the approach works on this dataset, not that it will generalise to new lighting, backgrounds or objects.

![Training and validation curves](images/training_curves.png)

![Confusion matrix on the test set](images/confusion_matrix.png)

## Dataset

- 120 images collected and organised by the team, 40 per class
- Resized to 256 x 256 and scaled to the range 0 to 1
- Stratified split: 96 train, 12 validation, 12 test

The dataset is not included in this repository. To run the notebook, arrange images like this:

```text
Dataset_Final/
├── Blue/
├── Yellow/
└── Purple/
```

## Model

| Layer | Details |
|---|---|
| Convolution blocks | Conv2D with 32, 64 and 128 filters, each followed by max pooling |
| Regularisation | Dropout 0.5 after flattening |
| Classifier | Dense 128 (ReLU), then Dense 3 (softmax) |

- About 14.8 million trainable parameters
- Adam optimiser, categorical cross-entropy, batch size 8, 10 epochs
- Augmentation: rotation, shifts, shear, zoom and horizontal flip

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook color_based_object_recognition.ipynb
```

| Environment variable | Default | Purpose |
|---|---|---|
| `DATASET_PATH` | `Dataset_Final` | Dataset folder |
| `TEST_IMAGE_PATH` | `test/test13.jpeg` | Image for the single prediction demo (not included) |

## Repository Structure

```text
├── color_based_object_recognition.ipynb
├── images/
├── report.pdf
├── requirements.txt
└── README.md
```

## Team

M. Waqar Azeem, Yusra Yaseen, Maira Muqadas, Mehral Rao, Al Anoud, Ujala Sharief

Submitted to Miss Reema Qaiser Khan.
