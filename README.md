# Universal MRI Data Processing Pipeline for Machine Learning

## Overview

This project presents a reusable, end-to-end data pipeline for preprocessing MRI imaging datasets and preparing them for machine learning classification tasks. The system is designed to handle multiple datasets dynamically, transforming raw medical images into structured, model-ready inputs.

The goal of this project is to replicate real-world medical imaging workflows and demonstrate how unstructured image data can be standardized for scalable AI applications.

---

## Problem Statement

Medical imaging datasets often vary in structure, format, and quality, making it difficult to consistently prepare data for machine learning models. This project addresses that challenge by building a universal preprocessing pipeline capable of adapting to different datasets without requiring manual reconfiguration.

---

## Key Features

* Dynamic dataset handling (no hardcoded class labels)
* Automatic class detection from directory structure
* Image preprocessing (resizing, normalization, grayscale conversion)
* Structured dataset creation for machine learning workflows
* Train/test data splitting with class balance
* CNN-based classification model
* Data persistence for reuse across experiments

---

## Pipeline Workflow

1. Upload and extract dataset (ZIP format)
2. Automatically detect dataset structure and class labels
3. Load images across multiple formats (JPG, PNG, BMP)
4. Preprocess images for consistency and model compatibility
5. Convert unstructured data into structured NumPy arrays
6. Split data into training and testing sets
7. Train a convolutional neural network (CNN)
8. Evaluate model performance
9. Save processed datasets for reuse

---

## Technologies Used

* Python
* OpenCV
* NumPy
* TensorFlow / Keras
* Scikit-learn
* Google Colab

---

## Dataset Requirements

The pipeline supports any dataset organized in the following format:

dataset/
class_1/
class_2/
class_3/

Example:
brain_mri/
normal/
tumor/

---

## Model Architecture

A convolutional neural network (CNN) is used for classification, including:

* Convolutional layers for feature extraction
* Max pooling layers for dimensionality reduction
* Dense layers for classification output

The model automatically adapts to binary or multi-class classification tasks.

---

## Impact and Technical Value

This project demonstrates key skills relevant to data engineering and AI-focused roles:

* Designed a reusable data pipeline capable of processing multiple datasets without modification
* Transformed unstructured medical imaging data into structured, model-ready formats
* Applied preprocessing techniques commonly used in real-world machine learning workflows
* Integrated data engineering and machine learning components into a unified system
* Demonstrated ability to build scalable, adaptable solutions for AI-driven applications

---

## Real-World Relevance

This pipeline reflects workflows used in:

* Medical imaging analysis systems
* AI-assisted diagnostic tools
* Healthcare data engineering pipelines

It highlights the ability to bridge raw data processing with machine learning model development.

---

## Future Improvements

* Support for DICOM and NIfTI medical imaging formats
* Model performance tuning and hyperparameter optimization
* Deployment as a web-based application
* Integration with cloud storage and scalable data pipelines

---

## Author
Demetri Brown
Developed as part of a portfolio focused on AI systems, data engineering, and real-world problem solving.
