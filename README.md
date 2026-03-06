# 🧠 CrowdSense  
## Crowd Density Classification using HOG + SVM

---

# 📌 Overview

**CrowdSense** is a classical **machine learning–based computer vision system** designed to classify images or video frames into:

✅ **Crowded**  
❌ **Non-Crowded**

The system uses **Histogram of Oriented Gradients (HOG)** for feature extraction and **Support Vector Machine (SVM)** for classification.

This project demonstrates that **handcrafted features combined with classical machine learning techniques** can effectively perform crowd density detection without relying on deep learning models.

---

# 🎯 Objective

The goal of CrowdSense is to build a **computationally efficient crowd monitoring system** that:

- Extracts **structural edge-based features**
- Learns **discriminative crowd patterns**
- Classifies scenes based on **crowd density**
- Provides **reliable prediction performance**

---

# 🏗️ System Architecture

```
Input Image / Frame
        │
Preprocessing (Resize + Grayscale + CLAHE)
        │
HOG Feature Extraction
        │
Machine Learning Model (SVM)
        │
Crowded / Non-Crowded Prediction
```

---

# 🔍 Feature Extraction – HOG

The system uses **Histogram of Oriented Gradients (HOG)** to convert images into numerical feature vectors.

### HOG Configuration

| Parameter | Value |
|----------|-------|
| Image Size | 128 × 128 |
| Pixels per Cell | 8 × 8 |
| Cells per Block | 2 × 2 |
| Orientation Bins | 9 |
| Block Normalization | L2-Hys |
| Feature Vector Length | 8100 |

HOG captures **local gradient orientation distributions**, which effectively represent **crowd structures and dense human patterns**.

---

# 🤖 Machine Learning Models Evaluated

Several classical machine learning models were trained and compared:

- **K-Nearest Neighbors (KNN)**
- **Random Forest**
- **Gradient Boosting**
- **Support Vector Machine (SVM)**

---

# ✅ Final Selected Model

**RBF Kernel Support Vector Machine (SVM)**

The SVM model achieved the **best performance in classifying crowded vs non-crowded scenes** due to its ability to handle **high-dimensional feature spaces effectively**.

---

# 📊 Evaluation Metrics

Model performance was evaluated using the following metrics:

- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**
- **Confusion Matrix**

These metrics provide a comprehensive evaluation of classification performance.

---

# 🧪 Technical Highlights

- High-dimensional feature representation (**8100 features per image**)
- Automatic feature weighting through **SVM optimization**
- Improved illumination robustness using **CLAHE**
- **Margin-based classification** in high-dimensional space
- Lightweight **alternative to deep learning models**

---

# 📁 Project Structure

```
CrowdSense/
│
├── dataset/
│   ├── crowded/
│   └── non_crowded/
│
├── hog_feature_extraction.py
├── train_model.py
├── predict.py
├── hog_visualization.py
├── model.pkl
└── README.md
```

---

# ⚙️ How It Works

1. Images are **preprocessed** (resize, grayscale, CLAHE).
2. **HOG features** are extracted from each image.
3. Features are used to **train machine learning models**.
4. The best performing model (**SVM**) is selected.
5. The trained model predicts **crowd density in new images**.

---

# 👥 Team Members

- **Athira C**  
- **Diya Ajith**  
- **Gowri R R**

---

# 🧠 Conclusion

CrowdSense demonstrates that **classical computer vision techniques combined with machine learning** can provide an **efficient and lightweight solution for crowd density detection**.

The system is suitable for applications such as:

- Public safety monitoring
- Event management
- Smart city infrastructure
- Crowd control in transportation hubs

---
