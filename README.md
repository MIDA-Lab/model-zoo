# MIDA-Lab Model Zoo

Welcome to the **MIDA-Lab Model Zoo**, the central public repository hosting pre-trained deep learning weights for the **AutoIS** interactive segmentation platforms (Base, Advanced Active Learning, and TRISO Nuclear Fuel Microscopy Suite).

---

## 📦 Available Model Weights

All official model weights are hosted on the **[v1.0.0 Release Page](https://github.com/MIDA-Lab/model-zoo/releases/tag/v1.0.0)**.

| Model File | Description | Size | File Structure | Target Path |
| :--- | :--- | :--- | :--- | :--- |
| **`ucfr_sbd_base.pth`** | Base Interactive Segmentation Model (SBD Trained) | ~378 MB | Single `.pth` asset | `src/media/weights/ucfr_sbd_base.pth` |
| **`coco_lvis_icl_vit_huge.pth`** | ViT-Huge Backbone Interactive Segmentation Model | ~2.5 GB | Split Assets (`.part_aa` & `.part_ab`) | `src/media/weights/coco_lvis_icl_vit_huge.pth` |
| **`anerbc_gold_icl_ft_v1.pth`** | ICL ViT-Huge Fine-Tuned on Approved AneRBC Gold Images | ~2.5 GB | Split Assets (`.part_aa` & `.part_ab`) | `src/media/weights/fine_tuned/anerbc_gold_icl_ft_v1.pth` |
| **`mtisnet.pt`** | Legacy MTISNet Segmentation Checkpoint | ~197 MB | Single `.pt` asset | `src/media/weights/mtisnet.pt` |
| **`mtisnet_rbc.pt`** | Legacy MTISNet RBC Segmentation Checkpoint | ~197 MB | Single `.pt` asset | `src/media/weights/mtisnet_rbc.pt` |
| **`mtisv2_rbc_recall_v1_run2_565672ff_autois.pt`** | MTIS-v2 RBC Recall v1 Native-Scale Checkpoint | ~197 MB | Single `.pt` asset | `src/media/weights/mtisv2_rbc_recall_v1_run2_565672ff_autois.pt` |

> [!NOTE]
> If you keep all downloaded weights centrally in `model-zoo/weights/` and mount them read-only via `docker-compose.override.yaml` (used in `auto-is-platform_*`), keep `anerbc_gold_icl_ft_v1.pth` inside `model-zoo/weights/` and mount it to `/app/media/weights/fine_tuned/anerbc_gold_icl_ft_v1.pth:ro`.

---

## 🚀 Quick Start: Download & Setup

### 1. Download Release Assets
You can download assets manually from the [v1.0.0 Release Page](https://github.com/MIDA-Lab/model-zoo/releases/tag/v1.0.0) or use `wget` in your terminal:

```bash
# Navigate to your platform's weights directory
cd src/media/weights/
mkdir -p fine_tuned

# Download UCFR Base Model
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/ucfr_sbd_base.pth

# Download ViT-Huge Model Parts
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/coco_lvis_icl_vit_huge.pth.part_aa
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/coco_lvis_icl_vit_huge.pth.part_ab

# Download Optional Fine-Tuned & Automated Labeling Weights
wget -P fine_tuned https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/anerbc_gold_icl_ft_v1.pth.part_aa
wget -P fine_tuned https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/anerbc_gold_icl_ft_v1.pth.part_ab
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/mtisnet.pt
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/mtisnet_rbc.pt
wget https://github.com/MIDA-Lab/model-zoo/releases/download/v1.0.0/mtisv2_rbc_recall_v1_run2_565672ff_autois.pt
```

### 2. Reassemble Split Weights
Because `coco_lvis_icl_vit_huge.pth` and `anerbc_gold_icl_ft_v1.pth` exceed standard GitHub asset size thresholds (2 GB per asset), each is distributed in two parts (`.part_aa` and `.part_ab`). Combine them into the full PyTorch checkpoints:

#### On Linux / macOS:
```bash
cd src/media/weights
cat coco_lvis_icl_vit_huge.pth.part_* > coco_lvis_icl_vit_huge.pth
rm -f coco_lvis_icl_vit_huge.pth.part_*

cat fine_tuned/anerbc_gold_icl_ft_v1.pth.part_* > fine_tuned/anerbc_gold_icl_ft_v1.pth
rm -f fine_tuned/anerbc_gold_icl_ft_v1.pth.part_*
```

#### On Windows:
> [!WARNING]
> Do **not** use `cat ... > ...` in Windows PowerShell! PowerShell's `>` redirection re-encodes binary files as UTF-16 text with a Byte Order Mark (`\xff\xfe`), which corrupts the checkpoint and causes `_pickle.UnpicklingError: invalid load key, '\xff'`. Always use binary concatenation:

* **Command Prompt (`cmd.exe`):**
  ```cmd
  cd src\media\weights
  copy /b coco_lvis_icl_vit_huge.pth.part_aa + coco_lvis_icl_vit_huge.pth.part_ab coco_lvis_icl_vit_huge.pth
  del coco_lvis_icl_vit_huge.pth.part_*
  copy /b fine_tuned\anerbc_gold_icl_ft_v1.pth.part_aa + fine_tuned\anerbc_gold_icl_ft_v1.pth.part_ab fine_tuned\anerbc_gold_icl_ft_v1.pth
  del fine_tuned\anerbc_gold_icl_ft_v1.pth.part_*
  ```

* **PowerShell:**
  ```powershell
  cd src\media\weights
  cmd.exe /c "copy /b coco_lvis_icl_vit_huge.pth.part_aa + coco_lvis_icl_vit_huge.pth.part_ab coco_lvis_icl_vit_huge.pth"
  Remove-Item coco_lvis_icl_vit_huge.pth.part_*
  cmd.exe /c "copy /b fine_tuned\anerbc_gold_icl_ft_v1.pth.part_aa + fine_tuned\anerbc_gold_icl_ft_v1.pth.part_ab fine_tuned\anerbc_gold_icl_ft_v1.pth"
  Remove-Item fine_tuned\anerbc_gold_icl_ft_v1.pth.part_*
  ```

* **Git Bash on Windows:**
  ```bash
  cd src/media/weights
  cat coco_lvis_icl_vit_huge.pth.part_aa coco_lvis_icl_vit_huge.pth.part_ab > coco_lvis_icl_vit_huge.pth
  rm -f coco_lvis_icl_vit_huge.pth.part_*
  cat fine_tuned/anerbc_gold_icl_ft_v1.pth.part_aa fine_tuned/anerbc_gold_icl_ft_v1.pth.part_ab > fine_tuned/anerbc_gold_icl_ft_v1.pth
  rm -f fine_tuned/anerbc_gold_icl_ft_v1.pth.part_*
  ```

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
  author={Shoukun Sun and others},
  journal={arXiv arXiv:2303.05620},
  year={2023},
  url={https://arxiv.org/abs/2303.05620}
}
```

### 2. U-CFR
> **U-CFR: Uncertainty-Guided Cascade Forward Refinement for Interactive Segmentation**  
> *Pattern Recognition (Lecture Notes in Computer Science, Springer Nature Switzerland, 2027)*  
> 🔗 **DOI Link:** [https://doi.org/10.1007/978-3-032-31666-0_42](https://doi.org/10.1007/978-3-032-31666-0_42) | 🔗 **arXiv Link:** [https://arxiv.org/abs/2607.20705](https://arxiv.org/abs/2607.20705)

If you find U-CFR useful in your research, please cite our paper:

```bibtex
@InProceedings{10.1007/978-3-032-31666-0_42,
  author    = {Danquah Darko, Elijah and Xian, Min and Soule, Terence and Yao, Tiankai and William Anderson, Matthew},
  editor    = {De Marsico, Maria and Ho, Tin Kam and Jurie, Frederic and Liu, Cheng-Lin and Lopresti, Daniel and Nystr{\"o}m, Ingela and Ogier, Jean-Marc and Ross, Arun and Wang, Liang},
  title     = {U-CFR: Uncertainty-Guided Cascade Forward Refinement for Interactive Segmentation},
  booktitle = {Pattern Recognition},
  series    = {Lecture Notes in Computer Science},
  year      = {2027},
  publisher = {Springer Nature Switzerland},
  address   = {Cham},
  pages     = {645--660},
  doi       = {10.1007/978-3-032-31666-0_42},
  url       = {https://doi.org/10.1007/978-3-032-31666-0_42},
  isbn      = {978-3-032-31666-0}
}
```

Or cite the arXiv preprint:

```bibtex
@article{danquahdarko2026ucfr,
  title     = {U-CFR: Uncertainty-Guided Cascade Forward Refinement for Interactive Segmentation},
  author    = {Danquah Darko, Elijah and Xian, Min and Soule, Terence and Yao, Tiankai and William Anderson, Matthew},
  journal   = {arXiv preprint arXiv:2607.20705},
  year      = {2026},
  url       = {https://arxiv.org/abs/2607.20705}
}
```

