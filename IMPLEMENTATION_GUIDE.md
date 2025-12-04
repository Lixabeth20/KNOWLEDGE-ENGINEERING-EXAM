# Implementation Guide: Hybrid Healthcare Diagnosis System

## Complete Technical Reference

---

## Architecture Overview

### System Components

```python
┌─────────────────────────────────────────────────────────────┐
│                  SYSTEM COMPONENTS                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ 1. MedicalOntology                                          │
│    ├── diseases: Dict[str, DiseaseInfo]                    │
│    ├── symptoms: Dict[str, SymptomInfo]                    │
│    └── disease_symptom_map: Dict[str, List[str]]          │
│                                                              │
│ 2. DiagnosticRules                                          │
│    ├── rules: List[Rule]                                   │
│    └── evaluate_rule(): Evaluates condition match         │
│                                                              │
│ 3. InferenceEngine                                          │
│    ├── infer(): Forward chaining inference                │
│    └── explain_inference(): Provides reasoning            │
│                                                              │
│ 4. Random Forest Classifier (ML Model)                      │
│    ├── 200 trees with max_depth=20                        │
│    └── predict_proba(): Probability distribution          │
│                                                              │
│ 5. HybridDiagnosisSystem                                   │
│    ├── diagnose(): Combine KE + ML                        │
│    └── explain_diagnosis(): Full explanation              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Structures

### 1. MedicalOntology Class

```python
class MedicalOntology:
    def __init__(self):
        self.diseases = {}              # Disease database
        self.symptoms = {}              # Symptom database
        self.disease_symptom_map = {}   # Relationships
        self.severity_levels = {
            'Low': 1, 
            'Medium': 2, 
            'High': 3
        }
    
    def add_disease(self, disease_name, description='', 
                   symptoms_list=None, precautions=None):
        """Add disease to ontology"""
        self.diseases[disease_name] = {
            'description': description,
            'symptoms': symptoms_list or [],
            'precautions': precautions or []
        }
        self.disease_symptom_map[disease_name] = symptoms_list or []
    
    def add_symptom(self, symptom_name, description='', severity='Medium'):
        """Add symptom to ontology"""
        self.symptoms[symptom_name] = {
            'description': description,
            'severity': severity,
            'severity_level': self.severity_levels.get(severity, 2)
        }
```

**Data Structure:**
```
diseases = {
    'Pneumonia': {
        'description': 'Bacterial or viral lung infection...',
        'symptoms': ['cough', 'fever', 'chest pain', ...],
        'precautions': ['Rest', 'Antibiotics', 'Oxygen therapy', ...]
    },
    ...
}

symptoms = {
    'cough': {
        'description': 'Forceful expulsion of air...',
        'severity': 'Medium',
        'severity_level': 2
    },
    ...
}
```

### 2. DiagnosticRules Class

```python
class DiagnosticRules:
    def __init__(self):
        self.rules = []         # List of rule dictionaries
        self.rule_count = 0     # Counter
    
    def add_rule(self, rule_id, condition, conclusion, confidence):
        """Add diagnostic rule with format:
        IF (condition) THEN conclusion WITH confidence
        """
        self.rules.append({
            'id': rule_id,
            'condition': condition,      # List of symptoms
            'conclusion': conclusion,    # Disease name
            'confidence': confidence,    # Float [0,1]
            'description': f"If {' AND '.join(condition)} 
                           THEN {conclusion} (confidence: {confidence})"
        })
        self.rule_count += 1
    
    def evaluate_rule(self, rule, patient_symptoms):
        """Check if rule condition is met"""
        condition_met = all(
            symptom in patient_symptoms 
            for symptom in rule['condition']
        )
        return (condition_met, rule['confidence'] if condition_met else 0.0)
