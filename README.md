<p align="center">
  <img src="./assets/leaf_header2.png" width="100%" alt="Leaf Image Classification Header" />
</p>

<h1 align="center">Leaf Image Classification</h1>
<p align="center">
  <i>Artificial Neural Networks and Deep Learning · Politecnico di Milano</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-2F5D50?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TensorFlow-2F5D50?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/Keras-2F5D50?style=for-the-badge&logo=keras&logoColor=white" alt="Keras" />
  <img src="https://img.shields.io/badge/Scikit--Learn-2F5D50?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/Jupyter-2F5D50?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

<table align="center">
  <tr>
    <td align="center"><h2>3,542</h2>Images</td>
    <td align="center"><h2>8</h2>Plant Species</td>
    <td align="center"><h2>94.02%</h2>Local Test Accuracy</td>
  </tr>
</table>

---

## 📝 Abstract

This project investigates **deep learning techniques for plant species classification**, exploring different neural network architectures and training strategies to improve classification performance and generalization.

Three main approaches were investigated:

- **Convolutional Neural Networks (CNNs)** — custom architecture developed as a baseline.
- **Transfer Learning & Fine-tuning** — adaptation of ImageNet-pretrained architectures, including EfficientNet, ResNet, and DenseNet.
- **Ensemble Learning** — a combination of multiple fine-tuned models through prediction averaging.

Experimental results demonstrate the effectiveness of transfer learning and ensemble methods, achieving a best local test accuracy of **94.02%**.

---

## 🌿 Dataset & Preprocessing

The dataset consists of **3,542 RGB plant images**, distributed across eight different plant species with an imbalanced class distribution.

<table width="100%">
  <tr>
    <td width="30%">
      <table>
        <tr><th>Property</th><th>Value</th></tr>
        <tr><td>Number of images</td><td>3,542</td></tr>
        <tr><td>Number of classes</td><td>8</td></tr>
        <tr><td>Resolution</td><td>96 × 96 px</td></tr>
        <tr><td>Format</td><td>JPEG</td></tr>
        <tr><td>Train / Validation split</td><td>85% / 15%</td></tr>
      </table>
    </td>
    <td align="center" width="70%">
      <img src="./assets/dataset_sample.png" width="650" alt="Plant species sample" />
      <br />
      <em>Samples from the eight plant species</em>
    </td>
  </tr>
</table>

### Class Imbalance Handling

To address the imbalanced class distribution, two alternative strategies were investigated:

- **Oversampling** — duplication of minority-class samples to balance the dataset.
- **Class Weighting** — adjustment of class-specific loss weights to increase the importance of underrepresented classes.

<p align="center">
  <img src="./assets/class_distribution.png" width="500" alt="Class distribution" />
  <br />
  <em>Class distribution before balancing</em>
</p>

### Data Augmentation

To improve model generalization and reduce overfitting, random image transformations were applied using Keras' **ImageDataGenerator**:

- Random rotation and zoom
- Horizontal and vertical flipping
- Horizontal and vertical shifting
- Shearing

<p align="center">
  <img src="./assets/data_augmentation.png" width="500" alt="Data augmentation examples" />
  <br />
  <em>Examples of image transformations</em>
</p>

---

## 🧠 Methodology

### 1. Base CNN

A custom **14-layer CNN** was implemented as a baseline model, composed of:

- Convolutional layers with ReLU activation
- MaxPooling layers
- Dense layers
- Dropout regularization
- Softmax output layer

### 2. Transfer Learning & Fine-tuning

To improve generalization performance, several **ImageNet-pretrained architectures** were tested:

- DenseNet201
- ResNet152V2
- EfficientNetB5
- EfficientNetB7
- EfficientNetV2S
- EfficientNetV2B3

The classification heads were replaced with custom MLP layers, and fine-tuning was performed by freezing lower layers and training higher ones on the plant dataset.

### 3. Ensemble Learning

The final approach combines the predictions of multiple fine-tuned models through **prediction averaging**.

The best-performing ensemble included:

- ResNet152V2
- EfficientNetV2S
- EfficientNetV2B3

---

## ⚙️ Training Setup

Training was carried out on **Google Colab**.

| Parameter | Value |
| :--- | :--- |
| Loss function | Cross-Entropy |
| Epochs | 100–200 |
| Batch sizes | 32 / 256 |
| Early stopping patience | 20 |
| Optimizer | Adam |
| Learning rate | Default or Exponential Decay |

---

## 📊 Experimental Results

The performance of the different architectures was evaluated in terms of **classification accuracy on local test data**.

<table align="center">
  <tr>
    <td align="center"><h2>93.27%</h2>Best Single Model</td>
    <td align="center"><h2>94.02%</h2>Best Ensemble</td>
    <td align="center"><h2>+0.75 pp</h2>Accuracy Improvement</td>
  </tr>
</table>

<p align="center">
  <img src="./assets/model_comparison.png" width="750" alt="Model performance comparison" />
</p>

The best-performing ensemble achieved **94.02% local test accuracy**, outperforming the best individual model by **0.75 percentage points**.

---

## 📁 Repository Structure

- 📂 [assets/](./assets/) — Figures and visual resources.
- 📓 [Ensamble.ipynb](./Ensamble.ipynb) — Ensemble learning experiments.
- 📓 [MTL.ipynb](./MTL.ipynb) — Model training and fine-tuning.
- 📄 [First_Challenge.pdf](./First_Challenge.pdf) — Technical project report.
- 📝 [README.md](./README.md) — Project documentation.

---

## 📄 Project Report

For a more detailed explanation of the methodology, experiments, and results, see the full report:

<p align="center">
  <a href="./First_Challenge.pdf">
    <img src="https://img.shields.io/badge/Read%20Full%20Report-5C8D76?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Read Full Report" />
  </a>
</p>

---

## 👥 Contributors

- [Giulia Forasassi](https://github.com/GiuliaForasassi)
- Manuel Montecalvo
- Diego Martin
