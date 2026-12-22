# Emergency-Medical-Resource-Allocation 🚑📊

A Discrete Mathematics mini-project on intelligent emergency medical resource allocation and ambulance dispatch using Sets, Relations, and the Pigeonhole Principle.

## Project Description

This repository contains the **Discrete Mathematics Mini Project (CIA-III)** completed for the course **MAT403A-5: Discrete Mathematics** during Semester V of the **B.Sc. Data Science & Mathematics** programme at **CHRIST (Deemed to be University), Bengaluru**.

The project develops a mathematical model for an Emergency Medical Service (EMS) scenario in which a limited fleet of ambulances must respond to multiple patients with varying levels of severity and transport them to eligible hospitals.

The model uses fundamental concepts of **Discrete Mathematics** to represent resource availability, patient priorities, zone-based feasibility, and unavoidable waiting situations. It also implements a severity-ordered dispatch algorithm in Python and verifies its results against the Pigeonhole Principle.

The project demonstrates how mathematical structures can be used to represent and reason about practical resource allocation problems.

---

## Project Objectives

- Model patients, ambulances, and hospitals using mathematical sets.
- Partition patients according to their medical severity.
- Represent ambulance-patient and patient-hospital feasibility using relations.
- Derive additional relations using relation composition.
- Implement a severity-ordered ambulance dispatch algorithm.
- Apply the Pigeonhole Principle to establish a lower bound on the number of patients who must wait when demand exceeds available ambulances.
- Verify the mathematical model and dispatch results computationally using Python.

---

## Mathematical Concepts Used

| Concept | Application in the Project |
| :--- | :--- |
| Sets and Subsets | Representing patients, ambulances, hospitals, and severity-based patient groups. |
| Set Partition | Dividing patients into Critical, Moderate, and Low severity categories. |
| Relations | Modelling feasible ambulance-patient and patient-hospital assignments. |
| Relation Composition | Deriving relationships between ambulances, patients, and hospitals through zone-based feasibility. |
| Pigeonhole Principle | Proving a minimum number of patients must remain unserved when demand exceeds ambulance availability. |
| Algorithmic Modelling | Implementing severity-ordered dispatch using the defined feasibility relations. |

---

## Model Scenario

The project considers a city-wide emergency response scenario involving:

- **7 Patients:** Categorised as Critical, Moderate, or Low severity.
- **4 Ambulances:** A limited fleet with predefined zone coverage.
- **2 Hospitals:** Hospital destinations with zone-based patient eligibility.

The patients are divided into severity subsets:

- Critical patients: `{P1, P3, P5}`
- Moderate patients: `{P2, P6}`
- Low severity patients: `{P4, P7}`

The dispatch process prioritises patients according to severity while respecting ambulance and hospital coverage constraints.

---

## Methodology

The project follows a mathematical modelling and computational verification approach.

1. **Set Definition:** Define the patient set, ambulance set, hospital set, and severity-based patient subsets.
2. **Coverage Modelling:** Represent ambulance and hospital zone coverage using relations.
3. **Feasibility Relations:** Derive feasible ambulance-patient and patient-hospital assignments.
4. **Dispatch Algorithm:** Process patients in severity order and assign available eligible ambulances and hospitals.
5. **Queue Management:** Place patients who cannot be assigned an available feasible resource into a waiting queue.
6. **Mathematical Verification:** Apply the Pigeonhole Principle to establish a minimum waiting count and compare it with the algorithm's output.
7. **Visualisation:** Represent the ambulance-patient feasibility relation graphically.

---

## Results

The model produces the following outcomes for the worked scenario:

| Parameter | Value |
| :--- | :--- |
| Total Patients | 7 |
| Available Ambulances | 4 |
| Hospitals | 2 |
| Minimum Patients Guaranteed to Wait | 3 |
| Patients Actually Queued | 3 |
| Queued Patients | P2, P4, P7 |

The dispatch algorithm queues exactly three patients, matching the lower bound established by the Pigeonhole Principle.

The mathematical result guarantees the minimum number of waiting patients, while the algorithm determines which particular patients remain in the queue based on severity and coverage constraints.

---

## Project Structure

```text
Emergency-Medical-Resource-Allocation/
│
├── README.md
├── .gitignore
│
├── code/
│   └── DM.ipynb
│
├── assets/
│   └── relation_diagram.png
│
├── data/
│   └── scenario_table.txt
│
├── report/
│   ├── EMS_Mini_Project_Report_TEAM 10.docx
│   └── EMS_Mini_Project_Report_TEAM 10.pdf
│
└── presentation/
    └── Discrete Maths CIA-III.pptx
```

---

## How to Use This Repository

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab
- Python libraries required by the notebook

### Steps to Run

1. **Clone the Repository**

    ```bash
    git clone https://github.com/Neekitasingh-Rajput/Emergency-Medical-Resource-Allocation.git
    cd Emergency-Medical-Resource-Allocation
    ```

2. Open `code/DM.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.

3. Review the scenario data, mathematical relations, and dispatch implementation.

4. Run the notebook cells to explore the computational model and results.

5. Refer to the `report/` directory for the complete mathematical formulation, methodology, analysis, and conclusions.

6. Refer to the `presentation/` directory for the project presentation.

---

## Applications

The mathematical structure developed in this project can be extended to other resource allocation problems, including:

- Emergency response and ambulance dispatch systems
- Hospital resource and patient allocation
- Ride-sharing and driver assignment
- Delivery fleet and logistics planning
- Resource scheduling under limited availability

---

## Limitations

The current model uses a simplified scenario for mathematical analysis.

- Patient severity determines dispatch priority but does not define maximum acceptable waiting times.
- Hospital capacity is not modelled.
- Zone coverage is binary and fixed rather than distance-based.
- Travel time and continuous geographic optimisation are not included.

These assumptions define the scope of the project and provide possible directions for future extensions.

---

## Technologies Used

- **Python**
- **Jupyter Notebook**
- **Discrete Mathematics**
- **Sets and Relations**
- **Pigeonhole Principle**
- **Mathematical Modelling**
- **Computational Verification**

---

## Academic Context

**Course:** Discrete Mathematics (MAT403A-5)  
**Project:** Mini Project (CIA-III)  
**Semester:** V  
**Programme:** B.Sc. Data Science & Mathematics  
**Institution:** CHRIST (Deemed to be University), Bengaluru  
**Submitted:** August 2026

### Project Team

- Chaithanya N
- Godwin Benny
- Neekitasingh Rajput

### Faculty Guide

Dr Hari Bhaskar Ranganathan  
Associate Professor, Department of Mathematics

---

## Author

**Neekitasingh Rajput**  
B.Sc. Data Science and Mathematics  
CHRIST (Deemed to be University), Bengaluru

GitHub: [Neekitasingh-Rajput](https://github.com/Neekitasingh-Rajput)
