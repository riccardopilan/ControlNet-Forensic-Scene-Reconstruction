# Structural Conditioning in Latent Diffusion Models for Forensic Scene Reconstruction

**Program:** MSc in Data Science, University of Padova (UniPD)  
**Course:** Advanced Topics in Data Science  
**Author:** Riccardo Pilan  

**[Download the Full Essay – PDF](ATDS_essay_RiccardoPilan.pdf)**

---

## Overview

This essay examines the architecture of Latent Diffusion Models (LDMs) and ControlNet, and proposes a workflow for forensic scene reconstruction. CLIP-guided diffusion models handle zero-shot image generation well, but text prompts alone provide weak spatial control and often introduce geometric inconsistencies. Conditioning generation on 3D crime scene scans via ControlNet allows eyewitness descriptions to be aligned with the actual geometry of the scene.

---

## Main Topics

- **Latent Diffusion Models (LDMs):** Forward and reverse diffusion in a compressed autoencoder latent space, U-Net noise prediction, and CLIP text conditioning via cross-attention, discussing computational efficiency and spatial ambiguity.
- **ControlNet Architecture:** Locking the weights of a pre-trained LDM and attaching a trainable encoder copy through 1×1 zero-convolutions to separate semantic guidance (text prompts) from geometric constraints (depth maps, Canny edges, semantic segmentation, human pose, normal maps).
- **Applications and Limitations:** Practical uses include testing investigative hypotheses, checking line-of-sight constraints, comparing conflicting testimonies, and supporting courtroom visualization (not as standalone forensic evidence). The essay also discusses main risks, such as generative hallucinations, uncertainty modeling as a possible mitigation, and confirmation bias in juries.

### Proposed Forensic Pipeline

1. **3D Scene Acquisition:** Capture the crime scene geometry as a dense 3D point cloud via Terrestrial Laser Scanning (TLS).
2. **Viewpoint Projection:** Place a virtual camera at the witness's reported position and height to render a 2D depth map.
3. **Conditioned Synthesis:** Pass the depth map to ControlNet and the eyewitness description to CLIP/LDM to reconstruct a 2D view consistent with the physical environment.

---

## Repository Structure

- `ATDS_essay_RiccardoPilan.pdf` – Complete essay formatted in CVPR style (5 pages).
- `latex/` – LaTeX source (`ATDS_essay_RiccardoPilan.tex`), BibTeX references (`ATDS_essay_RiccardoPilan.bib`), architecture figures (`ldm_arch.png`, `controlnet_arch.png`), and CVPR style files (`cvpr.sty`, `cvpr_eso.sty`, `eso-pic.sty`, `ieee_fullname.bst`).
