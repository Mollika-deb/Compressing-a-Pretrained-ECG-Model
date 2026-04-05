#  Compressing a Pretrained ECG Model

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-orange.svg)
![Deep Learning](https://img.shields.io/badge/Domain-Biomedical%20AI-green.svg)

---

##  Project Overview
This project focuses on **compressing a pretrained deep learning model for ECG signal classification** using advanced model optimization techniques.

The goal is to reduce model size and computational cost while maintaining high classification performance, enabling deployment in **resource-constrained environments** such as wearable and edge devices.

---

##  Key Contributions

###  Pretrained ECG Model
- Utilizes a **1D ResNet-based architecture** for ECG signal classification  
- Incorporates **Squeeze-and-Excitation (SE) blocks** for channel attention  
- Designed for efficient time-series feature extraction  

###  Multimodal Feature Fusion
- Combines:
  - ECG signal features  
  - Additional metadata (e.g., age and gender)  
- Enhances model performance through richer feature representation  

###  Model Compression Techniques
- **Pruning**  
  - Iterative L1-based pruning to remove redundant weights  

- **Quantization**  
  - Dynamic quantization  
  - INT8 quantization for reduced precision  

- **Final Optimized Model**  
  - Compact and efficient for deployment  

---

##  Technologies Used
- Python  
- PyTorch  
- NumPy  
- Deep Learning (CNN, ResNet, SE blocks)

##  Methodology

### 1. Pretrained Model
- Load pretrained ECG classification model  
- Analyze architecture and baseline performance  

### 2. Model Architecture
- 1D ResNet with SE blocks  
- Residual learning for deep feature extraction  

### 3. Feature Fusion
- Integrate ECG features with demographic data  

### 4. Model Compression
- Apply pruning to remove redundant parameters  
- Apply quantization to reduce numerical precision  
- Evaluate trade-off between accuracy and efficiency  

### 5. Deployment Readiness
- Generate lightweight models suitable for real-time inference  

---

##  Results
- Significant reduction in model size  
- Improved computational efficiency  
- Maintained competitive classification performance  

##  Methodology

### 1. Pretrained Model
- Load pretrained ECG classification model  
- Analyze architecture and baseline performance  

### 2. Model Architecture
- 1D ResNet with SE blocks  
- Residual learning for deep feature extraction  

### 3. Feature Fusion
- Integrate ECG features with demographic data  

### 4. Model Compression
- Apply pruning to remove redundant parameters  
- Apply quantization to reduce numerical precision  
- Evaluate trade-off between accuracy and efficiency  

### 5. Deployment Readiness
- Generate lightweight models suitable for real-time inference  

---

##  Results
- Significant reduction in model size  
- Improved computational efficiency  
- Maintained competitive classification performance 
