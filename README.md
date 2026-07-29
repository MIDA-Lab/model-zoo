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

Ensure the extracted `.pth` weight files are placed under `src/media/weights/` in your platform repository:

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

These model weights support:
- **`auto-is-platform_noAI_labelling`** (Base Interactive Segmentation Platform)
- **`auto-is-platform_noAI_labelling_advanced`** (Advanced Platform with SAM Active Learning)
- **`auto-is-platform_triso`** (TRISO Nuclear Fuel Microscopy & Large Ingestion Suite)

---

## 📄 Citation & Attribution

If you use these pre-trained model weights or algorithms in your research, please cite our publications:

### 1. CFR-ICL
> **CFR-ICL: Cascade-Forward Refinement with Iterative Click Loss for Interactive Image Segmentation**  
> *arXiv:2303.05620 [cs.CV]*  
> 🔗 **Paper Link:** [https://arxiv.org/abs/2303.05620](https://arxiv.org/abs/2303.05620)

```bibtex
@article{cfr_icl2023,
  title={CFR-ICL: Cascade-Forward Refinement with Iterative Click Loss for Interactive Image Segmentation},
  author={Danquah-Darko, Elijah and others},
  journal={arXiv preprint arXiv:2303.05620},
  year={2023},
  url={https://arxiv.org/abs/2303.05620}
}
```

### 2. U-CFR
> **U-CFR: Uncertainty-Guided Cascade Forward Refinement for Interactive Segmentation**  
> *arXiv:2607.20705 [cs.CV]*  
> 🔗 **Paper Link:** [https://arxiv.org/abs/2607.20705](https://arxiv.org/abs/2607.20705)

```bibtex
@article{ucfr2026,
  title={U-CFR: Uncertainty-Guided Cascade Forward Refinement for Interactive Segmentation},
  author={Danquah-Darko, Elijah and others},
  journal={arXiv preprint arXiv:2607.20705},
  year={2026},
  url={https://arxiv.org/abs/2607.20705}
}
```
