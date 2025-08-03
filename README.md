#Brain Tumor Segmentation using U-Net

This project implements a deep learning pipeline for **brain tumor segmentation** using the **LGG MRI Segmentation dataset**. The goal is to classify and segment tumor regions in brain MRI scans using a U-Net convolutional neural network.

---

##Contents
- `Classifying_Brain_Tumors_in_MRIs_Final_Project.ipynb` – Kaggle/Colab-ready notebook.
- `Classifying Brain Tumors in MRIs – Final Project Report.pdf` – Detailed project report.
- `Classifying Brain Tumors in MRIs – Final Project Slides.pptx` – Presentation slides.
- `brain_tumor_segmentation_model.h5` – Trained U-Net model.

---

##Dataset
- **Source:** [LGG MRI Segmentation Dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation)
- **Size:** ~3929+ MRI images with manual FLAIR tumor segmentation masks.
- **Task:** Segment tumor regions in 2D MRI slices.

---

##Model Architecture
- **Base:** U-Net convolutional neural network (CNN)
- **Input Size:** 128x128 grayscale MRI slices
- **Loss Function:** Binary Cross-Entropy + Dice Loss
- **Optimizer:** Adam
- **Metric:** Dice Coefficient

---

##Results
- **Validation Dice Coefficient:** ~0.77  
- **Validation Accuracy:** ~0.99  
- **Observation:** The U-Net successfully detects tumor regions, with better performance on large, well-defined tumors.

---

##Sample Predictions

Below are examples comparing MRI scans, ground truth masks, and predicted tumor segmentations:

![Sample Predictions](https://github.com/taylorikner/brain-tumor-segmentation/blob/main/MRI%20Predictions.png)

---

##How to Run

### Option 1: Google Colab
1. Clone the repository:
    ```bash
    git clone https://github.com/taylorikner/brain-tumor-segmentation.git
    ```
2. Open the notebook in Google Colab.
3. Run all cells to train/evaluate the model.

### Option 2: Kaggle
1. Download the repo as a `.zip`.
2. Upload to Kaggle Notebooks.
3. Run with the Kaggle LGG MRI dataset.

---

##Author
- **Taylor Ikner**  
- GitHub: [@taylorikner](https://github.com/taylorikner)
