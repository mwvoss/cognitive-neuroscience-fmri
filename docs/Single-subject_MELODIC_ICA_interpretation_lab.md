# Lab: Single-Subject Resting-State fMRI — Interpreting MELODIC ICA Components

**By the end of this practical you should be able to:**

- [ ] navigate the HTML report from your 20-component single-subject MELODIC analysis
- [ ] interpret the spatial map, time course, and power spectrum of an ICA component
- [ ] identify plausible default mode (DMN) and visual network components using their anatomy
- [ ] identify a likely head-motion component by comparing its time course with the participant's motion plots
- [ ] identify a likely physiological-noise component using its spatial pattern and a repeating or sawtooth-like time course
- [ ] explain why no single plot proves that a component represents neural activity or noise

**Open your MELODIC results:**

- Navigate to the `melodic_c20` output directory you created in the previous lab.
- Open the MELODIC HTML report (`report/index.html`) in a web browser.
- Browse the 20 components. For each component, inspect its **spatial map**, **time course**, and **power spectrum**.
- Keep the report open while you work through the questions below. You will submit PDF copies of selected component pages to ICON.

---

# Lab: Single-Subject MELODIC ICA — How to Read the Results

## Learning Objectives

Our previous lab focused on **running** ICA and finding a sensorimotor network. Today we will focus on **interpreting** what ICA found. Some components resemble recognizable functional brain networks; others reflect motion, physiological fluctuations, or other sources of noise.

## 1. Guide to Interpreting Each Component

### A. Spatial map: Where in the brain does this component appear?

The spatial map shows where the component's BOLD signal pattern is expressed. It is **not** a task-activation map and does not indicate activation relative to a task baseline.

**Checklist**

- [ ] Is the component concentrated in gray matter, or does it mainly follow the brain's outer edges, ventricles, or large blood vessels?
- [ ] Does it involve one region or several anatomically separated regions?
- [ ] Does its anatomy resemble a familiar functional network (such as the DMN or visual network)?
- [ ] Are there patterns that might indicate noise, such as edge-related signal or unusual stripes?

**What to look for**

- **Plausible neural network:** A recognizable distribution across cortical gray matter, sometimes in distant regions that fluctuate together.
- **Possible noise:** Strong signal around brain edges, ventricles, vessels, or unusual nonanatomical patterns.

**Important:** Spatial maps are usually the most useful starting point for recognizing a network, but anatomy alone is not proof that a component is neural.

### B. Time course: How does the component's signal change over the scan?

The time course shows how the contribution of a component varies across successive fMRI volumes. The horizontal axis represents time (or volume number); the vertical axis shows the component's relative signal variation, **not** the percent of brain activated.

**Checklist**

- [ ] Are the fluctuations gradual or do they contain sudden spikes or steps?
- [ ] Is there a repeating pattern, such as a regular or sawtooth-like waveform?
- [ ] Do abrupt changes occur at the same points in the scan as changes in the head-motion plots?

**What to look for**

- **Possible neural signal:** Fluctuations that do not obviously track sudden head movements or a highly repetitive artifact pattern.
- **Possible head-motion noise:** Sharp changes or spikes that line up with movement events.
- **Possible physiological noise:** A conspicuous repeating or sawtooth-like pattern, especially when paired with a spatial distribution involving vessels, ventricles, or brain edges.

**Important:** A sawtooth-like time course is a **clue**, not a unique signature of physiological noise. Physiological effects can also appear slow or irregular, and other artifacts can look repetitive.

### C. Power spectrum: At what frequencies does the signal fluctuate?

The power spectrum summarizes the frequencies present in the component's time course.

- **X-axis — frequency (Hz):** How many cycles occur per second. In the MELODIC plots, read the axis label carefully: if it says `Frequency (in Hz / 100)`, a displayed value of `2` means **0.02 Hz**, not 2 Hz.
- **Y-axis — power:** How much of the component's time-course variation occurs at each frequency. A tall peak means that frequency contributes strongly to the signal.
- **Frequency and period:** `period (seconds) = 1 / frequency (Hz)`. A fluctuation at **0.02 Hz** repeats about every **50 seconds**; a fluctuation at **0.10 Hz** repeats about every **10 seconds**.

**Checklist**

- [ ] Is most of the power concentrated at relatively low frequencies, or is it spread into higher frequencies?
- [ ] Are there one or more sharp peaks suggesting a repeating rhythm?
- [ ] Does the spectrum support or complicate your interpretation of the spatial map and time course?

**What to look for**

- Resting-state BOLD networks often show substantial **low-frequency** power (commonly around 0.01–0.1 Hz).
- Noise can also have low-frequency power; physiological rhythms may appear at unexpected frequencies because of fMRI sampling (aliasing).
- **Do not classify a component as neural or noise based on its power spectrum alone.**

---

## 2. Identify the Default Mode Network (DMN)

**Question: Which component has a spatial pattern consistent with the default mode network?**

### Checklist

- [ ] Browse the spatial maps of the 20 components.
- [ ] Look for the **posterior cingulate cortex/precuneus** along the medial posterior brain.
- [ ] Look for **medial prefrontal cortex** and/or **lateral parietal** regions.
- [ ] Inspect the component's time course and power spectrum.
- [ ] Record the component number from **your** report.

### Example axial views of the default mode network

![Illustrative axial views highlighting regions commonly associated with the default mode network](images/5_melodic_interp_dmn-example.png)

