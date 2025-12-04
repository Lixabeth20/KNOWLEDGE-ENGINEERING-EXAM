# Hybrid Healthcare Diagnosis Assistant - Quick Reference Guide

## System Overview

A hybrid AI system combining Knowledge Engineering (KE) and Machine Learning (ML) for medical diagnosis support.

```
Input: Patient Symptoms → [KE Engine + ML Model] → Output: Ranked Disease Predictions
```

---

## Quick Start

### Running the System

1. **Open the notebook:**
   ```
   KE_workflow.ipynb
   ```

2. **Run cells in sequence:**
   - Cell 1-2: Load data and explore
   - Cell 3: Build medical ontology
   - Cell 4: Create diagnostic rules
   - Cell 5: Initialize inference engine
   - Cell 6-8: Prepare and train ML model
   - Cell 9-12: Create hybrid system and run test cases
   - Cell 13: Generate comprehensive evaluation

3. **Quick diagnosis:**
   ```python
   quick_diagnose('cough, fever, chest pain')
   ```

---

## Key Components

### 1. Knowledge Engineering (40% weight)

**Medical Ontology:**
- 41 diseases
- 131+ symptoms
- Disease-symptom relationships

**Diagnostic Rules (25 rules):**
- Format: `IF (symptoms) THEN disease WITH confidence`
- Examples:
  - IF cough + fever + chest_pain THEN Pneumonia (0.95)
  - IF nausea + vomiting + diarrhea THEN Gastroenteritis (0.92)

**Inference Engine:**
- Forward chaining algorithm
- Evaluates all rules
- Returns ranked diseases with confidence

### 2. Machine Learning (60% weight)

**Model:** Random Forest (200 trees)
- Input: 131-dimensional binary feature vector (symptom presence)
- Output: Probability distribution over 41 diseases
- Performance: ~95% test accuracy

**Features:**
- Binary indicators for each symptom (1=present, 0=absent)
- 4,920 training samples
- 41 disease classes

### 3. Hybrid Fusion

**Combination Formula:**
```
Final Score = 0.4 × KE_confidence + 0.6 × ML_probability
```

**Output:**
- Top 5 disease candidates
- Combined confidence scores [0,1]
- Ranked by score (descending)

---

## Test Cases

### Test Case 1: Pneumonia
**Symptoms:** Cough, Fever, Chest pain, Shortness of breath, Chills
**Expected:** Pneumonia (top prediction)
**Confidence:** High (0.90+)

### Test Case 2: Gastroenteritis
**Symptoms:** Nausea, Vomiting, Diarrhea, Stomach pain, Fever
**Expected:** Gastroenteritis (top prediction)
**Confidence:** High (0.90+)

### Test Case 3: Dengue
**Symptoms:** Fever, Joint pain, Body aches, Fatigue, Rash
**Expected:** Dengue (top prediction)
**Confidence:** High (0.85+)

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Training Accuracy | 99%+ |
| Testing Accuracy | ~95% |
| Weighted F1-Score | ~95% |
| Number of Diseases | 41 |
| Number of Symptoms | 131+ |
| Number of Rules | 25 |

---

## Example Usage

```python
# Single diagnosis
symptoms = ['cough', 'fever', 'body_aches']
diagnosis = hybrid_system.diagnose(symptoms)

for disease, score in diagnosis['hybrid_results'][:5]:
    print(f"{disease}: {score:.4f}")

# Detailed explanation
print(hybrid_system.explain_diagnosis(symptoms))

# Quick function
quick_diagnose('cough, fever, chest pain')
```

---

## Diagnostic Rules Summary

### Rule Category 1: Respiratory Diseases (5 rules)
1. Cough + Fever + Chest_pain → Pneumonia (0.95)
2. Cough + Throat_irritation + Congestion → Common Cold (0.85)
3. Cough + High_fever + Difficulty_breathing → Bronchitis (0.90)
4. Shortness_of_breath + Cough + Chest_tightness → Asthma (0.88)
5. Cough + Sore_throat + Runny_nose → Flu (0.82)

