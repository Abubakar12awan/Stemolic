# Cell Analysis and Detection Pipeline

## 📌 Overview
This project focuses on the **detection**, **segmentation**, and **analysis** of various cell types using deep learning models.  
It integrates **semantic segmentation**, **object detection**, and **morphological analysis** into one workflow.

We trained and evaluated multiple models for different tasks:
- **Semantic segmentation** → SegFormer for malaria dataset.
- **Instance segmentation** → Cellpose, StarDist, and MEDIAR.
- **Object detection** → YOLOv5 for Bright Field, Dark Field, and General microscopy datasets.
- **Cell analysis** → Morphological and spatial metrics computed from segmentation masks.

---

## 1️⃣ SegFormer Malaria Cell Segmentation
We trained **SegFormer** on a malaria dataset with **7 classes**:
1. Red blood cell  
2. Leukocyte  
3. Gametocyte  
4. Ring  
5. Trophozoite  
6. Schizont  
7. Difficult  

---

## 2️⃣ Cell Segmentation Model Comparison
We tested **three pretrained segmentation models** on multiple cell datasets:
- **Cellpose**
- **StarDist**
- **MEDIAR**

These were evaluated on their ability to segment different cell types from bright field, dark field, and other microscopy data.

---

## 3️⃣ YOLOv5 Cell Detection Models
We collected datasets from various microscopy settings and trained **three separate YOLOv5 models**.

### 🔹 Bright Field Model Classes
- Myeloblast, Lymphoblast, Neutrophil, Atypical lymphocyte, Promonocyte, Monoblast, Lymphocyte, Myelocyte, Abnormal promyelocyte, Monocyte, Metamyelocyte, Eosinophil, Basophil, None, Red blood cell, Leukocyte, Gametocyte, Ring, Trophozoite, Schizont, White blood cell, Debris, Platelets, Sickle, Yeast, Immune, Immature granulocyte, Erythroblast.

### 🔹 Dark Field Model Classes
- Epithelium, Fibroblast, Stem-cell, Neuron, Yeast, Immune, Nucleus, Cancer cell, Macrophages, Cancer, Cell, Difficult, Gametocyte, Leukocyte, Red blood cell, Ring, Schizont, Trophozoite, Bacteria, Crystals, HC, Mucus, NSEC, Non-Squamous Epithelial Cells, RBC, RBS, SEC, Sperms, Squamous Epithelial Cells, UC, WBC, WBC-Clumps, Yeast (duplicate), Bacteria (duplicate), Dendritic-Spines, B-subtilis, C-albicans, Contamination, Defect, E-coli, P-aeruginosa, S-aureus, Microbe, Cast, Epith, Eryth, Leuko, Mycete.

### 🔹 General Model Classes
- Myeloblast, Lymphoblast, Neutrophil, Atypical lymphocyte, Promonocyte, Monoblast, Lymphocyte, Myelocyte, Abnormal promyelocyte, Monocyte, Metamyelocyte, Eosinophil, Basophil, None, Red blood cell, Leukocyte, Gametocyte, Ring, Trophozoite, Schizont, White blood cell, Debris, Platelets, Sickle, Yeast, Immune, Immature granulocyte, Erythroblast, Epithelium, Fibroblast, Stem-cell, Neuron, Nucleus, Cancer cell, Macrophages, Cell, Bacteria, Crystals, HC, Mucus, NSEC, RBS, SEC, Sperm, UC, Dendritic-Spines, B-subtilis, C-albicans, Contamination, Defect, E-coli, P-aeruginosa, S-aureus, Microbe, Cast, Eryth, Mycete.

---

## 4️⃣ Cell Analysis Measurements
Using segmentation results, we perform **morphological and spatial measurements** for each cell.


### Cell Area Measurement
- **Definition** → The physical size of each cell in square micrometers (µm²).
- **Calculation**:
  1. Count the number of pixels inside each segmented cell mask.
  2. Multiply by the square of the **micron_per_pixel** value provided by the user.
- **Formula**:
    Area (µm²) = Pixel_Count × (micron_per_pixel)²  
- **Output** → A list of areas for each cell, included in the results JSON.

---

###  Cell-to-Cell Distance Measurement
- **Definition** → The shortest center-to-center distance between two cells, measured in micrometers (µm).
- **Calculation**:
  1. Find the centroid `(x, y)` of each cell from its mask.
  2. Compute Euclidean distance between centroids of all cell pairs.
  3. Convert pixel distances to micrometers using **micron_per_pixel**.
- **Formula**:
  Distance (µm) = √((x₂ - x₁)² + (y₂ - y₁)²) × micron_per_pixel  
- **Output** → A distance matrix or nearest neighbor distances for each cell.

---

### Micron Scale Handling
- The **micron_per_pixel** value must be provided by the frontend or set in configuration.
- All outputs are in **µm²** for areas and **µm** for distances.

---

## 6️⃣ Workflow Summary
1. **Segmentation** → Our trained **SAM+Cellpose** model predicts instance masks.  
2. **Detection** → YOLOv5 assigns labels to each segmented cell.  
3. **Morphology Calculation** → Shape and size metrics are calculated using `regionprops` and contour analysis.  
5. **Output** → JSON with geometry, labels, and metrics.

---

## 7️⃣ Applications
- Automated **cell counting** and **classification**.
- Quantitative **morphological profiling** for research.
- Processing and analyzing large microscopy datasets.

---
