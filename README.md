
# Lumpy Image Preprocessing

A complete image preprocessing pipeline for **Lumpy Skin Disease (LSD) in cattle**. This project focuses on cleaning, preprocessing, augmentation, and dataset preparation for deep learning-based image classification.

## 📌 Project Overview

Lumpy Skin Disease (LSD) is a viral disease that affects cattle and can cause significant economic losses in the livestock sector. Automated image-based disease classification can assist in early identification and monitoring of affected cattle.

This project develops a structured image preprocessing pipeline to prepare cattle images for machine learning and deep learning experiments.

The pipeline includes:

* Dataset organization
* Image cleaning
* Duplicate image detection
* Image resizing
* Pixel normalization
* Image enhancement
* Data augmentation
* Train/validation/test dataset splitting
* Preprocessed dataset generation
* Visualization and quality checking

## 🎯 Objectives

The main objectives of this project are:

1. Clean and organize the raw cattle image dataset.
2. Detect and remove duplicate or invalid images.
3. Standardize image dimensions.
4. Normalize image pixel values.
5. Apply appropriate image augmentation techniques.
6. Create separate training, validation, and testing datasets.
7. Generate high-quality datasets suitable for deep learning models.
8. Maintain a reproducible preprocessing workflow.

## 📂 Project Structure

```text
lumpy-image-preprocessing/
│
├── Lumpycows-1/              # Raw dataset - Class 1
├── Lumpycows-2/              # Raw dataset - Class 2
│
├── cleaned_dataset/          # Cleaned images
├── preprocessed_dataset/     # Preprocessed images
├── augmented_dataset/        # Augmented images
├── split_dataset/            # Train/Validation/Test datasets
│
├── outputs/                  # Generated results and visualizations
│
├── notebook.ipynb            # Main preprocessing notebook
├── README.md                 # Project documentation
└── .gitignore                # Ignored dataset/generated files
```

> **Note:** Large image datasets and generated dataset folders are excluded from Git tracking using `.gitignore`.

## 🔄 Preprocessing Pipeline

The overall preprocessing workflow is:

```text
Raw Images
    ↓
Dataset Inspection
    ↓
Image Validation
    ↓
Duplicate Detection
    ↓
Data Cleaning
    ↓
Image Resizing
    ↓
Normalization
    ↓
Image Enhancement
    ↓
Data Augmentation
    ↓
Train / Validation / Test Split
    ↓
Final Dataset
```

## 🧹 Data Cleaning

The cleaning stage checks the dataset for:

* Corrupted images
* Invalid image files
* Duplicate images
* Unsupported image formats
* Unreadable images

Invalid and duplicate images are removed or excluded before further processing.

## 🖼️ Image Preprocessing

The preprocessing pipeline standardizes the images before they are used for model training.

### Image Resizing

Images are resized to a fixed resolution to provide consistent input dimensions for deep learning models.

```text
224 × 224 pixels
```

### Pixel Normalization

Pixel values are converted from the original range:

```text
0–255
```

to:

```text
0–1
```

This helps provide a consistent numerical representation for machine learning models.

## 🔄 Data Augmentation

Data augmentation is applied to increase image diversity and improve model generalization.

The pipeline may include:

* Horizontal flipping
* Image rotation
* Zooming
* Brightness adjustment
* Contrast adjustment
* Other controlled transformations

Augmentation is applied only to the appropriate dataset partitions to avoid data leakage.

## 📊 Dataset Splitting

The processed dataset is divided into:

```text
Training Set
Validation Set
Testing Set
```

The training set is used for model learning, the validation set is used for model selection and tuning, and the test set is reserved for final performance evaluation.

## 🧪 Reproducibility

The preprocessing workflow is implemented in a Jupyter Notebook:

```text
notebook.ipynb
```

The notebook contains the complete preprocessing steps and can be executed sequentially to reproduce the generated datasets and results.

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* NumPy
* Pandas
* OpenCV
* PIL/Pillow
* Matplotlib
* Scikit-learn

## 📌 Research Focus

This preprocessing pipeline is designed as a foundation for future experiments involving:

* Deep learning-based cattle disease classification
* Transfer learning
* CNN-based image classification
* Lumpy Skin Disease detection
* Model performance comparison
* Explainable AI for livestock disease classification

## 🚀 Future Work

Future stages of the project may include:

* CNN-based classification
* Transfer learning using pretrained models
* EfficientNet-based classification
* ResNet-based classification
* Model comparison
* Confusion matrix analysis
* Grad-CAM visualization
* Explainable AI analysis
* Cross-validation
* Ablation studies

## 👨‍💻 Author

**Rasidul Hoque Chowdhury**

Computer Science & Engineering

## 📄 License

This project is intended for academic and research purposes.
