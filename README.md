# MIDA-Lab Model Zoo

Welcome to the **MIDA-Lab Model Zoo**, the central public repository hosting pre-trained deep learning weights for the **AutoIS** interactive segmentation platforms (Base, Advanced Active Learning, and TRISO Nuclear Fuel Microscopy Suite).

---

## 📦 Available Model Weights

All official model weights are hosted on the **[v1.0.0 Release Page](https://github.com/MIDA-Lab/model-zoo/releases/tag/v1.0.0)**.

| Model File | Description | Size | File Structure |
| :--- | :--- | :--- | :--- |
| **`ucfr_sbd_base.pth`** | Base Interactive Segmentation Model (SBD Trained) | ~378 MB | Single `.pth` asset |
| **`coco_lvis_icl_vit_huge.pth`** | ViT-Huge Backbone Interactive Segmentation Model | ~2.5 GB | Split Assets (`.part_aa` & `.part_ab`) |

---

## 🚀 Quick Start: Download & Setup

### 1. Download Release Assets
You can download assets manually from the [v1.0.0 Release Page](https://github.com/MIDA-Lab/model-zoo/releases/tag/v1.0.0) or use `wget` in your terminal:

```bash
# Navigate to your platform's weights directory
cd src/media/weights/

# Download UCFR Base Model
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/ucfr_sbd_base.pth

# Download ViT-Huge Model Parts
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/coco_lvis_icl_vit_huge.pth.part_aa
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/coco_lvis_icl_vit_huge.pth.part_ab
```

### 2. Reassemble Split Weights
Because `coco_lvis_icl_vit_huge.pth` exceeds standard GitHub asset size thresholds, it is distributed in two parts (`.part_aa` and `.part_ab`). Run the following command to combine them into the complete PyTorch checkpoint:

```bash
cat coco_lvis_icl_vit_huge.pth.part_* > coco_lvis_icl_vit_huge.pth
```

*(Optional) You may safely clean up the `.part_*` files after reassembly:*
```bash
rm -f coco_lvis_icl_vit_huge.pth.part_*
```

---

## 📂 Target Directory Structure

Ensure the extracted `.pth` weight files are located in your platform repository under `src/media/weights/`:

```
auto-is-platform/
└── src/
    └── media/
        └── weights/
            ├── ucfr_sbd_base.pth
            └── coco_lvis_icl_vit_huge.pth
```

---

## 🔗 Platform Compatibility

These weights are fully compatible with:
- **`auto-is-platform_noAI_labelling`** (Base Platform)
- **`auto-is-platform_noAI_labelling_advanced`** (Advanced Active Learning Platform)
- **`auto-is-platform_triso`** (TRISO Nuclear Fuel Microscopy Suite)

---

## 📄 Citation & Attribution
If you use these pre-trained model weights in your research, please cite our corresponding publications and papers.