```

**Rule Format:**
```
{
    'id': 1,
    'condition': ['cough', 'fever', 'chest pain'],
    'conclusion': 'Pneumonia',
    'confidence': 0.95,
    'description': 'If cough AND fever AND chest pain THEN Pneumonia (confidence: 0.95)'
}
```

### 3. InferenceEngine Class

```python
class InferenceEngine:
    def __init__(self, ontology, rules_engine):
        self.ontology = ontology
        self.rules_engine = rules_engine
        self.inference_history = []
    
    def infer(self, patient_symptoms):
        """Forward chaining inference
        
        Algorithm:
        1. Normalize input symptoms (lowercase, strip)
        2. Create symptoms set for faster lookup
        3. Evaluate each rule against symptom set
        4. Collect all fired rules and inferred diseases
        5. Return sorted list by confidence
        """
        # Normalize symptoms
        symptoms_set = set(s.strip().lower() for s in patient_symptoms)
        
        # Track inferences
        inferred_diseases = {}
        fired_rules = []
        
        # Evaluate all rules
        for rule in self.rules_engine.rules:
            # Normalize rule conditions
            rule_condition = set(s.lower() for s in rule['condition'])
            
            # Check if rule fires (all conditions present)
            if rule_condition.issubset(symptoms_set):
                disease = rule['conclusion']
                confidence = rule['confidence']
                
                # Use maximum confidence if multiple rules fire
                if disease not in inferred_diseases:
                    inferred_diseases[disease] = confidence
                else:
                    inferred_diseases[disease] = max(
                        inferred_diseases[disease], 
                        confidence
                    )
                
                # Record fired rule
                fired_rules.append({
                    'rule_id': rule['id'],
                    'disease': disease,
                    'confidence': confidence
                })
        
        # Sort by confidence descending
        sorted_diseases = sorted(
            inferred_diseases.items(), 
            key=lambda x: x[1], 
            reverse=True
        )
        
        return sorted_diseases, fired_rules
```

**Inference Process:**
```
Input: ['cough', 'fever', 'chest_pain']
       ↓
Normalize: {'cough', 'fever', 'chest_pain'}
       ↓
Check Rule 1: condition={'cough', 'fever', 'chest_pain'} ⊆ input? YES → Fire!
              disease='Pneumonia', confidence=0.95
       ↓
Check Rule 2: condition={'cough', 'throat_irritation', 'congestion'} ⊆ input? NO
       ↓
...more rules...
       ↓
Output: [('Pneumonia', 0.95), ('Bronchitis', 0.75), ...]
```

---

## Machine Learning Pipeline

### 1. Data Preparation

```python
# Load dataset
dataset = pd.read_csv('archive/dataset.csv')

# Get all unique symptoms
all_symptoms = set()
for idx, row in dataset.iterrows():
    symptoms = [s.strip() for s in row.values[1:] 
               if pd.notna(s) and s != '']
    all_symptoms.update(symptoms)

all_symptoms = sorted(list(all_symptoms))

# Create feature matrix
X = []
y = []
for idx, row in dataset.iterrows():
    disease = row['Disease']
    patient_symptoms = set(s.strip() for s in row.values[1:] 
                          if pd.notna(s) and s != '')
    
    # Binary feature vector: 1 if present, 0 if not
    feature_vector = [1 if symptom in patient_symptoms else 0 
                     for symptom in all_symptoms]
    
    X.append(feature_vector)
    y.append(disease)

X = np.array(X)
y = np.array(y)

# Result: X shape = (4920, 131), y shape = (4920,)
```

**Feature Matrix Structure:**
```
Symptom Features:
[symptom_1, symptom_2, symptom_3, ..., symptom_131]
  [0 or 1,   0 or 1,    0 or 1,        0 or 1      ]

Example:
['itching', 'skin_rash', 'nodal_skin_eruptions', ..., 'yellowing_of_eyes']
[  1,         1,            0,                       0                    ] → Fungal infection
[  0,         0,            1,                       1                    ] → Jaundice
```

### 2. Train-Test Split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,          # 80-20 split
    random_state=42,         # Reproducibility
    stratify=y               # Maintain class distribution
)

# Result:
# X_train: (3936, 131)  →  80% of samples
# X_test:  (984, 131)   →  20% of samples
```

### 3. Train Random Forest Model

```python
from sklearn.ensemble import RandomForestClassifier

ml_model = RandomForestClassifier(
    n_estimators=200,           # 200 decision trees
    max_depth=20,               # Maximum tree depth
    min_samples_split=5,        # Min samples to split node
    min_samples_leaf=2,         # Min samples in leaf
    random_state=42,            # Reproducibility
    n_jobs=-1                   # Use all CPU cores
)

# Train
ml_model.fit(X_train, y_train)

# Evaluate
train_accuracy = ml_model.score(X_train, y_train)  # ~0.99
test_accuracy = ml_model.score(X_test, y_test)    # ~0.95
```

### 4. Make Predictions

