# Brain Tumor Detection using Image & Video Processing

## Project Overview
This project implements a complete AI pipeline to detect the presence of brain tumors in MRI images using classical image processing techniques and deep learning.

The system combines:
- Image preprocessing and enhancement using OpenCV
- A Convolutional Neural Network (CNN) built with PyTorch
- Binary classification: **Tumor vs No Tumor**
- Approximate tumor localization for interpretability

This project was developed as part of the **Image and Video Processing** course.

---

## Project Objective
- Detect whether a brain MRI image contains a tumor
- Visualize and localize the tumor region if detected
- Demonstrate a full AI pipeline from raw data to predictions and evaluation

---

## Project Structure
├── notebook/
│ └── brain_tumor_detection_pipeline.ipynb
├── .gitignore
├── README.md

yaml
Copy code

> **Note:** Dataset files are intentionally excluded from this repository.

---

## Dataset
- Brain MRI images
- Two classes:
  - Tumor
  - No Tumor
- Dataset is locally stored and not included in this repository due to size and licensing constraints.

---

## Data Cleaning & Preprocessing
- Removed corrupted or unreadable images
- Fixed image orientation where applicable
- Converted all images to RGB format
- Resized images to **128 × 128 pixels**
- Normalized pixel values for stable training

---

## Exploratory Data Analysis (EDA)
- Visualized random MRI samples from both classes
- Analyzed class distribution using bar charts
- Verified dataset suitability for supervised learning

---

## Image Processing with OpenCV
Classical image processing steps applied:
- Grayscale conversion
- Gaussian blur for noise reduction
- Otsu thresholding for segmentation
- Contour detection to isolate possible tumor regions
- Bounding box visualization around detected regions

---

## Deep Learning Model (PyTorch)
### CNN Architecture
- Convolutional layers with ReLU activation
- Max pooling layers
- Flattened feature vector
- Fully connected layer (64 neurons)
- Output layer with 2 neurons (Tumor / No Tumor)

---

## Training Details
- Loss Function: **Cross Entropy Loss**
- Optimizer: Adam
- Epochs: 10
- Dataset split:
  - 70% Training
  - 15% Validation
  - 15% Testing
- Data augmentation (training only):
  - Random horizontal flip
  - Random rotation

---

## Model Evaluation
- Accuracy measured on test dataset
- Confusion matrix used to analyze:
  - True Positives
  - True Negatives
  - False Positives
  - False Negatives
- Visualization using heatmaps for interpretability

---

## Tumor Localization
- Localization performed only if tumor is predicted
- Uses OpenCV contour detection
- Bounding box drawn around largest detected region
- Provides approximate tumor location (not pixel-perfect)

---

## Limitations
- Limited dataset size
- Tumor localization is approximate
- No segmentation ground truth used
- Performance may vary with MRI quality

---

## Conclusion
This project demonstrates a practical application of AI in medical imaging by integrating image processing and deep learning.  
It showcases the full pipeline from data preprocessing to model training, evaluation, and visualization.

---

## Author
- **Aishik Das**

---

## Technologies Used
- Python
- OpenCV
- PyTorch
- NumPy
- Matplotlib
- Jupyter Notebook