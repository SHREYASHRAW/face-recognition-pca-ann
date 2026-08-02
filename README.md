# 🎭 Face Recognition using PCA and Artificial Neural Network

A complete implementation of the **Turk & Pentland Eigenfaces algorithm** using **Principal Component Analysis (PCA)** for feature extraction and an **Artificial Neural Network (ANN)** implemented completely from scratch for face classification.

---

## 📌 Project Overview

This project implements a complete face recognition system without using any machine learning libraries such as Scikit-Learn.

The system performs:

- Image preprocessing
- Mean face computation
- Mean normalization
- Eigenface generation
- PCA feature extraction
- ANN training using backpropagation
- Face recognition
- Imposter detection

---

## 🚀 Features

- ✅ PCA implemented from scratch
- ✅ Turk & Pentland Eigenfaces
- ✅ ANN implemented from scratch
- ✅ Backpropagation learning
- ✅ Recognition Accuracy Analysis
- ✅ Accuracy vs k Analysis
- ✅ Imposter Detection
- ✅ Google Colab Compatible

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| NumPy | Matrix Operations |
| SciPy | Linear Algebra |
| OpenCV | Image Processing |
| Matplotlib | Visualization |

---

## 📂 Dataset

Number of Classes : **9**

Images per Class : **50**

Training Images : **30**

Testing Images : **20**

Image Size : **100 × 100**

Color Format : **Grayscale**

---

## ⚙ Workflow

```
Dataset
      │
      ▼
Image Preprocessing
      │
      ▼
Mean Face
      │
      ▼
Mean Normalization
      │
      ▼
Surrogate Covariance Matrix
      │
      ▼
Eigenvalue Decomposition
      │
      ▼
Eigenfaces
      │
      ▼
Face Signatures
      │
      ▼
Artificial Neural Network
      │
      ▼
Face Recognition
      │
      ▼
Imposter Detection
```

---

## 📊 Results

### Mean Face

![Mean Face](images/mean_face.png)

---

### Eigenfaces

![Eigenfaces](images/eigenfaces.png)

---

### Training Loss

![Training Loss](images/loss_curve.png)

---

### Accuracy vs Principal Components

![Accuracy vs k](images/accuracy_vs_k.png)

---

## 📊 Results

### Mean Face

![Mean Face](images/mean_face.png)

---

### Eigenfaces

![Eigenfaces](images/eigenfaces.png)

---

### Training Loss

![Training Loss](images/loss_curve.png)

---

### Accuracy vs Principal Components

![Accuracy vs k](images/accuracy_vs_k.png)

---

The notebook also demonstrates:

- Face Recognition using ANN
- Recognition Accuracy Evaluation
- Imposter Detection

---

## 📁 Repository Structure

```
face-recognition-pca-ann/

│── Face_Recognition_PCA_ANN.ipynb
│── README.md
│── requirements.txt
│── LICENSE
│── .gitignore

├── dataset/
├── images/
└── report/
```

---

## 🔮 Future Improvements

- CNN based Face Recognition
- Real-time Webcam Recognition
- Larger Dataset Evaluation
- Web Application Deployment

---

## 👨‍💻 Author

**Shreyash Rawate**

Computer Science Engineer | Data Science Enthusiast