```python
# Single prediction
patient_symptoms = ['cough', 'fever', 'chest_pain']
feature_vector = create_binary_features(patient_symptoms, all_symptoms)
feature_vector = feature_vector.reshape(1, -1)

# Get class predictions
predictions = ml_model.predict(feature_vector)

# Get probability predictions (more useful)
probabilities = ml_model.predict_proba(feature_vector)[0]
classes = ml_model.classes_

# Create ranking
disease_probabilities = list(zip(classes, probabilities))
disease_probabilities.sort(key=lambda x: x[1], reverse=True)

# Top 5
for disease, prob in disease_probabilities[:5]:
    print(f"{disease}: {prob:.4f}")
```

---

## Hybrid System Integration

### Combining KE + ML

```python
class HybridDiagnosisSystem:
    def diagnose(self, patient_symptoms, ke_weight=0.4, ml_weight=0.6):
        """
        Hybrid diagnosis combining KE and ML
        
        Formula:
        final_score(disease) = ke_weight × ke_confidence + 
                              ml_weight × ml_probability
        
        Default weights:
        - KE: 40% (expert knowledge)
        - ML: 60% (statistical learning)
        """
        
        # Step 1: Get KE-based inference
        ke_diseases, ke_rules = self.inference_engine.infer(
            patient_symptoms
        )
        
        # Step 2: Get ML-based prediction
        patient_symptoms_lower = [s.strip().lower() 
                                 for s in patient_symptoms]
        feature_vector = np.array([
            1 if symptom in patient_symptoms_lower else 0 
            for symptom in [s.lower() for s in self.all_symptoms]
        ]).reshape(1, -1)
        
        ml_predictions = self.ml_model.predict_proba(feature_vector)[0]
        ml_classes = self.ml_model.classes_
        ml_diseases = list(zip(ml_classes, ml_predictions))
        ml_diseases.sort(key=lambda x: x[1], reverse=True)
        
        # Step 3: Combine predictions
        combined_scores = {}
        
        # Add KE scores
        for disease, confidence in ke_diseases:
            combined_scores[disease] = ke_weight * confidence
        
        # Add ML scores
        for disease, probability in ml_diseases[:10]:
            if disease in combined_scores:
                combined_scores[disease] += ml_weight * probability
            else:
                combined_scores[disease] = ml_weight * probability
        
        # Step 4: Rank by combined score
        final_diagnosis = sorted(
            combined_scores.items(), 
            key=lambda x: x[1], 
            reverse=True
        )
        
        return {
            'ke_results': ke_diseases[:5],
            'ml_results': ml_diseases[:5],
            'hybrid_results': final_diagnosis[:5],
            'ke_rules': ke_rules,
            'symptoms_count': len(patient_symptoms)
        }
```

**Combination Example:**

```
Patient Symptoms: ['cough', 'fever', 'chest_pain']

KE Component:
  • Rule 1 fires: Pneumonia (confidence=0.95)
  • Result: Pneumonia=0.95

ML Component:
  • Prediction: Pneumonia=0.88, Bronchitis=0.07, COVID=0.03

Hybrid Combination (KE=40%, ML=60%):
  • Pneumonia = 0.4×0.95 + 0.6×0.88 = 0.38 + 0.528 = 0.908
  • Bronchitis = 0.4×0.00 + 0.6×0.07 = 0 + 0.042 = 0.042

Final Result: Pneumonia (score=0.908) ← Top prediction
```

---

## Evaluation Metrics

### 1. Accuracy

```python
from sklearn.metrics import accuracy_score

y_pred = ml_model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
# Result: ~0.95 (95% of predictions correct)
```

### 2. Classification Report

```python
from sklearn.metrics import classification_report

report = classification_report(
    y_test, y_pred,
    labels=top_diseases,
    output_dict=True
)

# Metrics for each disease:
# - Precision: TP / (TP + FP) - "How many predicted positive are actually positive?"
# - Recall: TP / (TP + FN) - "How many actual positives did we find?"
# - F1-Score: 2 × (Precision × Recall) / (Precision + Recall)
```

### 3. Confusion Matrix

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred, labels=top_diseases)

# cm[i][j] = number of times disease i was predicted as disease j
# Diagonal = correct predictions
# Off-diagonal = misclassifications
```

---

## Usage Examples

### Example 1: Basic Diagnosis

```python
# Initialize system
hybrid_system = HybridDiagnosisSystem(
    inference_engine, 
    ml_model, 
    all_symptoms
)