### Rule Category 2: Gastrointestinal Diseases (5 rules)
6. Nausea + Vomiting + Diarrhea → Gastroenteritis (0.92)
7. Abdominal_pain + Constipation + Bloating → IBS (0.80)
8. Vomiting + Diarrhea + Fever → Hepatitis A (0.85)
9. Stomach_pain + Indigestion + Heartburn → Acidity (0.80)
10. Abdominal_pain + Fever + Vomiting → Appendicitis (0.90)

### Rule Category 3: Systemic Diseases (5 rules)
11. Fever + Fatigue + Joint_pain → Dengue (0.88)
12. High_fever + Rash + Headache → Measles (0.90)
13. Fever + Body_aches + Fatigue → Flu (0.85)
14. Joint_pain + Swelling + Redness → Arthritis (0.82)
15. High_fever + Stiff_neck + Headache → Meningitis (0.95)

### Rule Category 4: Skin & Other Diseases (5 rules)
16. Itching + Rash + Redness → Dermatitis (0.88)
17. Sore_throat + Fever + White_patches → Strep Throat (0.92)
18. Cough + Fever + Body_aches → Pneumonia (0.90)
19. Fatigue + Weight_loss + Weakness → Tuberculosis (0.80)
20. Dizziness + Headache + Nausea → Migraine (0.85)

### Rule Category 5: Additional Rules (5 rules)
21. Shortness_of_breath + Chest_pain + Sweating → Heart Disease (0.92)
22. High_fever + Cough + Muscle_pain → COVID-19 (0.88)
23. Urinary_pain + Burning_sensation + Frequency → UTI (0.87)
24. Dry_mouth + Increased_hunger + Fatigue → Diabetes (0.85)
25. Yellowing_of_skin + Dark_urine + Abdominal_pain → Jaundice (0.90)

---

## Important Notes

⚠️ **DISCLAIMER:**
- System is for SCREENING/SUPPORT only
- NOT a replacement for professional medical diagnosis
- Always consult qualified medical professionals
- Emergency symptoms require immediate professional attention
- Results are PRELIMINARY - require medical verification

✓ **Best Practices:**
- Input symptoms accurately and completely
- Consider system confidence scores
- Review top 3-5 predictions
- Cross-verify with clinical judgment
- Document system inputs for medical record

---

## Troubleshooting

**Issue:** Unexpected disease predictions
- Solution: Check symptom spelling and format
- Verify symptoms are currently present
- Consider differential diagnoses

**Issue:** Low confidence scores
- Solution: Add more specific symptoms if available
- May indicate need for further medical investigation
- Consider multiple predictions

**Issue:** Missing disease
- Solution: System covers only 41 diseases in dataset
- Consult medical professional for conditions outside system knowledge

---

## Data Files

Located in `archive/` folder:
- `dataset.csv` - Main symptom-disease dataset (4,920 samples × 41 diseases)
- `symptom_Description.csv` - Description of each disease
- `Symptom-severity.csv` - Severity levels for symptoms
- `symptom_precaution.csv` - Recommended precautions for diseases

---

## System Architecture

```
┌──────────────────────────────────────────────────────────┐
│         PATIENT SYMPTOM INPUT                            │
└──────────────────────┬───────────────────────────────────┘
                       │
         ┌─────────────┴─────────────┐
         │                           │
    ┌────▼──────┐          ┌─────────▼────┐
    │ KNOWLEDGE │          │   MACHINE    │
    │ ENGINEER  │          │  LEARNING    │
    │ (40%)     │          │  (60%)       │
    └────┬──────┘          └─────────┬────┘
         │                           │
         │  KE Result               │ ML Result
         │  ───────────────         │ ──────────
         │  Fired Rules             │ Probabilities
         │  Confidence              │ Classes
         │                           │
         └───────────────┬───────────┘
                         │
              ┌──────────▼──────────┐
              │  HYBRID FUSION      │
              │  Combine & Rank     │
              └──────────┬──────────┘
                         │
         ┌───────────────▼────────────────┐
         │   RANKED DISEASE PREDICTIONS   │
         │   (Top 5 with scores)         │
         └───────────────────────────────┘
```

---

## Contact

For project details, see:
- Main notebook: `KE_workflow.ipynb`
- Full documentation: `PROJECT_DOCUMENTATION.md`
- This file: `QUICK_REFERENCE.md`

---

**Status:** ✓ Complete | **Version:** 1.0 | **Date:** December 2025
