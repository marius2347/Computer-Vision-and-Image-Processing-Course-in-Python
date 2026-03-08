# 🖼️ Computer Vision and Image Processing Course in Python

A hands-on course covering foundational to advanced computer vision and deep learning techniques using **Python**, **PyTorch**, and the **CIFAR-10** dataset. All notebooks are designed to run in **Google Colab** or locally.

🔗 **Repository:** https://github.com/marius2347/Computer-Vision-and-Image-Processing-Course-in-Python

---

## 📁 Repository Structure

```
📦 Computer-Vision-and-Image-Processing-Course-in-Python
 ┣ 📂 Datasets/
 ┃ ┣ 📓 Cifar10.ipynb              # CIFAR-10 dataset loading & preprocessing
 ┃ ┗ 📂 CIFAR10/                   # Raw CIFAR-10 data batches
 ┣ 📂 L1_Intro_PyTorch/
 ┃ ┣ 📓 Intro_PyTorch.ipynb        # Introduction to PyTorch & tensors
 ┃ ┗ 📓 PyTorch_Basics.ipynb       # Basic operations in PyTorch
 ┣ 📂 L3_Linear_Classif/
 ┃ ┣ 📓 Linear_Classif.ipynb       # SVM linear classifier on CIFAR-10
 ┃ ┣ 📓 Linear_Classifiers_Moodle.ipynb
 ┃ ┗ 📓 Linear_Classifiers_Moodle_part_1.ipynb
 ┣ 📂 L4_2_Layer_Net/
 ┃ ┣ 📓 Two_Layer_Net_Moodle.ipynb
 ┃ ┣ 📓 Two_Layer_Net_Moodle_part_1.ipynb
 ┃ ┣ 📓 Two_Layer_Net - Part 2_Moodle.ipynb
 ┃ ┣ 📓 HOMEWORK_ One Hidden Layer - 100 neurons.ipynb
 ┃ ┣ 📓 HOMEWORK_ Two Hidden Layers - 36 neurons.ipynb
 ┃ ┗ 📓 HOMEWORK_ Three Hidden Layers - 100 neurons.ipynb
 ┗ 📂 L6_ConvNets/
   ┗ 📓 6_ConvNets_Moodle.ipynb    # Convolutional Neural Networks (CNN)
```

---

## 📚 Course Modules

### 🔷 Datasets — CIFAR-10 Preprocessing

> Loading, transforming, and preparing the **CIFAR-10** dataset for deep learning pipelines.

![CIFAR-10 Dataset](cifar10.png)

- Download and load CIFAR-10 using `torchvision`
- Apply `transforms.Compose` for preprocessing (normalization, tensor conversion)
- Split into training / validation / test sets using `DataLoader`
- Visualize sample images per class

---

### 🔷 L1 — Introduction to PyTorch

> Getting started with **PyTorch** tensors and basic deep learning building blocks.

![PyTorch Introduction](pytorch_intro.png)

![PyTorch Basics](pytorch_basics.png)

- **Tensor creation** from NumPy arrays and Python lists
- **Tensor operations**: reshape, transpose, slicing, broadcasting
- **Autograd**: automatic differentiation and gradient computation
- Arithmetic operations on GPU/CPU tensors
- Type casting and device management (`.to('cuda')` / `.to('cpu')`)

---

### 🔷 L3 — Linear Classifiers (SVM)

> Training **Support Vector Machine (SVM)** linear classifiers on the CIFAR-10 dataset.

![Linear Classifier SVM](linear_classifier_svm.png)

- Implement a linear classifier using PyTorch
- **Hinge loss (SVM loss)** from scratch
- Training loop with **SGD optimizer**
- Evaluate accuracy on validation and test sets
- Visualize learned weight matrices as images
- Save and load best model checkpoints (`.pth`)

---

### 🔷 L4 — Two-Layer Neural Network (Fully Connected)

> Building and training **fully connected neural networks** with 1, 2, and 3 hidden layers.

![Two-Layer Net FCNN](two_layer_net_fcnn.png)

- Implement a **2-layer neural network** from scratch in PyTorch
- Activation functions: **ReLU**
- **Cross-entropy loss** with SGD and momentum
- Hyperparameter tuning: learning rate, weight decay, batch size
- Learning rate scheduling and early stopping
- Save best model based on validation accuracy

#### 🏠 Homework Experiments

| Experiment | Architecture | Best Val Loss |
|---|---|---|
| Homework 1 | 1 Hidden Layer — 100 neurons | `0.369` |
| Homework 2 | 2 Hidden Layers — 36 neurons | `0.214` |
| Homework 3 | 3 Hidden Layers — 100 neurons | `0.137` |

---

### 🔷 L6 — Convolutional Neural Networks (CNN)

> Designing and training **CNNs** for image classification on CIFAR-10.

![ConvNets CNN](convnets_cnn.png)

**Objectives:**
1. Design and create a **convolutional neural network (CNN)**
2. Print and understand the CNN architecture
3. Implement **learning rate decay** to improve CNN performance

**Key concepts covered:**
- `Conv2d`, `MaxPool2d`, `BatchNorm2d`, `Dropout` layers
- Building CNN architectures with `nn.Sequential` and custom `nn.Module` classes
- Training with **Adam** / **SGD** optimizers
- Learning rate scheduling with `StepLR` / `CosineAnnealingLR`
- Model evaluation and checkpoint saving

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| PyTorch | Deep learning framework |
| NumPy | Numerical computing |
| Matplotlib | Data visualization |
| Google Colab | Cloud notebook environment |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install torch torchvision numpy matplotlib
```

### Clone the Repository

```bash
git clone https://github.com/marius2347/Computer-Vision-and-Image-Processing-Course-in-Python.git
cd Computer-Vision-and-Image-Processing-Course-in-Python
```

### Run Locally

Open any `.ipynb` notebook using **Jupyter Notebook** or **VS Code** with the Jupyter extension:

```bash
jupyter notebook
```

### Run on Google Colab

1. Upload the notebook to your Google Drive under the corresponding folder (e.g., `L1_Intro_PyTorch`)
2. Mount your Drive in the first cell
3. Run all cells sequentially

---

## 📊 Results Summary

| Model | Architecture | Dataset | Best Accuracy |
|---|---|---|---|
| Linear SVM | Linear Classifier | CIFAR-10 | ~40% |
| FCNN-1HL | 1 Hidden Layer (100 neurons) | CIFAR-10 | ~50% |
| FCNN-2HL | 2 Hidden Layers (36 neurons) | CIFAR-10 | ~52% |
| FCNN-3HL | 3 Hidden Layers (100 neurons) | CIFAR-10 | ~55% |
| CNN | Convolutional Network | CIFAR-10 | ~70%+ |

---

## 📬 Contact

**Marius**

📧 mariusc0023@gmail.com

🔗 https://github.com/marius2347/Computer-Vision-and-Image-Processing-Course-in-Python

---

## ⭐ Show Your Support

If you found this project helpful, please consider giving it a **star** ⭐ on GitHub — it helps others discover the course!

---

*Made with ❤️ using PyTorch and Python*
