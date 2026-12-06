# Lab: Resting-State fMRI — Seed-Based Functional Connectivity with Neurosynth

**By the end of this practical you should be able to:**

- [ ] identify regions of interest (ROIs) using MNI coordinates reported in a research paper
- [ ] download resting-state functional connectivity maps from Neurosynth and view them in FSLeyes
- [ ] compare connectivity patterns across seed regions using a common display scale
- [ ] extract connectivity values at predefined motor cortex coordinates
- [ ] evaluate whether independent resting-state data support predictions from a published study
- [ ] explain how seed-based functional connectivity differs from ICA

**Before you begin:**

- Open Yoon, Jung, & Dilks (2026), [Dissociable systems for visually guided navigation versus reaching and grasping in human parietal cortex](https://doi.org/10.1093/cercor/bhag050).
- Open [Neurosynth](https://www.neurosynth.org/) and FSLeyes.
- Locate the shared class data table provided by your instructor.
- Your group will be assigned one of the following tasks.

| Group | Seed maps | M1 targets | Values |
|---|---|---|---:|
| 1 | Left and right SPL | Bilateral arm and leg | 8 |
| 2 | Left and right SPOC | Bilateral arm and leg | 8 |
| 3 | All four seeds | Bilateral hand and foot | 16 |

Groups 1 and 2 will also lead the whole-brain map comparison; Group 3 will lead the somatotopic extension. Share the four downloaded maps so no group needs to download them twice.

---

## 1. From the Paper to a Prediction

In our previous lab, we used MELODIC ICA to identify networks of brain regions with shared patterns of BOLD signal fluctuation. Today we will start with specific brain regions and ask which other regions have BOLD signals that fluctuate with them.

This is called **seed-based functional connectivity**. The seed is a predefined region of interest (ROI). A typical seed-based analysis correlates the seed's BOLD time course with the time course at each voxel in the brain. The resulting map describes the spatial distribution of these relationships.

We will investigate the **superior parietal lobule (SPL)** and **superior parieto-occipital cortex (SPOC)** using independent resting-state data available through Neurosynth.

### A. Locate the seed regions

**Checklist**

- [ ] Find the mean MNI coordinates for left and right SPL and SPOC in the caption of **Figure 2 (p. 4)**.
- [ ] Read the Data analysis section (pp. 3–4). Which task contrasts defined SPL and SPOC? Why did the authors use separate halves of the task data to define ROIs and estimate responses?
- [ ] Record the coordinates and identify the source (table, figure, or page).
- [ ] If a coordinate is not reported, ask your instructor rather than assuming that the opposite hemisphere is an exact mirror image.

| Seed region | MNI X | MNI Y | MNI Z | Source in paper |
|---|---|---|---|---|
| Left SPL | | | | |
| Right SPL | | | | |
| Left SPOC | | | | |
| Right SPOC | | | | |

### B. Make a prediction

**Question: Based on the paper, how do you expect SPL and SPOC to differ in their functional connectivity with primary motor cortex?**

Examine **Figure 4** (task responses) and **Figure 6** (resting-state connectivity). What is the double dissociation in each figure? Before looking at the maps, predict the relative connectivity with arm and leg M1 for each seed. Does the paper predict a difference between hemispheres? Hand and foot are an exploratory extension, motivated by the Discussion (pp. 7–8), rather than separate targets tested in the paper.

**Your prediction:** __________

**Evidence from the paper that supports your prediction:** __________

---

## 2. Download a Resting-State Functional Connectivity Map

Neurosynth provides several types of information about a brain location. For this lab, we want the **resting-state functional connectivity map**, not the meta-analytic coactivation map or a map of studies reporting activation near the coordinate.

### Checklist

- [ ] Go to [Neurosynth Locations](https://www.neurosynth.org/locations/).
- [ ] Enter the X, Y, and Z coordinates for your assigned seed region. Alternatively, use the location URL format illustrated by [this example](https://www.neurosynth.org/locations/-22_-84_34_6/). Replace the three coordinates with the nearest even-millimeter coordinates on the 2-mm grid (for example, -21.4, -84.7, 34.3 becomes -22, -84, 34). Record the actual location returned by Neurosynth; verify it against the paper and template.
- [ ] Find the resting-state functional connectivity map for that location.
- [ ] Download the NIfTI image (`.nii` or `.nii.gz`), rather than a screenshot of the map.
- [ ] Save it with a descriptive name, such as `L_SPL_FC.nii.gz` (preserve the original file extension).
- [ ] Record the map's statistic or units if documented, and the seed definition if available. If the units are not documented, record them as unknown.

**Assigned seeds and actual Neurosynth coordinates:** __________

**Map units/statistic:** __________

**Important:** The radius used in the Neurosynth location search identifies nearby reported activation foci. Do not assume that it also defines the resting-state connectivity seed. These maps are precomputed from independent data; we are not calculating correlations from our own participant's time series today.

---

## 3. View and Compare Connectivity Maps in FSLeyes

### A. Load your map

**Checklist**

- [ ] Open FSLeyes and load the MNI152 standard-space anatomical template (for example, using **File > Add standard**).
- [ ] Add your downloaded connectivity image using **File > Add overlay**.
- [ ] Select the connectivity image in the overlay list.
- [ ] Navigate to your seed's MNI coordinates using the world-location fields (millimeters), not the voxel-location fields.
- [ ] Check that the crosshairs are in the expected anatomical region.
- [ ] Use the axial, sagittal, and coronal views to explore the map.
- [ ] Use the display range, color map, and clipping threshold agreed upon by the class. Use the same settings for all four maps, assuming their units are comparable.

### B. Describe the spatial pattern

**What to look for**

- Connectivity with nearby and distant parietal regions.
- Connectivity with frontal and sensorimotor regions.
- Connectivity with occipital or visual regions.
- Whether the pattern is predominantly in the same hemisphere or distributed across both hemispheres.

**Your observations:** Which anatomical regions show prominent positive connectivity with your seed? Which regions are less prominent?

### C. Compare across groups

Groups 1 and 2: compare the left and right maps for your region and share them with Group 3. Load or view the four maps using the same display settings. Toggle overlays on and off at the same anatomical location to compare them.

| Seed | Prominent connected regions | Same hemisphere or bilateral? | Distinctive features |
|---|---|---|---|
| Left SPL | | | |
| Right SPL | | | |
| Left SPOC | | | |
| Right SPOC | | | |

**Question:** What features of the maps are shared by SPL and SPOC, and what features distinguish them? Are these patterns consistent with the paper?

**Important:** These are connectivity maps, not task-activation maps. A stronger positive value indicates a stronger positive relationship between BOLD signals (assuming a correlation-based statistic), not greater activation during a movement or evidence of a direct anatomical connection.

---

## 4. Quantify Connectivity with Primary Motor Cortex (M1)

Examine **Figure 3 (p. 5)**. The authors used a motor localizer in which participants lifted their left or right arm or leg to define individual motor ROIs. We will instead use fixed standard-space coordinates. Primary motor cortex is organized somatotopically: different portions of the precentral gyrus and paracentral lobule are associated with different body representations. We will use this organization to define a common set of target locations for all four seed maps.

### A. Target coordinates

| M1 representation | Left hemisphere (X, Y, Z) | Right hemisphere (X, Y, Z) |
|---|---|---|
| Arm | -28, -24, 62 | 28, -24, 62 |
| Hand | -38, -24, 56 | 38, -24, 56 |
| Leg | -12, -28, 70 | 12, -28, 70 |
| Foot | -8, -30, 72 | 8, -30, 72 |

*These are approximate teaching landmarks in MNI152 space, not validated functional localizer peaks or necessarily the ROIs used in the paper. The leg and foot locations are particularly close together. Inspect their anatomy and consider the limitations of distinguishing them at the resolution of the maps.*

### B. Extract connectivity values in FSLeyes

**Question: Does your seed show stronger connectivity with some body representations than others?**

**Checklist**

- [ ] Select your seed's connectivity overlay in the overlay list.
- [ ] Enter the world coordinates for the first M1 target in the location panel.
- [ ] Check the crosshairs against the anatomical template.
- [ ] Read the image value at that location for the **connectivity overlay**, not the anatomical template.
- [ ] Record the signed value, including negative or zero values. A voxel hidden by the display threshold may still have a nonzero value.
- [ ] Repeat for the four target locations assigned to your group, keeping the same seed overlay selected. Then repeat for each assigned seed map.
- [ ] Enter your values in the assigned cells of the shared class table. Use NA for unavailable or out-of-coverage values, not zero.

### C. Shared class data table

Groups 1 and 2 complete the arm and leg rows for their respective seed columns. Group 3 completes the hand and foot rows for all four columns. Together we will construct a **seed-to-target connectivity matrix**.

| Target ROI | Left SPL | Right SPL | Left SPOC | Right SPOC |
|---|---:|---:|---:|---:|
| Left M1 — arm | | | | |
| Left M1 — hand | | | | |
| Left M1 — leg | | | | |
| Left M1 — foot | | | | |
| Right M1 — arm | | | | |
| Right M1 — hand | | | | |
| Right M1 — leg | | | | |
| Right M1 — foot | | | | |

**Map units/statistic:** __________

If the shared table uses conditional formatting, use a common color scale across all four columns to visualize the pattern of connectivity. If values include both positive and negative correlations, use a diverging scale centered at zero.

---

## 5. Interpret the Class Results

### A. Compare with Figure 6

Calculate the mean of the four arm values for SPL (two seeds × two target hemispheres), then the mean of the four leg values. Repeat for SPOC. Do not substitute zeros for missing values; report how many values contributed.

| Seed region | Mean arm FC | Mean leg FC | Leg minus arm FC |
|---|---:|---:|---:|
| SPL | | | |
| SPOC | | | |

- [ ] Plot the four means as grouped bars, following the layout of Figure 6 (no error bars, because we do not have participant-level data).
- [ ] Does the leg-minus-arm difference reverse sign between SPL and SPOC?
- [ ] Compare this pattern with Figure 6, not the absolute magnitudes.

### B. Extend the analysis

- [ ] Compare SPL and SPOC for each M1 target in the same hemisphere.
- [ ] Compare arm and hand connectivity with leg and foot connectivity within each seed map.
- [ ] Compare connectivity with targets in the same versus opposite hemisphere as the seed.
- [ ] Return to your original prediction and the findings in the paper.

**Your observations:** Which differences are most consistent with your prediction? Which are unexpected? Refer to specific values from the class table.

**Important:** Yoon et al. averaged BOLD time series within individually localized ROIs, computed partial correlations controlling for the remaining ROIs, Fisher-transformed correlations, and averaged within- and between-hemisphere connections. Our approach uses precomputed standard-space seed maps and single target voxels; it does not reproduce those partial correlations. Our table contains values from group-level connectivity maps, not individual participant data. We can compare patterns descriptively, but we cannot establish statistical significance or a formal replication from these values alone.

---

## 6. Reflection Questions

**1.** Do SPL and SPOC show different patterns of connectivity with the motor cortex representations? How do the results compare with the paper?

**2.** Are the patterns similar for the left and right hemispheres? Is connectivity generally stronger with targets in the same hemisphere as the seed?

**3.** Today we extracted a value from a single voxel near each target coordinate. What might change if we averaged connectivity values within a 5 mm spherical ROI instead? Consider both the benefits and the possibility of overlap between nearby ROIs.

**4.** If a seed shows stronger resting-state connectivity with the hand representation than the foot representation, does this necessarily mean that the seed is more active during hand movement? Explain.

**5.** If our results differ from the paper, what differences in participants, ROI definitions, imaging methods, or analysis might explain this?

**6.** In our previous lab, MELODIC identified networks without specifying a seed region. How does the seed-based approach we used today differ from ICA? When might you prefer one approach over the other?

---

## Lab Submission: Evidence of Completion

- Complete your group's assigned cells in the shared class connectivity table.
- Save a screenshot of one of your assigned seed connectivity maps in FSLeyes, with the overlay name, anatomical views, and display scale visible.
- Be prepared to share one finding that supports or challenges a prediction from the paper during the class discussion.

Submit the screenshot to ICON as directed by your instructor. Complete the remaining activities and reflection questions during lab.

---

## Key Takeaway

**Seed-based functional connectivity starts with an anatomically or functionally defined region and asks which other regions show related BOLD signal fluctuations. ICA starts with the data and identifies shared patterns of fluctuation without requiring a predefined seed.** Both approaches help us study functional brain networks, but the choice of ROI, the definition of connectivity, and the evidence used to interpret a map influence the conclusions we can draw.
