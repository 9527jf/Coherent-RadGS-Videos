# Coherent-RadGS

> ### [Code coming soon](Code%20coming%20soon.md)
> We will make the Coherent-RadGS source code publicly available upon acceptance of the manuscript.

Coherent-RadGS estimates the change in integrated lung lesion attenuation during radiotherapy from a planning CT, its lesion contour, and sparse follow-up kV projections. Respiratory motion changes the X-ray path through nearby tissue and can mask a true decrease in lesion attenuation even when the lesion is accurately localized.

[Supplementary figures](#supplementary-figures) · [Risk score formulas](preacquisition-risk.md) · [Supplementary videos S1–S4](#supplementary-videos) · [Public data sources](#public-data-sources)

## How motion affects the attenuation estimate

![A ray crosses a rib and a lung lesion. The schematic shows how motion can mimic a change in attenuation, how risk depends on scan geometry, and how Coherent-RadGS estimates lesion change.](figures/fig_s1_motion_attenuation.png)

**Supplementary Figure S-1.** Moving a rib along a shared X-ray path can make a stable lesion appear to change or cancel a true decrease in attenuation. Coherent-RadGS represents motion by changes in Gaussian position and shape. It estimates attenuation changes from the remaining projection signal.

The planning CT and lesion contour were cropped and annotated from Hugo et al., 4D-Lung (TCIA). The measured kV view comes from a different patient in the POPI dataset. The case 107 readouts come from simulated projections. The Gaussian schematics were generated with OpenAI ImageGen. [4D-Lung source](https://doi.org/10.7937/K9/TCIA.2016.ELN8YGLE) · [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

## Acquisition geometry and quantification error

![Four panels compare reconstruction errors across scan arcs, predicted risk against voxel reconstruction error, responses to imposed attenuation changes, and the effect of the sign of motion bias.](figures/fig_en_lidc.png)

**Manuscript Figure 4.** In ten LIDC-IDRI cases, four changes in attenuation were imposed on real lung nodules. A risk score computed before reconstruction was positively associated with the quantification error of the voxel-based method Voxel-ADRIC (Spearman ρ = 0.634 across 30 patient–arc combinations). Coherent-RadGS had lower mean error with the wide arc than with either narrow arc. The predicted ordering of the two narrow arcs did not hold for Coherent-RadGS.

## Supplementary figures

<a href="figures/fig_s4b_signed_bias.png"><img src="figures/fig_s4b_signed_bias.png" width="520" alt="Predicted versus measured signed bias for lesions in the central lung and near the pleura under first-order deformation."></a>

**Figure S-4(b).** Predicted and measured signed attenuation biases were positively correlated in the first-order deformation model (Spearman ρ = 0.559 across 90 runs from 15 patients). The median within-patient correlation was 0.714.

<a href="figures/fig_s3b_nested_views.png"><img src="figures/fig_s3b_nested_views.png" width="520" alt="Effective information and mean absolute error for six cases reconstructed with nested sets of 3, 6, 12 and 24 views."></a>

**Figure S-3(b).** Effective information increased with added views in all six cases. From 12 to 24 views, mean absolute error fell slightly for the five larger lesions but rose from 6.75 to 8.97 percentage points across all six when the 0.64 cm³ nodule crossed the detection threshold.

## Supplementary videos

[Download Videos S1–S4 from Release v1.0](https://github.com/9527jf/Coherent-RadGS-Videos/releases/tag/v1.0). The four MP4 files are listed under **Assets**.

| Video | Duration | What to look for |
| --- | --- | --- |
| [S1. Measured Elekta projections](https://github.com/9527jf/Coherent-RadGS-Videos/releases/download/v1.0/Video_S1_Real_Elekta_5Phase_Respiratory.mp4) | 18 s | Five POPI respiratory-phase reconstructions appear on the left. The right panel compares six methods against the same held-out radiograph at 89.3°. The dashed line is a display reference. |
| [S2. Controlled attenuation recovery](https://github.com/9527jf/Coherent-RadGS-Videos/releases/download/v1.0/Video_S2_Controlled_Motion_vs_Attenuation_3DSweep.mp4) | 20 s | The first ten seconds show pure motion in Case 107. The second half adds a known 40.1% decrease in lesion attenuation. The lower panels color differences of 65 HU or more in magnitude on a shared reference image. |
| [S3. Gaussian displacement and attenuation](https://github.com/9527jf/Coherent-RadGS-Videos/releases/download/v1.0/Video_S3_3DGS_Motion_Attenuation_Decoupling.mp4) | 18 s | Two reconstructions of the same controlled case are shown with a rotating camera. The animation scales the estimated displacement field over a cycle. The counts use all 32,000 primitives and report those outside the baseline target with an absolute log-weight change above 0.10. The display subsamples the background anatomy and, for L1-VarPro, the highlighted background points. |
| [S4. Paired clinical CT](https://github.com/9527jf/Coherent-RadGS-Videos/releases/download/v1.0/Video_S4_TriHospital_Clinical_3DSweep.mp4) | 21 s | The three seven-second segments show same-day repeat CT, week-four follow-up and deep inspiration. Each row compares a follow-up CT reference with five reconstructions. The week-four example uses a physician-drawn follow-up contour for the displayed attenuation ratio. The Sydney drift reported in the heading is a 16-patient mean. |

All four videos are silent H.264/AVC MP4 files, 1600 × 900 pixels at 24 frames/s. S1 uses measured kV projections. S2 and S3 share a controlled case with a known attenuation change. S4 uses clinical CT pairs and CT-derived projections.

## Public data sources

The study uses publicly available research datasets. The links below lead to the original providers.

| Contribution to the study | Source |
| --- | --- |
| Planning CT, lesion contours, and longitudinal CT pairs | Hugo et al., [4D-Lung, TCIA](https://www.cancerimagingarchive.net/collection/4d-lung/) |
| Lung nodule CTs and radiologist annotations for the external validation in Figure 4 | Armato et al., [LIDC-IDRI, TCIA](https://www.cancerimagingarchive.net/collection/lidc-idri/) |
| Same-day repeat lung CTs shown in Video S4 | [RIDER Lung CT, TCIA](https://www.cancerimagingarchive.net/collection/rider-lung-ct/) |
| Inspiratory and expiratory breath-hold CTs for the Sydney comparison in Video S4 | [CT vs PET Ventilation Imaging, TCIA](https://www.cancerimagingarchive.net/collection/ct-vs-pet-ventilation-imaging/) |
| Measured Elekta kV projections shown in Figure S-1 and Video S1 | [POPI projection data, Reconstruction Toolkit](https://github.com/RTKConsortium/RTK/blob/main/applications/rtkfourdfdk/README.md) |
| Thoracic 4DCTs and expert landmarks for respiratory registration evaluation | [DIR-Lab 4DCT, Emory University](https://med.emory.edu/departments/radiation-oncology/research-laboratories/deformable-image-registration/downloads-and-reference-data/4dct.html) |
