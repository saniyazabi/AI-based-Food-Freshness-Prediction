# AI-Based Food Freshness Prediction – FreshLens AI

> **Contributors:** [@saniyazabi](https://github.com/saniyazabi), [@shafiyapokieeehoorayy](https://github.com/shafiyapokieeehoorayy)

---

## 1. Overview & Problem Statement

* **The Challenge:** Identifying food freshness through visual inspection can be subjective and time-consuming. FreshLens AI aims to provide an automated approach to predicting food freshness from uploaded food images.
* **Target Audience:** Consumers, households, and people interested in checking the freshness of fruits and vegetables.
* **Impact Metric:** The system aims to simplify freshness assessment through automated image analysis. Quantitative efficiency improvements have not yet been evaluated.

---

## 2. Architecture & Solution Logic

* **Concept:** Users upload a food image through the website. The system is designed to process the image, identify the food category, predict its freshness condition, and display the result.
* **AI/ML Approach:** MobileNetV2-based image classification using TensorFlow.
* **Backend:** Node.js and Express.js.
* **Database:** MySQL.
* **Model Development:** Python and TensorFlow.
* **UI Design:** Figma.

### Current Dataset Scope

The current model dataset covers three produce categories:
- Orange
- Tomato
- Carrot

Each category contains three freshness classes:
- Fresh
- Medium-Fresh
- Rotten

---

## 3. Key Features & Prototype

- [x] Website interface for the FreshLens AI project.
- [x] User registration and login backend endpoints.
- [x] MySQL database structure for user and prediction records.
- [x] Backend APIs for saving and retrieving prediction records.
- [x] Initial MobileNetV2-based freshness classification model.
- [ ] Complete integration of the trained AI model with the website.
- [ ] End-to-end testing of the complete system.

---

## 4. Scalability & Next Steps

- **Phase 1 (Completed):** Project planning, initial website interface, database setup, backend API development, and initial AI model development.
- **Phase 2 (In Progress):** AI model improvement, frontend-backend integration, and complete system testing.
- **Future Scope:** Expand the dataset to support additional food categories, improve prediction performance, and deploy the website publicly.

---

*Created as an academic project.*
