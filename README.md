# AI-Suture: A Vision–Language–Action Benchmark for Autonomous Interrupted Suturing in Real-World Minimally Invasive Surgery

This repository provides the official implementation and dataset access for the paper:

**AI-Suture: A Vision–Language–Action Benchmark for Autonomous Interrupted Suturing in Real-World Minimally Invasive Surgery**  

---

## 🔍 Overview

Autonomous suturing is a **key milestone** toward fully autonomous minimally invasive surgical robots. Its multi-stage workflow, stringent safety constraints, and high-risk operation pose challenges for robotic perception, planning, and control. 

To study the feasibility and capability limits of the Vision-Language-Action (VLA) for surgical suturing, we introduce **AI-Suture**, the first real-world VLA dataset and benchmark for interrupted suturing in minimally invasive surgery. 

AI-Suture includes **1200,991 high-frequency robot action sequences** with **time-synchronized endoscopic videos** and **natural-language task descriptions**. 

To capture the structure of interrupted suturing and enable reproducible execution, we decompose the workflow into **four surgical phases** and **eight action primitives**. 

Based on this formulation, we define standardized evaluation tasks and metrics across five dimensions: **success rate**,**progress score**,**operation quality**, **motion smoothness**, and **motion safety**. 

We evaluate several VLA baselines, including **OpenVLA**, **π0**, and **π0.5**. 

Results show that current models perform well in some phases, but still struggle with long-horizon planning, fine-grained control, and reliable phase transitions. 

AI-Suture provides a reproducible benchmark and empirical evidence for current VLA limitations in dexterous robotic surgery. 

---

## ✨ Key Contributions

- **Real-World VLA Dataset for Robotic Suturing**  
  We present and publicly release Suture, the first intermittent-suturing VLA dataset collected on a commercial surgical robotic platform in realistic settings.

- **Interpretable Workflow Decomposition & Tri-Modal Alignment**  
  We explicitly decompose the suturing procedure into high-level surgical stages and executable action primitives, enabling vision–language–action alignment with clear semantics.

- **Standardized Benchmark & Multi-Dimensional Metrics**  
  We establish a standardized benchmark suite and a multi-axis evaluation protocol to support rigorous and reproducible comparisons.

- **Comprehensive Evaluation of Representative VLA Models**  
  We systematically evaluate multiple representative VLA models and identify their capability boundaries and failure modes in autonomous surgical suturing.

---

## 📂 Repository Structure

```text
AI-Suture/
├── README.md
├── LICENSE
├── time/
│   ├── B1
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B2
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B3
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B4
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B5
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B6
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B7
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B8
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│   ├── B9
│        ├──  left_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  right_image
│             ├──  image000.jpg
│             ├──  ...
│        ├──  scope.csv
│ ...
