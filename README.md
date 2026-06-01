# Application Supporting the Medical Consultation Process

This repository contains the source code and documentation for a multi-modal web application designed to support the pre-consultation workflow. The project explores how Clinical Decision Support (CDS) principles can be applied to enhance initial health literacy and optimize patient triage before they reach primary care.

The primary research, system design, and algorithmic workflows contained in this repository are based on the presentation file **"Diplomar Seminar_MarcinRylski.pptx"**.

---

## 📌 Problem Statement & Motivation
In modern healthcare, patients frequently encounter a severe **information asymmetry**, leading to anxiety or delayed care-seeking. Simultaneously, primary care systems face a heavy **systemic burden** due to the influx of non-urgent cases, combined with a lack of structured **clinical triage tools** at the patient's point of need. 

This application bridges the functional gap in existing tools by leveraging a **multi-modal architecture** to facilitate initial health literacy and optimize the pre-consultation experience.

---

## ⚙️ Core Architecture & Features

### 1. System User Roles
The platform accommodates three distinct user tiers to separate administrative, clinical, and patient features:
* **User (Patient):** Conducts multi-stage symptom surveys, views triage results, interacts with the AI Consultant, and uploads medical images.
* **Doctor:** Features built-in capabilities tailored for medical professionals to review pre-consultation analyses.
* **Admin:** Handles system configuration, user accounts, and platform resource management.

### 2. Multi-Stage Symptom Analysis & Algorithmic Triage
The system features a 4-stage symptom analysis survey. Points are dynamically assigned based on clinical dimensions to categorize the patient's urgency level:

| Dimension | Option | Points |
| :--- | :--- | :--- |
| **Onset Speed** | Minutes / Hours | 8 |
| | Over days / weeks / years | +4 / +1 / 0 |
| **Duration** | 0-6 days | 3 |
| | Weeks or more | 0 |
| **Progression** | Worse | 6 |
| | Same / Better | +2 / 0 |
| **Pain Level** | Unbearable | 15 |
| | High / Mild | +8 / +3 |
| **Impact** | Unable to act | 10 |
| | Struggling | 5 |
| **Meds Effect** | No | 4 |
| **Conditions** | Yes | 5 |

#### Triage Logic & Action Thresholds
Let $S_{max}$ be the highest score in the results. The system uses vector math (**Cosine Similarity**) to match user symptoms to diseases, filtering out alignments that fall below threshold restrictions. Based on the final calculated score ($S$), the patient is assigned to a triage category:

$$S \ge 30 \implies \textbf{EMERGENCY} \quad \text{(Immediate ER / Call 999)}$$
$$18 \le S < 30 \implies \textbf{URGENT} \quad \text{(Doctor visit within 24h)}$$
$$10 \le S < 18 \implies \textbf{PRIMARY CARE} \quad \text{(Schedule GP appointment)}$$
$$S < 10 \implies \textbf{SELF-CARE} \quad \text{(Home monitoring / Rest)}$$

### 3. Conversational AI Medical Consultant
An integrated conversational agent acts as a formal, clinical assistant to break down information voids. 
* **Policy:** Strictly responds in English with a formal and clinical tone.
* **Strict Response Template:** Systematically structured into: `Disease short description`, `Additional symptoms`, and `Recommendations`.
* **Conversational Logic:** Retains entire conversation history for context-aware follow-up questions.
* **Parameters:** Configured with a `Temperature = 0.7` to balance natural conversational flow with factual clinical consistency.

### 4. Deep Learning Medical Image Analysis
The multi-modal architecture includes automated visual diagnostic assistance using computer vision:
* **X-Ray Analysis:** Employs a custom-tuned **DenseNet-121** convolutional neural network (CNN) architecture to process chest X-rays and evaluate anomalies.
* **Skin Lesion Analysis:** Deep learning module trained to evaluate skin markings for dermatological pre-screening.

---

## ⚡ Technical Challenges & Mitigation Risks
* **Input Quality Sensitivity:** Visual modules (Skin Lesions/X-Ray) depend heavily on high-fidelity images; blurriness, low resolution, or poor lighting can lead to false positives where the CNN might incorrectly flag benign marks as malignant.
* **Data Sparsity:** Because symptom matching relies on Cosine Similarity vectors, rare or highly sparse user inputs may weaken mathematical alignment to the database.
* **Subjectivity:** Fixed algorithmic weights try to quantify inherently subjective patient experiences (e.g., pain or progression impact), meaning the weights might not perfectly reflect clinical reality.
* **Anxiety Prevention (Scaremongering):** Incorrect Emergency or Urgent classifications risk causing health anxiety, which is mitigated by balancing the tone and providing an explicit medical disclaimer.
* **User Over-reliance:** Users may treat the AI Medical Consultant's clinical tone as a definitive diagnosis, making prominent medical disclaimers essential.

---

## 🚀 Future Roadmap
* **Cloud Hosting & Scalability:** Transitioning local environments to professional cloud infrastructure to ensure 24/7 availability.
* **Enhanced Cybersecurity:** Upgrading data encryption, access control, and backup protocols to exceed international medical data protection standards.
* **Data Quality Optimization:** Enhancing the triage database with broader, verified clinical datasets.
* **Refined Image Analysis:** Further tuning the DenseNet-121 architecture to increase confidence scores and expanding the diagnostic scope to new imaging modalities.
* **External Device Integration:** Connecting medical sensors and wearables for real-time vital sign monitoring.

---

> ### ⚠️ Medical Disclaimer
> This tool is developed for educational and pre-consultation guidance purposes to demonstrate Clinical Decision Support principles. It does **not** provide definitive medical diagnoses. Always consult a licensed healthcare professional for medical conditions.
