## Source: self
## Deduplicate dictionary.md

Merge two dictionaries in given list if name is same and the merged dict should have name only once and remaining details as mentioned in expected output.

Input:
```
diagnosis_list = [
    {
        "name": "COPD",
        "supporting evidence": "Patient has chronic cough and wheezing for 3+ months",
        "ICD-10 code": "J44.9"
    },
    {
        "name": "COPD",
        "supporting evidence": "History of smoking with recurrent shortness of breath",
        "ICD-10 code": "J44.1"
    },
    {
        "name": "Asthma",
        "supporting evidence": "Reversible airway obstruction confirmed by spirometry",
        "ICD-10 code": "J45.909"
    },
    {
        "name": "Pneumonia",
        "supporting evidence": "Chest X-ray shows consolidation in right lower lobe",
        "ICD-10 code": "J18.9"
    }
]
```

Expected output:
```
diagnosis_list = [
    {
        "name": "COPD",
        "supporting evidence": "Patient has chronic cough and wheezing for 3+ months\nHistory of smoking with recurrent shortness of breath",
        "ICD-10 code": "J44.9, J44.1"
    },
    {
        "name": "Asthma",
        "supporting evidence": "Reversible airway obstruction confirmed by spirometry",
        "ICD-10 code": "J45.909"
    },
    {
        "name": "Pneumonia",
        "supporting evidence": "Chest X-ray shows consolidation in right lower lobe",
        "ICD-10 code": "J18.9"
    }
]
```
