# Data Dictionary — Clinical Decision Support Dataset

> **Version:** 1.0.0 | **Records:** 3,000 | **Price:** $75 | [Buy Full Dataset](https://payhip.com/Manteclaw)

---

## ⚠️ Disclaimer

**This is synthetic data for AI training only. NOT for clinical use.**

---

## Field Reference

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| `id` | string | No | Unique record identifier (e.g., `CLIN-000001`) |
| `condition` | categorical | No | Medical condition (22 categories) |
| `age` | integer | No | Patient age in years |
| `gender` | categorical | No | `male`, `female`, `other` |
| `symptoms` | array[string] | No | List of reported symptoms |
| `vital_signs` | object | No | `systolic_bp`, `diastolic_bp`, `heart_rate`, `temperature_c`, `respiratory_rate`, `oxygen_saturation` |
| `lab_results` | object | No | `glucose_mg_dl`, `hba1c_percent`, `cholesterol_mg_dl`, `ldl_mg_dl`, `hdl_mg_dl`, `triglycerides_mg_dl`, `creatinine_mg_dl`, `egfr_ml_min` |
| `prescribed_medications` | array[string] | No | List of medications |
| `diagnosis_confidence` | float | No | Confidence score 0.0–1.0 |
| `follow_up_required` | boolean | No | Whether follow-up is recommended |
| `severity` | categorical | No | `mild`, `moderate`, `severe`, `critical` |
| `comorbidities` | array[string] | No | Co-existing conditions |
| `allergies` | array[string] | No | Known allergies |
| `timestamp` | datetime | No | ISO 8601 generation timestamp |
| `data_source` | string | No | Always `synthetic_clinical_scenario` |
| `is_synthetic` | boolean | No | Always `true` |
| `disclaimer` | string | No | Legal disclaimer text |

---

## Distributions

### Conditions (Top 10)
| Condition | Count |
|-----------|-------|
| osteoporosis | 148 |
| hypertension | 148 |
| heart_disease | 147 |
| arthritis | 147 |
| anxiety | 146 |
| liver_disease | 145 |
| cancer_lung | 143 |
| epilepsy | 143 |
| copd | 143 |
| stroke | 139 |

### Gender
| Value | Count |
|-------|-------|
| female | 1,059 |
| male | 1,019 |
| other | 922 |

### Severity
| Value | Count |
|-------|-------|
| moderate | 804 |
| critical | 757 |
| mild | 730 |
| severe | 709 |

---

## Citation

```bibtex
@dataset{manteclaw2026clinical,
  author = {Manteclaw AI},
  title = {Clinical Decision Support Dataset},
  year = {2026},
  url = {https://github.com/manteclaw/clinical-decision-support-dataset}
}
```
