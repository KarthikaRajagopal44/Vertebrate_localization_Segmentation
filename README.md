# Vertebrate_localization_Segmentation


# Anatomy-Aware Postprocessing for CT Vertebrae Segmentation (`SuPreM`)

An automated, CPU-friendly postprocessing pipeline (`postprocessing_vertebrae.py`) built to refine raw 3D Swin UNETR vertebrae predictions from **SuPreM** (`swin_unetr_totalsegmentator_vertebrae.pth`) on abdominal and full-body CT scans (`AbdomenAtlasDemo`).

---

## Overview & Motivation

While pretrained 3D segmentation models accurately localize most vertebral bodies, raw predictions (`combined_labels.nii.gz`) exhibit systematic anatomical and topological artifacts when inspected alongside the underlying CT (`ct.nii.gz`) in **ITK-SNAP**:

1. **Internal Holes & Cavities:** Missing interior voxels inside vertebral bodies (often near low-density trabecular marrow).
2. **Floating False Positives:** Disconnected stray islands on ribs, soft tissue, or distant background regions.
3. **Label Fragmentation & Bleeding:** Single vertebrae split across multiple disconnected components or painted with an adjacent vertebra's label (commonly along overlapping spinous processes and scoliotic curves).
4. **Anatomical Ordering Violations:** Non-monotonic superior–inferior progression along the 24-vertebra sequence (`L5 → L1 → T12 → T1 → C7 → C1`).

`postprocessing_vertebrae.py` addresses these failure modes automatically while preserving exact NIfTI header/affine metadata and regenerating both `combined_labels.nii.gz` and individual `segmentations/vertebrae_*.nii.gz` masks.

---

## Postprocessing Pipeline

1. **Canonical Orientation Alignment (RAS):**
   Reorients predicted masks and CT volumes to canonical RAS space using NIfTI affines so superior–inferior anatomical ordering works consistently regardless of scan acquisition orientation or partial field-of-view (e.g., abdominal CTs missing cervical levels).
2. **CT Hounsfield-Unit (HU) Bone Gating *(when `--ct_dir` is provided)*:**
   Uses CT intensity cues to prune obvious non-bone outer soft-tissue/air false positives without eroding true cortical bone or vertebral marrow.
3. **3D Connected-Component & Spine-Centerline Filtering:**
   Removes distant stray islands and rib artifacts using 3D connected-component analysis and spatial proximity to the estimated spinal column centerline.
4. **Topology & Anatomical Label Repair:**
   Enforces single-owner label consistency on fragmented components and verifies strict superior–inferior ordering (`L5 < L4 < ... < C1`), reassigning misplaced fragments rather than blindly deleting real vertebral bone.
5. **3D Hole Filling & Output Reconstruction:**
   Applies 3D `binary_fill_holes` and conservative morphological closing per vertebra without bridging across intervertebral discs, then exports zero-overlap masks in the original NIfTI orientation.

---

## Repository Structure

```text
.
├── postprocessing_vertebrae.py       # Standalone postprocessing pipeline
├── audit_and_visualize.py            # Quantitative audit & figure generation script
├── figures/                          # Before vs. after visual comparisons
│   ├── BDMAP_00000006_comparison.png
│   └── BDMAP_00000031_comparison.png
├── reports/
│   └── audit_summary.json            # Automated before/after metrics
└── README.md


---

# Anatomy-Aware Postprocessing for CT Vertebrae Segmentation (`SuPreM`)

An automated, CPU-friendly postprocessing pipeline (`postprocessing_vertebrae.py`) built to refine raw 3D Swin UNETR vertebrae predictions from **SuPreM** (`swin_unetr_totalsegmentator_vertebrae.pth`) on abdominal and full-body CT scans (`AbdomenAtlasDemo`).

---

## Overview & Motivation

While pretrained 3D segmentation models accurately localize most vertebral bodies, raw predictions (`combined_labels.nii.gz`) exhibit systematic anatomical and topological artifacts when inspected alongside the underlying CT (`ct.nii.gz`) in **ITK-SNAP**:

1. **Internal Holes & Cavities:** Missing interior voxels inside vertebral bodies (often near low-density trabecular marrow).
2. **Floating False Positives:** Disconnected stray islands on ribs, soft tissue, or distant background regions.
3. **Label Fragmentation & Bleeding:** Single vertebrae split across multiple disconnected components or painted with an adjacent vertebra's label (commonly along overlapping spinous processes and scoliotic curves).
4. **Anatomical Ordering Violations:** Non-monotonic superior–inferior progression along the 24-vertebra sequence (`L5 -> L1 -> T12 -> T1 -> C7 -> C1`).

`postprocessing_vertebrae.py` addresses these failure modes automatically while preserving exact NIfTI header/affine metadata and regenerating both `combined_labels.nii.gz` and individual `segmentations/vertebrae_*.nii.gz` masks.

---

## Postprocessing Pipeline

1. **Canonical Orientation Alignment (RAS):**
   Reorients predicted masks and CT volumes to canonical RAS space using NIfTI affines so superior–inferior anatomical ordering works consistently regardless of scan acquisition orientation or partial field-of-view (e.g., abdominal CTs missing cervical levels).
2. **CT Hounsfield-Unit (HU) Bone Gating *(when `--ct_dir` is provided)*:**
   Uses CT intensity cues to prune obvious non-bone outer soft-tissue/air false positives without eroding true cortical bone or vertebral marrow.
3. **3D Connected-Component & Spine-Centerline Filtering:**
   Removes distant stray islands and rib artifacts using 3D connected-component analysis and spatial proximity to the estimated spinal column centerline.
4. **Topology & Anatomical Label Repair:**
   Enforces single-owner label consistency on fragmented components and verifies strict superior–inferior ordering (`L5 < L4 < ... < C1`), reassigning misplaced fragments rather than blindly deleting real vertebral bone.
5. **3D Hole Filling & Output Reconstruction:**
   Applies 3D `binary_fill_holes` and conservative morphological closing per vertebra without bridging across intervertebral discs, then exports zero-overlap masks in the original NIfTI orientation.

---

## Repository Structure

```text
.
├── postprocessing_vertebrae.py       # Standalone postprocessing pipeline
├── audit_and_visualize.py            # Quantitative audit & figure generation script
├── figures/                          # Before vs. after visual comparisons
│   ├── BDMAP_00000006_comparison.png
│   └── BDMAP_00000031_comparison.png
├── reports/
│   └── audit_summary.json            # Automated before/after metrics
└── README.md
```

---

## Installation & Quickstart

### 1. Environment Setup
```bash
conda create -n suprem python=3.9 -y
conda activate suprem
pip install numpy scipy nibabel scikit-image matplotlib
```
*(If running full SuPreM inference from scratch, also install PyTorch and `monai[all]==0.9.0` per `SuPreM/direct_inference/vertebrae.md`.)*

### 2. Download Demo Data & Generate Baseline Predictions (Steps 0–3)
```bash
# Download demo CT scans
wget http://www.cs.jhu.edu/~zongwei/dataset/AbdomenAtlasDemo.tar.gz
tar -xzvf AbdomenAtlasDemo.tar.gz

