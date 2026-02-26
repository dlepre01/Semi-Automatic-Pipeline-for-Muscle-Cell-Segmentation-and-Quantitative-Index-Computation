# Semi-Automatic Pipeline for Muscle Cell Segmentation and Quantitative Index Computation

## Overview

This project presents a structured semi-automatic pipeline for the analysis of fluorescence microscopy images of muscle cell cultures in the context of facioscapulohumeral muscular dystrophy (FSHD).

The system integrates deep learning–based object detection, instance segmentation, geometric post-processing, and interactive refinement to compute biologically meaningful quantitative indices.

The pipeline is designed to balance:

- segmentation quality  
- computational efficiency  
- reproducibility  
- expert supervision  

---

## Problem Context

Manual analysis of fluorescence microscopy images requires:

- identification of nuclei  
- delineation of myotubes (muscle fibres)  
- computation of quantitative biological indices  

Traditional manual workflows are:

- time-consuming  
- operator-dependent  
- difficult to scale  
- prone to inter-operator variability  

This project investigates whether a structured computational pipeline can produce biologically acceptable results while significantly reducing manual effort.

---

## Pipeline Architecture

The system decomposes the task into sequential and controllable stages.

### 1. Nuclei Detection

- Model: **YOLO11s**
- Training on a synthetic nuclei dataset
- Real-image normalization
- Custom **double-threshold Non-Maximum Suppression**

Evaluation on real images:

- Precision: 0.91  
- Recall: 0.68  
- mAP@0.5: 0.82  
- mAP@0.5:0.95: 0.62  

The nuclei detection stage serves two roles:

1. Support quantitative index computation  
2. Refine the binary mask used in fibre segmentation  

---

### 2. Fibre Segmentation

Several segmentation strategies were explored:

- Prompt-based foundation models (SAM2, SAM2-HQ, MedSAM, SAM3)
- Patch-based segmentation (256×256)
- Prompt engineering and rule-based post-processing

Observed limitations:

- High computational cost  
- Memory constraints  
- Limited robustness on overlapping structures  

Final backbone selection:

- **FastSAM-X**

Reasons:

- Exhaustive instance proposal generation  
- High inference speed  
- Scalability to full size image batches  
- Compatibility with lightweight geometric refinement  

---

### 3. Geometric Post-Processing

To improve segmentation coherence and contain local errors:

- Area-based filtering  
- Containment thresholding  
- Overlap resolution  
- Connectivity enforcement  

This stage reduces error propagation to the final biological indices.

---

### 4. Interactive Single-Image Refinement

A dedicated interface allows expert-guided correction:

- Cut operations  
- Merge operations  
- Traceable instance editing  
- Saving refined outputs  

Average editing effort per 256×256 patch:

- 1.9 merges  
- 1.3 splits  
- 2–5 minutes refinement time  

This is significantly faster than full manual annotation (that requires hours of humane expert's time).

---

## Batch Processing

Although the system supports detailed single-image refinement, it is explicitly designed to operate at scale.

Once parameters are defined, the pipeline can be executed in **batch mode**, enabling:

- Automated processing of multiple full-resolution images  
- Consistent parameter application across datasets  
- Large-scale index computation  
- Dataset generation for future supervised training  

Batch execution supports:

- End-to-end nuclei detection  
- Fibre segmentation  
- Post-processing  
- Quantitative index computation  

The semi-automatic paradigm therefore operates as follows:

- Single-image mode → parameter calibration and refinement that serve to validate the parameter for both single image process and batch process  
- Batch mode → scalable automated execution  

This design allows local expert supervision without sacrificing scalability.

---

## Quantitative Biological Indices

The pipeline computes:

### Differentiation Index
Percentage of nuclei located on segmented myotubes.

### Fusion Index
Percentage of nuclei contained in multinucleated myotubes above a configurable threshold.

### Distribution Index
Distribution of myotubes across nuclei-count categories:
- ≤5 nuclei  
- 6–10 nuclei  
- >10 nuclei  

Nucleus-free fibres are excluded to ensure biological consistency.

---

## Evaluation Strategy

Due to the absence of pixel-level ground truth for fibre instances, evaluation included:

- Intermediate analysis on 162 patches (256×256)
- Fixed preprocessing vs manual preprocessing selection
- Expert qualitative validation
- Time-efficiency analysis

Key findings:

- High preprocessing variability  
- No single technique consistently dominates  
- Semi-automatic refinement reduces manual workload while preserving interpretability  

---

## Design Philosophy

The system is not fully automatic by design.

Instead, it follows a **semi-automatic computational paradigm**:

- Automation handles repeatable computation  
- Experts supervise parameter selection  
- Interactive editing captures implicit biological rules  

This hybrid architecture ensures:

- Scalability  
- Reproducibility  
- Biological reliability  

---

## Repository Content

This repository includes:

- Thesis manuscript (PDF)  
- Presentation slides  
- Architectural and methodological documentation  

The full implementation is currently not publicly released due to ongoing research considerations and potential publication.

---

## Future Work

- Task-specific fibre segmentation models  
- Curated dataset growth for supervised learning  
- Learning-based parameter selection  
- Increased robustness across acquisition conditions  
- Full-resolution batch optimization  

---

## Author

Daniele Lepre & Alice Anna Maria Brunazzi
Master’s Degree in Data Science  
University of Milano-Bicocca  
Academic Year 2024–2025
