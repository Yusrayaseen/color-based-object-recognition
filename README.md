# Color-Based Object Recognition

A deep learning project that recognizes and classifies objects by color — **blue**, **yellow**, and **purple** — as a step toward automated object sorting. A custom Convolutional Neural Network (CNN) is trained from scratch with TensorFlow/Keras, without using any pre-trained model.

> **Course:** Deep Learning (AIC-401) — Assignment 1 · BS(AI)-6A · Bahria University, Karachi Campus

## Highlights

- Hand-built image dataset of **120 images** (30 per color class), resized to **256 × 256** and normalized.
- Custom CNN built with `Conv2D`, `MaxPooling2D`, `Dropout`, and `Dense` layers.
- Data augmentation and dropout to reduce overfitting on the small dataset.
- Full evaluation with classification report, confusion matrix, accuracy/loss curves, and sample predictions.
- The report documents **100% validation accuracy** on this small, visually simple dataset and explains why the result is reasonable rather than a sign of overfitting.

## Repository Structure

```text
.
├── color_based_object_recognition.ipynb   # Full pipeline: data loading → CNN → training → evaluation → prediction
├── report.pdf                             # Detailed project report
└── README.md
```

## Dataset

The project uses a custom dataset of blue, yellow, and purple object images. The data is **not** included in this repository. Place it in the following layout (or point `DATASET_PATH` to your own folder):

```text
Dataset_Final/
├── Blue/
├── Yellow/
└── Purple/
```

## Getting Started

```bash
pip install tensorflow opencv-python scikit-learn matplotlib seaborn numpy
jupyter notebook color_based_object_recognition.ipynb
```

Optional environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATASET_PATH` | `Dataset_Final` | Path to the dataset folder |
| `TEST_IMAGE_PATH` | `test/test13.jpeg` | Sample image used in the prediction demo |

> The original notebook used machine-specific Windows paths; these have been replaced with `os.getenv()` lookups and relative defaults so the notebook runs on any machine.

## Authors

- M. Waqar Azeem
- **Yusra Yaseen**
- Maira Muqadas
- Mehral Rao
- Al Anoud
- Ujala Sharief

**Submitted to:** Miss Reema Qaiser Khan
