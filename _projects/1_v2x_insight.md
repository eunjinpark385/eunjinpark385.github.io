---
layout: page
title: V2X_insight
description: Abnormal driving event prediction from 10-second V2X time-series messages
img: https://raw.githubusercontent.com/eunjinpark385/V2X_insight/main/img/output.png
importance: 1
category: undergraduate
related_publications: false
---

**Period:** Oct. 2024 - Dec. 2024 | **Role:** Developer, Presenter | **GitHub:** [eunjinpark385/V2X_insight](https://github.com/eunjinpark385/V2X_insight)

### Problem & Motivation

Conventional road-safety systems rely on costly, range-limited sensors (camera, radar) and often react after an incident. This project explores roadside unit (RSU) V2X time-series messages (10-second vehicle trajectories) to predict abnormal driving events in advance.

### Data & Technical Decisions

- **Dataset:** AI Hub V2X roadside unit message dataset (`LONGITUDE`, `LATITUDE`, `HEADING`, `SPEED`, `BRAKE_STATUS`, `ACC_SEC`).
- **Imbalance Handling:** Applied 2:1 undersampling (Normal : Hazard) before splitting Train / Validation / Test (70 / 15 / 15).
- **Leakage Prevention:** Fitted `StandardScaler` exclusively on the training split.

### Model Comparison & Results

- **Single-layer LSTM (100 epochs):** Accuracy `0.837`, Precision `0.755`, Recall `0.763`, F1 `0.759`
- **Two-layer LSTM (100 epochs):** Accuracy `0.846`, Precision `0.772`, Recall `0.769`, F1 `0.770`
- **MLSTM-CNN (100 epochs):** Accuracy `0.832`, Precision `0.754`, Recall `0.744`, F1 `0.749`
- Achieved up to **84.9%** prediction accuracy and built a real-time hazard prediction simulation script.

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="https://raw.githubusercontent.com/eunjinpark385/V2X_insight/main/img/output.png" alt="Model evaluation comparison">
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <img class="img-fluid rounded z-depth-1" src="https://raw.githubusercontent.com/eunjinpark385/V2X_insight/main/img/simulation.gif" alt="Simulation demo">
  </div>
</div>