*Illustrative reference only, not a MELODIC result from our participant. Use the labeled regions as anatomical clues; the exact location, extent, and number of clusters in your ICA component may differ. The DMN is distributed across several regions, which may not all be visible in one axial slice.*

### What to look for

- A distributed network that includes characteristic DMN regions, rather than a single isolated spot.
- Not every single-subject component will contain every DMN region; ICA can split a network into multiple components.

**Component number:** __________

**Your observations:** Which anatomical regions support your DMN identification? What do the time course and power spectrum add to your interpretation?

---

## 3. Identify the Visual Network

**Question: Which component has a spatial pattern consistent with the visual network?**

### Checklist

- [ ] Look for signal concentrated in the **occipital cortex**, toward the back of the brain.
- [ ] Check whether the pattern involves visual cortical regions in one or both hemispheres.
- [ ] Inspect the component's time course and power spectrum.
- [ ] Record the component number.

### What to look for

- A plausible gray-matter pattern in occipital visual cortex.
- Visual cortex can appear in more than one ICA component; choose the best-supported example and explain why.

**Component number:** __________

**Your observations:** What anatomical features identify this as a visual network? How is this map different from a task-based visual activation map?

---

## 4. Identify a Likely Head-Motion Noise Component

**Question: Can you find a component whose time course changes at the same points as the participant's head movement?**

### Checklist

- [ ] Find the **motion plots** from your MELODIC preprocessing output (or the motion-correction report supplied by your instructor).
- [ ] Examine the motion traces for abrupt changes, spikes, or periods of greater movement.
- [ ] Return to the MELODIC component pages and look for a component with abrupt time-course changes at similar points.
- [ ] Compare **the same scan time or volume positions** across the two plots; account for the five initial volumes deleted during preprocessing if the plots use different starting points.
- [ ] Check the component's spatial map for edge-related or other suspicious patterns.
- [ ] Record the component number and describe the correspondence you found.

### What to look for

- Motion artifacts can produce sharp signal changes at the same time as head displacement, although a motion-related component need not look like a motion trace in every detail.
- A match in timing is stronger evidence when supported by a suspicious spatial map.
- The time courses do **not** have to have the same sign or amplitude; look for **coinciding events**, not identical lines.

**Component number:** __________

**Your observations:** Identify one or two points in the scan where changes in the component time course align with changes in the motion trace. What does the spatial map show?

---

## 5. Identify a Likely Physiological-Noise Component

**Question: Can you find a component with a repeating, sawtooth-like time course that may reflect physiological noise?**

### Checklist

- [ ] Browse the component time courses for a conspicuous **repeating or sawtooth-like** pattern.
- [ ] Examine the power spectrum for evidence of a strong rhythmic contribution.
- [ ] Check the spatial map: does it emphasize ventricles, vessels, brain edges, or other regions less typical of a cortical functional network?
- [ ] Record the component number.

### What to look for

- Physiological processes such as breathing and heartbeat can influence the BOLD signal.
- A regular, sawtooth-like waveform may suggest physiological contamination **in this dataset**, but the shape alone cannot establish its source.
- Without recordings of breathing or cardiac activity, label the component **likely physiological noise**, not definitively respiratory or cardiac noise.

**Component number:** __________

**Your observations:** Describe the repeating pattern in the time course. What evidence from the spatial map and power spectrum supports your classification? What uncertainty remains?

---

## 6. Compare Your Four Components

Complete the table using the components you selected.

| Component classification | Component # | Most important spatial clue | Time-course or power-spectrum clue |
|---|---|---|---|
| Default mode network | | | |
| Visual network | | | |
| Likely head-motion noise | | | |
| Likely physiological noise | | | |

### Reflection Questions

**1.** Why is the **spatial map** particularly helpful for distinguishing the DMN from the visual network?

**2.** Why is the **time course** particularly helpful for identifying motion-related noise when you also have a head-motion trace?

**3.** Can a component have mostly low-frequency power and still be noise? Explain briefly.

**4.** In task-based FEAT, we used an experimental model to identify brain responses. In resting-state MELODIC, what information allows us to identify functional networks without a task model?

---

## Lab Submission: Evidence of Completion

Submit **two PDFs** to the lab assignment on ICON:

1. **Default mode network (DMN):** Print and save as a **PDF** the component page from your MELODIC HTML report that you identify as the DMN. Make sure the **component number and spatial map** are visible. The TA will check for a plausible DMN pattern, including posterior cingulate/precuneus and medial prefrontal cortex.
2. **Likely head-motion artifact ("ring of fire"):** Print and save as a **PDF** a component page showing a **ring-of-fire spatial pattern**, with signal concentrated around the outer edges of the brain. Make sure the **component number, spatial map, and time course** are visible. The TA will check for an edge-dominated pattern consistent with motion-related artifact.

Continue to complete the visual-network, physiological-noise, comparison-table, and reflection activities during lab, but **you do not need to submit additional PDFs or written responses**.

**Note:** A ring-of-fire map suggests artifact but does not prove head motion caused it. Compare its time course with the head-motion plot as part of the lab exercise. Component numbers may differ across analyses; grading is based on recognizable spatial patterns, not matching a particular component number.

---

## Key Takeaway

**ICA separates resting-state fMRI data into components, but it does not automatically tell us which components are neural networks and which are noise.** We interpret components by combining their **spatial maps**, **time courses**, and **power spectra**, and by comparing them with other evidence such as head-motion estimates. The same resting-state dataset can reveal recognizable functional networks and signals that should not be interpreted as neural activity.
