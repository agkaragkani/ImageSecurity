# Imaging Security: Deepfake Creation & Detection Analysis

[cite_start]**Author:** Gkaragkani Alexandra [cite: 3]  
[cite_start]**Course:** Imaging Security [cite: 1]

## 📌 Project Overview
This project explores the mechanics, applications, and detection of deepfake technology. [cite_start]The study compares two primary manipulation techniques—**Face-Reenactment** and **Face-Swapping**—and evaluates their performance against both automated detection models and human visual perception[cite: 2, 4].

## 🧠 Key Concepts

### 1. Techniques Analyzed
* [cite_start]**Face-Reenactment:** A method that swaps facial expressions and movements between two people[cite: 5]. [cite_start]It involves aligning faces and transferring motion so the target mimics the source's expressions[cite: 6, 7].
* [cite_start]**Face-Swap:** A technique used to completely switch one person's face with another's[cite: 8]. [cite_start]It blends the new face onto the target while preserving the original movements and expressions[cite: 9].

### 2. Input Data Requirements
* [cite_start]**Source Data:** The content providing the facial features (for swapping) or expressions (for reenactment) to be transferred[cite: 20, 21].
* [cite_start]**Target Data (Pilot/Driving Frame):** The video or image onto which the source features are applied[cite: 24].

## 🧪 Experiments & Methodology

### Task 1: Detection Analysis
[cite_start]I tested various manipulated videos against deepfake detection models, including **Avatarify**, **Deepware**, **Seferbekov**, and **Ensemble**[cite: 49, 53, 54, 60].

**Key Findings:**
* [cite_start]**Face-Reenactment:** This method was less likely to be detected by software compared to face-swapping, likely due to the smaller changes introduced to the footage[cite: 266, 267].
* [cite_start]**Face-Swap:** While detectors flagged these more often, this technique provided a smoother, more natural-looking result that is better at fooling human viewers[cite: 269].

### Task 2: The "Oscar" Challenge
[cite_start]The objective was to create a realistic deepfake using footage from Oscar ceremonies[cite: 271, 326]. [cite_start]I tested multiple subjects, including Olivia Colman and Jennifer Lawrence[cite: 272, 273].

**Results:**
* [cite_start]**Olivia Colman Test:** Passed deepfake detectors successfully but failed to look realistic to the human eye[cite: 272].
* [cite_start]**Jennifer Lawrence Test (Selected):** Although flagged by detectors (97% detection rate by Ensemble), the visual blending was seamless enough to potentially mislead real people[cite: 273, 324].

## 📊 Conclusions & Limitations
[cite_start]The project concluded that passing a deepfake detector does not essentially equate to visual realism[cite: 272].

* [cite_start]**Choice of Method:** Face-swapping was selected as the superior method for this challenge because it preserved facial expressions and integrated better with the context of the target video[cite: 332].
* [cite_start]**Detection Factors:** The final video did not pass automated detection due to imperfect lighting matching, angle disparities between source/target, and alignment issues[cite: 337, 338, 339].
* [cite_start]**Future Improvements:** Better results could be achieved by enhancing face alignment algorithms and synchronizing facial movements more arguably with the audio[cite: 344, 345].

## ⚠️ Ethical Considerations
[cite_start]While deepfake generators are valuable for filmmaking and visual effects, they pose significant risks regarding misinformation, identity theft, and non-consensual content[cite: 28, 31, 35]. [cite_start]It is crucial to address these ethical implications and implement measures to minimize misuse[cite: 36].