# 🩺 Deep Learning Based Chest X-Ray Classification for Multi-Class Lung Disease Detection

This project presents a deep learning approach for detecting multiple lung diseases using chest X-ray images. A custom CNN model — **ResAttn-Net** — has been developed to classify images into four categories: **Normal**, **Pneumonia**, **Lung Cancer**, and **Tuberculosis**. The project leverages attention mechanisms and multi-scale feature fusion for improved performance.

---

## 📌 Highlights

- 🧠 Custom deep learning model: **ResAttn-Net**
- 🖼️ Multi-class classification of chest X-ray images
- 📊 Evaluation using Accuracy, F1-Score, and Confusion Matrix
- 🔍 Dataset sourced from real-world clinical and public sources

## 📂 Dataset

This project uses a curated dataset compiled from three major sources:

1. **Lung Cancer** – Collected from a local hospital (private, not publicly shareable)
2. **Pneumonia** – Public dataset from Kaggle
   🔗 [Chest X-Ray Images (Pneumonia) – Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
3. **Tuberculosis (TB)** – Public datasets (These Datasets can be publicly accessed from Kaggle and IEEE Dataport)
   - 🔗 [Montgomery County X-ray Set](https://www.kaggle.com/datasets/raddar/tuberculosis-chest-xrays-montgomery)
   - 🔗 [Shenzhen Hospital X-ray Set](https://www.kaggle.com/datasets/raddar/tuberculosis-chest-xrays-shenzhen)

> ⚠️ **Note:** The dataset is not included in this repository due to size and privacy restrictions. You may download and organize the data as expected by the notebook.

**Example folder structure:*

data/
├── train/
│ ├── normal/
│ ├── pneumonia/
│ ├── lung_cancer/
│ └── tuberculosis/
├── val/
└── test/
---