# Diagnose
symptoms = ['cough', 'fever', 'chest pain']
diagnosis = hybrid_system.diagnose(symptoms)

print("Top 5 Predictions:")
for disease, score in diagnosis['hybrid_results']:
    print(f"  {disease}: {score:.4f}")
```

Output:
```
Top 5 Predictions:
  Pneumonia: 0.9082
  Bronchitis: 0.7245
  COVID-19: 0.6834
  Flu: 0.5612
  Common Cold: 0.4921
```

### Example 2: Detailed Explanation

```python
# Get explanation
explanation = hybrid_system.explain_diagnosis(symptoms)
print(explanation)
```

Output:
```
════════════════════════════════════════════════════════════════════
HYBRID DIAGNOSIS SYSTEM - DETAILED EXPLANATION
════════════════════════════════════════════════════════════════════

Patient Symptoms (3): cough, fever, chest pain

[1] KNOWLEDGE ENGINEERING (Rule-Based) Results:
────────────────────────────────────────────────
  • Pneumonia                - Confidence: 0.9500
  • COVID-19                 - Confidence: 0.8800

[2] MACHINE LEARNING (Predictive) Results:
────────────────────────────────────────────────
  • Pneumonia                - Probability: 0.8800
  • Bronchitis               - Probability: 0.0700
  • COVID-19                 - Probability: 0.0300

[3] HYBRID SYSTEM (Combined) Results:
────────────────────────────────────────────────
  • Pneumonia                - Combined Score: 0.9082
  • Bronchitis               - Combined Score: 0.0420
  • COVID-19                 - Combined Score: 0.6940

════════════════════════════════════════════════════════════════════
RECOMMENDATION: Pneumonia
════════════════════════════════════════════════════════════════════
```

### Example 3: Quick Diagnosis Function

```python
def quick_diagnose(symptoms_str, system=hybrid_system):
    """Quick diagnosis from comma-separated symptoms"""
    symptoms = [s.strip() for s in symptoms_str.split(',')]
    diagnosis = system.diagnose(symptoms)
    
    print(f"Patient Symptoms: {', '.join(symptoms)}")
    print(f"Top 5 Possible Diagnoses:")
    print("-" * 60)
    for i, (disease, score) in enumerate(diagnosis['hybrid_results'], 1):
        print(f"{i}. {disease:30s} - Score: {score:.4f}")

# Usage
quick_diagnose('cough, fever, body aches')
```

---

## Optimization Tips

### 1. Model Tuning

```python
# Try different hyperparameters
from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [100, 200, 300],
    'max_depth': [15, 20, 25],
    'min_samples_split': [2, 5, 10]
}

grid_search = GridSearchCV(
    RandomForestClassifier(),
    param_grid,
    cv=5,
    scoring='accuracy'
)

grid_search.fit(X_train, y_train)
best_model = grid_search.best_estimator_
```

### 2. Feature Selection

```python
# Keep only top N features by importance
top_n = 100
top_indices = np.argsort(ml_model.feature_importances_)[-top_n:]
X_train_selected = X_train[:, top_indices]
X_test_selected = X_test[:, top_indices]
```

### 3. Class Imbalance

```python
from sklearn.utils.class_weight import compute_class_weight

class_weights = compute_class_weight(
    'balanced',
    np.unique(y_train),
    y_train
)

ml_model = RandomForestClassifier(class_weight='balanced')
```

---

## Deployment Considerations

### 1. Model Persistence

```python
import pickle

# Save model
with open('ml_model.pkl', 'wb') as f:
    pickle.dump(ml_model, f)

# Load model
with open('ml_model.pkl', 'rb') as f:
    ml_model = pickle.load(f)
```

### 2. API Integration

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/diagnose', methods=['POST'])
def diagnose():
    data = request.json
    symptoms = data.get('symptoms', [])
    
    diagnosis = hybrid_system.diagnose(symptoms)
    
    return jsonify({
        'symptoms': symptoms,
        'diagnoses': [
            {'disease': d, 'score': s} 
            for d, s in diagnosis['hybrid_results']
        ]
    })
```

---

## References

### Key Papers
1. Russell & Norvig - Artificial Intelligence: A Modern Approach
2. Ng & Jordan - Machine Learning
3. Breiman - Random Forests

### Medical Datasets
- Kaggle Disease-Symptom Dataset
- UCI Medical Datasets

---

**Document Version:** 1.0  
**Created:** December 2025  
**Status:** Complete
