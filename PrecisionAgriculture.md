# Dynamic Micro-Climate Yield & Precision Irrigation Optimization

## 1. Project Overview

**Concept:** Optimize irrigation scheduling and crop-yield prediction by combining real-time IoT soil-sensor data with satellite imagery (Sentinel-2) and weather APIs.

**DSAI focus:** Apply spatio-temporal deep learning—such as Graph Neural Networks (GNNs) combined with LSTMs or Temporal Fusion Transformers—to predict soil-moisture depletion up to **7 days in advance**.

**Implementation stack:**
- Python
- PyTorch Forecasting
- Google Earth Engine (GEE) API
- Scikit-learn
- MQTT protocol

## 2. Sample Research Papers

1. Pedina et al. (2024). *A Machine Learning-Enabled System for Crop Recommendation*. MDPI Engineering Proceedings.
2. Liakos et al. (2018). *Machine Learning in Agriculture: A Review*. Sensors, MDPI.
3. Sinha et al. (2022). *Machine Learning for Smart Agriculture and Precision Farming: Towards Making the Fields Talk*. Archives of Computational Methods in Engineering.

## 3. Recommended Repositories and Datasets

| Resource | Type | Description / Primary Use |
|---|---|---|
| Google Earth Engine (GEE) | API platform | Access freely available Sentinel-2 and Landsat multispectral satellite imagery for remote-sensing analysis. |
| PlantVillage Dataset | Dataset | Benchmark dataset containing more than 54,000 images of healthy and diseased plant leaves across 38 classes. |
| Kaggle Crop Recommendation | Dataset | Includes soil N, P, and K levels, temperature, humidity, pH, and rainfall for building multi-class crop-recommendation baselines. |
| AgriData / IEEE DataPort | Open data | Potential sources of hardware-sensor streams (soil moisture, leaf humidity, solar radiation) for time-series modelling. |
| MDPI AgriEngineering & Agriculture | Open-access journals | Publications on current agricultural-engineering methods, architectures, and public baseline implementations. |

## 4. How to Validate the Research Idea

Validating whether a project has already been done—and identifying a unique research angle—is a standard part of research.

In Data Science and AI, similar concepts have often been explored. The goal is not necessarily to find an idea that no one has ever investigated. Instead, identify a meaningful gap in existing research or implementations, such as:
- Improved prediction accuracy
- Faster processing
- Multi-modal data fusion
- More efficient or lightweight edge deployment

## 5. Step-by-Step Validation Workflow

```text
┌──────────────────────┐       ┌──────────────────┐       ┌─────────────────────────┐
│ 1. Academic Search   │ ────► │ 2. Code Search   │ ────► │ 3. Novelty Mapping      │
│                      │       │                  │       │                         │
│ • Google Scholar     │       │ • Papers with    │       │ Identify gaps in:       │
│ • IEEE Xplore        │       │   Code           │       │ • Dataset / modality    │
│ • arXiv              │       │ • GitHub Topics  │       │ • Deployment / efficiency│
│ • OpenReview         │       │                  │       │ • Model architecture    │
└──────────────────────┘       └──────────────────┘       └─────────────────────────┘
```

### 5.1 Literature Check: Academic Prior Art

Before writing code, review what has already been published.

- **Google Scholar and Semantic Scholar:** Use specific Boolean searches instead of broad search terms.
  - Broad search: `machine learning crop disease detection`
  - More focused example: `("Vision Transformer" OR "YOLOv8") AND "leaf disease segmentation" AND quantization`
- **IEEE Xplore and ScienceDirect:** Search relevant agricultural-technology journals, such as *Computers and Electronics in Agriculture* and *IEEE Transactions on AgriFood Electronics*.
- **arXiv and OpenReview:** Review recent preprints, particularly those from the last 12–18 months, to understand current approaches and avoid duplicating recent work.

### 5.2 Implementation Check: Open-Source Code

Even when related papers exist, check whether usable code and public implementations are available.

- **Papers with Code:** Search for topics such as crop-yield prediction. The site connects research papers with implementations, benchmarks, and dataset links.
- **GitHub Advanced Search:** Search using specific topics and language filters. Example:
  - `topic:precision-agriculture language:python`
  - `topic:crop-disease-detection language:python`
- **Kaggle models and notebooks:** Explore datasets related to the topic and inspect the associated **Code** tab to understand existing approaches and possible performance limitations.

### 5.3 Creating Novelty When the Idea Already Exists

Finding many papers or repositories on crop recommendation or disease detection is not a reason to abandon a project. A research contribution can come from technological differentiation.

| Existing/common approach | Potential MTech-level differentiation |
|---|---|
| Train ResNet-50 on static PlantVillage images. | Apply Segment Anything Model (SAM) for zero-shot leaf segmentation under noisy outdoor lighting. |
| Predict soil moisture using a basic Random Forest model. | Use Graph Neural Networks (GNNs) to model spatial dependencies between neighbouring sensor nodes. |
| Perform crop-yield regression using weather CSV files. | Fuse multi-modal data by combining Sentinel-2 multispectral satellite imagery with local time-series sensor data. |
| Build a web app that takes several seconds to classify a leaf image. | Quantize and prune a Vision Transformer so it can run locally on a Raspberry Pi or Jetson Nano, targeting real-time inference. |

*Note:* These are possible directions to investigate, not claims that the proposed improvements are automatically novel. Validate each direction against recent literature and reproducible baselines.

## 6. Prior-Art Mapping Template

Use this table while reviewing papers and repositories. It helps identify the project's potential unique value proposition.

| Paper / project | Dataset used | AI model / technique | Key limitation | How this project could improve it |
|---|---|---|---|---|
| Author et al. (2024) | PlantVillage (laboratory images) | YOLOv5 | May not generalize well to real field photos. | Use custom field-collected data and suitable augmentation. |
| GitHub Repository X | Weather CSV files | LSTM | Does not account for spatial information from neighbouring sensors. | Implement a spatio-temporal Graph Neural Network. |
| *Add your own findings here* |  |  |  |  |

## 7. Suggested Research Questions

The project could be refined around questions such as:

1. How accurately can soil-moisture depletion be forecast seven days ahead using IoT, satellite, and weather data?
2. Does combining spatial relationships between sensor nodes with temporal modelling improve forecasts over standalone LSTM or tree-based baselines?
3. How much does Sentinel-2 imagery contribute beyond local sensor and weather data?
4. Can the resulting model support practical irrigation recommendations while meeting edge or operational constraints?

## 8. Key Research Considerations

- **Data alignment:** Define how sensor readings, satellite observations, and weather records will be synchronized across time and location.
- **Missing data:** Plan for sensor outages, cloud-obscured satellite imagery, and incomplete weather observations.
- **Baselines:** Compare the proposed approach with simpler models such as persistence, Random Forest, XGBoost, and LSTM.
- **Evaluation:** Use time-aware train/validation/test splits to avoid information leakage. Report suitable forecasting metrics, such as MAE and RMSE.
- **Practical validation:** Evaluate whether improved moisture forecasts translate into useful irrigation decisions and measurable water savings.

---

*This document is an initial project concept and research-validation plan.*