# Run SuPreM inference (or provide pre-generated AbdomenAtlasDemoPredict)
python -W ignore inference.py \
  --save_dir ./AbdomenAtlasDemoPredict \
  --checkpoint ./pretrained_checkpoints/swin_unetr_totalsegmentator_vertebrae.pth \
  --data_root_path ./AbdomenAtlasDemo \
  --customize
```

### 3. Run Vertebrae Postprocessing (Step 4)
```bash
python postprocessing_vertebrae.py \
  --pred_dir ./AbdomenAtlasDemoPredict \
  --ct_dir ./AbdomenAtlasDemo \
  --out_dir ./AbdomenAtlasDemoPredict_post
```

### 4. Run Quantitative Audit & Generate Figures
```bash
python audit_and_visualize.py \
  --raw_dir ./AbdomenAtlasDemoPredict \
  --post_dir ./AbdomenAtlasDemoPredict_post \
  --ct_dir ./AbdomenAtlasDemo \
  --report_out ./reports/audit_summary.json \
  --fig_dir ./figures
```

---

## Quantitative Results (`AbdomenAtlasDemo`)

Measured automatically on both demo scans (`reports/audit_summary.json`):

| Case | Stage | Fragmented Vertebrae | Total 3D Components *(Target: 24)* | Z-Ordering Violations | Vertebrae With Holes |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `BDMAP_00000006` | Raw SuPreM | `[RAW_FRAG_6]` | `[RAW_COMP_6]` | `[RAW_ORD_6]` | `[RAW_HOLE_6]` |
| `BDMAP_00000006` | **Postprocessed** | **`[POST_FRAG_6]`** | **`[POST_COMP_6]`** | **`[POST_ORD_6]`** | **`[POST_HOLE_6]`** |
| `BDMAP_00000031` | Raw SuPreM | `[RAW_FRAG_31]` | `[RAW_COMP_31]` | `[RAW_ORD_31]` | `[RAW_HOLE_31]` |
| `BDMAP_00000031` | **Postprocessed** | **`[POST_FRAG_31]`** | **`[POST_COMP_31]`** | **`[POST_ORD_31]`** | **`[POST_HOLE_31]`** |

### Key Observations
- **`BDMAP_00000006`:** `[Summarize what your script fixed here—e.g., stray fragments removed, holes filled, ordering violations resolved.]`
- **`BDMAP_00000031`:** `[Summarize volume restoration / spinous process or fragment fixes here based on your audit_summary.json.]`

---

## Visual Verification (Before vs. After)

### `BDMAP_00000006` — Raw vs. Postprocessed
![BDMAP_00000006 Comparison](figures/BDMAP_00000006_comparison.png)

### `BDMAP_00000031` — Raw vs. Postprocessed (Hard Case)
![BDMAP_00000031 Comparison](figures/BDMAP_00000031_comparison.png)

*(All outputs were also visually verified in 3D alongside `ct.nii.gz` using **ITK-SNAP**.)*

---

## Output Format

The postprocessed directory mirrors `SuPreM`'s Step 3 structure for drop-in compatibility:

```text
AbdomenAtlasDemoPredict_post/
├── BDMAP_00000006/
│   ├── combined_labels.nii.gz
│   └── segmentations/
│       ├── vertebrae_L5.nii.gz
│       ├── ...
│       └── vertebrae_C1.nii.gz
└── BDMAP_00000031/
    ├── combined_labels.nii.gz
    └── segmentations/
        ├── vertebrae_L5.nii.gz
        ├── ...
        └── vertebrae_C1.nii.gz
```






