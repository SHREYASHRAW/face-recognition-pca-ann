<p align="center">
  <img src="assets/banner.png" alt="Face Recognition Banner" width="100%">
</p>

<p align="center">

<img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python">

<img src="https://img.shields.io/badge/NumPy-Scientific_Computing-013243?style=for-the-badge&logo=numpy">

<img src="https://img.shields.io/badge/OpenCV-Computer_Vision-5C3EE8?style=for-the-badge&logo=opencv">

<img src="https://img.shields.io/badge/SciPy-Linear_Algebra-8CAAE6?style=for-the-badge&logo=scipy">

<img src="https://img.shields.io/badge/Matplotlib-Visualization-orange?style=for-the-badge">

<img src="https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab">

<img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git">

</p>

# Face Recognition using PCA and Artificial Neural Network

A complete implementation of the **Turk & Pentland Eigenfaces algorithm** using **Principal Component Analysis (PCA)** for feature extraction and an **Artificial Neural Network (ANN)** implemented completely from scratch for face classification.

## ⭐ Project Highlights

- Built PCA (Eigenfaces) completely from scratch

- Implemented ANN without TensorFlow or PyTorch

- Achieved high recognition accuracy

- Supports Imposter Detection

- Google Colab compatible

- Well documented

- Beginner friendly implementation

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

## ✨ Key Features

✅ PCA (Eigenfaces) from Scratch
✅ ANN using Backpropagation
✅ Face Recognition
✅ Imposter Detection
✅ Accuracy vs Principal Components Analysis
✅ Mean Face Visualization
✅ Eigenface Visualization
✅ Google Colab Ready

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

## 🔄 Workflow

## 🔄 Workflow

<p align="center">
  <img src="assets/workflow.png" alt="Project Workflow" width="100%">
</p>

The workflow begins with image preprocessing, followed by PCA (Eigenfaces) for dimensionality reduction and feature extraction. The projected feature vectors are then used to train an Artificial Neural Network (ANN), which performs face classification and imposter detection.

## 🧠 System Architecture

<p align="center">
  <img src="assets/architecture.png" alt="System Architecture" width="100%">
</p>

The system architecture illustrates the complete face recognition pipeline. Input face images are preprocessed before PCA extracts the principal components (Eigenfaces). These feature vectors are then supplied to an Artificial Neural Network trained using backpropagation, producing either a recognized identity or an imposter detection.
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
