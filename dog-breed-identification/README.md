# 🐶 Dog Vision — Dog Breed Identification

A deep learning project that identifies dog breeds from images using TensorFlow and transfer learning. Built using the [Kaggle Dog Breed Identification](https://www.kaggle.com/competitions/dog-breed-identification/data) competition dataset.

---

## 📦 Dataset

The dataset is sourced from Kaggle's **Dog Breed Identification** competition.

🔗 **Download here:** [https://www.kaggle.com/competitions/dog-breed-identification/data](https://www.kaggle.com/competitions/dog-breed-identification/data)

### Files included in the dataset:

| File | Description |
|------|-------------|
| `train/` | Training images (10,222 labeled dog photos) |
| `test/` | Test images for predictions |
| `labels.csv` | Maps image IDs to their dog breed labels |
| `sample_submission.csv` | Sample submission format for the competition |

> **Note:** You need a Kaggle account to download the dataset. You can also use the [Kaggle API](https://github.com/Kaggle/kaggle-api):
> ```bash
> kaggle competitions download -c dog-breed-identification
> ```

---

## 🚀 Project Structure

```
DogBreedIdent/
└── dog-breed-identification/
    ├── Dog-Vision.ipynb         # Main Jupyter Notebook
    ├── labels.csv               # Breed labels for training images
    ├── sample_submission.csv    # Submission format
    └── dataset_archives/        # Compressed dataset splits
        ├── train_part01.zip
        ├── train_part02.zip
        ├── train_part03.zip
        ├── train_part04.zip
        ├── test_part01.zip
        ├── test_part02.zip
        ├── test_part03.zip
        └── test_part04.zip
```

---

## 🛠️ Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/YSiddhartha119/DogVision.git
   cd DogVision
   ```

2. **Download the dataset** from the [Kaggle link](https://www.kaggle.com/competitions/dog-breed-identification/data) and place files inside `dog-breed-identification/`.

3. **Open the notebook**
   ```bash
   jupyter notebook dog-breed-identification/Dog-Vision.ipynb
   ```

---

## 🧠 Tech Stack

- Python
- TensorFlow / Keras
- Transfer Learning (MobileNetV2)
- Pandas, NumPy, Matplotlib
- Jupyter Notebook

---

## 📊 Dataset Details

- **120 dog breeds** to classify
- **10,222** labeled training images
- **10,357** test images

---

## 📄 License

This project is for educational purposes. The dataset is provided by Kaggle under their [competition rules](https://www.kaggle.com/competitions/dog-breed-identification/rules).
