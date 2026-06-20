# AI-Powered Student Support Prioritization System

## Overview

This project uses Machine Learning to identify students who may be at risk of dropping out and prioritizes them for NGO support.

## Objective

To help NGOs allocate scholarships, mentoring, and counseling resources to students who need them the most.

## Models Used

* Random Forest Classifier
* XGBoost Classifier

## Features Considered

* Attendance
* Academic Performance
* Socioeconomic Status
* Parental Income & Education
* Semester Performance

## Output

The system generates:

* **Dropout Risk (%)**
* **Priority Level**

  * High
  * Medium
  * Low

## Example

| Student ID | Dropout Risk | Priority |
| ---------- | ------------ | -------- |
| STUD_101   | 92%          | High     |
| STUD_215   | 68%          | Medium   |
| STUD_389   | 15%          | Low      |

## Impact

Helps NGOs identify vulnerable students early and make data-driven decisions to improve student retention and educational outcomes.

## Technologies

Python, Pandas, Scikit-Learn, RandomForest, Matplotlib.
