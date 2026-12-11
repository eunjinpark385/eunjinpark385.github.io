---
layout: page
title: BornToBe
description: Face shape classification model (VGG-16 + TFLite) and Android styling app
img: https://raw.githubusercontent.com/eunjinpark385/face_analysis_model/main/img/model.png
importance: 2
category: undergraduate
related_publications: false
---

**Period:** Mar. 2024 - Dec. 2024 | **Role:** Team Member, Presenter | **GitHub:** [BornToBe](https://github.com/eunjinpark385/BornToBe) · [face_analysis_model](https://github.com/eunjinpark385/face_analysis_model)

### Overview

Built an end-to-end Android application that analyzes user-submitted face and hand photos to classify face shape and body type for personalized styling recommendations. Presented at the KIPS Annual Conference (Oct. 2024).

### Face Shape Classification Pipeline

- **Dataset:** 4,703 images (Kaggle + Korean celeb face shape datasets across 4 classes: Oval 1,138 / Oblong 1,159 / Square 1,197 / Round 1,209); 4,552 usable images after MTCNN filtering (Train 2,912 / Val 728 / Test 912).
- **Preprocessing:** MTCNN face detection followed by aspect-ratio-preserving resize and crop (`224x224x3`) to avoid facial geometry distortion.
- **Model & On-device Inference:** Fine-tuned VGGFace-pretrained VGG-16 (`Flatten -> Dense(64) -> Dropout -> Dense(4)`), achieving ~90% accuracy across classes. Exported to TensorFlow Lite (`.tflite`) and executed on-device via `TensorBuffer` and the TFLite Interpreter (`FaceAnalysisActivity`).

### Hand Landmark & Body Shape Analysis

- **MediaPipe Pipeline (`HandLandmarkerHelper`):** Converts user and reference hand images to `MPImage` via `BitmapImageBuilder` and extracts 21 hand landmarks.
- **Geometric Classification (`HandAnalysisHelper`):** Computes 3 key distances (`calDistance()` - hand length, hand width, middle finger length) against a reference image (`small` / `middle` / `big`) to classify body shape into `Straight`, `Natural`, or `Wave`.
- **App Integration:** Implemented authentication, auto-login routing (`SplashActivity`), and Firestore persistence in Kotlin.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="https://raw.githubusercontent.com/eunjinpark385/face_analysis_model/main/img/model.png" alt="VGG-16 model architecture">
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="https://raw.githubusercontent.com/eunjinpark385/face_analysis_model/main/img/output.png" alt="Training result">
  </div>
</div>
