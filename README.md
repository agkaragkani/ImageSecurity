# Imaging Security: Deepfake Creation & Detection Analysis

**Author:** Gkaragkani Alexandra
**Course:** Imaging Security

## 📌 Project Overview
This project explores the mechanics, applications, and detection of deepfake technology. The study compares two primary manipulation techniques—**Face-Reenactment** and **Face-Swapping**—and evaluates their performance against both automated detection models and human visual perception.

## 🧠 Key Concepts

### 1. Techniques Analyzed
**Face-Reenactment:** A method that swaps facial expressions and movements between two people. It involves aligning faces and transferring motion so the target mimics the source's expressions.
**Face-Swap:** A technique used to completely switch one person's face with another's. It blends the new face onto the target while preserving the original movements and expressions.

### 2. Input Data Requirements
**Source Data:** The content providing the facial features (for swapping) or expressions (for reenactment) to be transferred.
**Target Data (Pilot/Driving Frame):** The video or image onto which the source features are applied.

## 🧪 Experiments & Methodology

### Task 1: Detection Analysis
I tested various manipulated videos against deepfake detection models, including **Avatarify**, **Deepware**, **Seferbekov**, and **Ensemble**.

**Key Findings:**
**Face-Reenactment:** This method was less likely to be detected by software compared to face-swapping, likely due to the smaller changes introduced to the footage.
**Face-Swap:** While detectors flagged these more often, this technique provided a smoother, more natural-looking result that is better at fooling human viewers.

### Task 2: The "Oscar" Challenge
The objective was to create a realistic deepfake using footage from Oscar ceremonies. I tested multiple subjects, including Olivia Colman and Jennifer Lawrence.

**Results:**
**Olivia Colman Test:** Passed deepfake detectors successfully but failed to look realistic to the human eye.
**Jennifer Lawrence Test (Selected):** Although flagged by detectors (97% detection rate by Ensemble), the visual blending was seamless enough to potentially mislead real people.

## 📊 Conclusions & Limitations
The project concluded that passing a deepfake detector does not essentially equate to visual realism.

**Choice of Method:** Face-swapping was selected as the superior method for this challenge because it preserved facial expressions and integrated better with the context of the target video.
**Detection Factors:** The final video did not pass automated detection due to imperfect lighting matching, angle disparities between source/target, and alignment issues.
**Future Improvements:** Better results could be achieved by enhancing face alignment algorithms and synchronizing facial movements more arguably with the audio.

## ⚠️ Ethical Considerations
While deepfake generators are valuable for filmmaking and visual effects, they pose significant risks regarding misinformation, identity theft, and non-consensual content. It is crucial to address these ethical implications and implement measures to minimize misuse.
