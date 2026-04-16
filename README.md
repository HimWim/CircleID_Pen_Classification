# 🖊️ Circle Identification using Pen Trajectory (Deep Learning + ML)

## 📌 Overview

This project focuses on identifying circular patterns from pen trajectory/image data using a combination of **Deep Learning** and **Machine Learning** techniques.

The pipeline involves:

- Extracting patches from images
- Feature extraction using pretrained CNNs
- Modeling feature distributions using probabilistic methods
- Classification using SVM-based models

---

## 🚀 Features

- Custom PyTorch dataset for patch-based image processing
- CNN-based feature extraction (transfer learning)
- Gaussian Mixture Model (GMM) for feature modeling
- Support Vector Machine (SVM) for classification
- Efficient data loading with PyTorch `DataLoader`

---

## 🧠 Methodology

### 1. Data Processing

- Input images are divided into multiple patches
- Each patch is processed independently
- Data augmentation can be applied using torchvision transforms

### 2. Feature Extraction

- Pretrained CNN models (e.g., ResNet) are used
- Extracted features represent local patterns in patches

### 3. Feature Modeling

- Gaussian Mixture Models (GMM) capture feature distributions

### 4. Classification

- Linear SVM (`LinearSVC`) is used for final prediction

---

## 📂 Project Structure

```
├── notebook.ipynb          # Main implementation
├── data/
│   ├── images/             # Input images
│   └── labels.csv          # Metadata file
├── models/                 # Saved models (optional)
└── README.md               # Project documentation
```

---

## 📊 Dataset

You can download the dataset from Kaggle here:

👉 [https://www.kaggle.com/competitions/icdar-2026-circleid-pen-classification/data](https://www.kaggle.com/datasets)

(_Replace this with the exact dataset link you used, e.g., Circle ID Pen Dataset_)

---

## ⚙️ Installation

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo

pip install -r requirements.txt
```

### Required Libraries

- numpy
- pandas
- torch
- torchvision
- opencv-python
- scikit-learn

---

## ▶️ Usage

Run the notebook:

```bash
jupyter notebook
```

Or execute step-by-step:

1. Load dataset
2. Initialize dataset class
3. Extract features using CNN
4. Train GMM + SVM
5. Evaluate accuracy

---

## 📈 Evaluation

- Accuracy is used as the primary evaluation metric
- Additional metrics can be added (precision, recall, F1-score)

---

## 🧩 Future Improvements

- Use Transformer-based vision models
- Hyperparameter tuning for GMM & SVM
- End-to-end deep learning model (CNN + classifier)
- Real-time pen trajectory analysis

---

## 🤝 Contributing

Feel free to fork the repo and submit pull requests!

---

## 📜 License

This project is for academic/research purposes.

---
