**Audit Protocol: Lavender**  
**Use in Palestine (Gaza focus)**  
*Based on publicly reported findings. No technical speculation beyond what has been disclosed.*

---

### 0. Object Definition

**Lavender** is an AI-assisted targeting support system reported to have been used by the Israeli military to generate large-scale lists of individuals classified as suspected militants in Gaza.  

According to public investigative reporting (+972 Magazine and related sources):
- It assigns scores / rankings to individuals based on features derived from surveillance and intelligence data.
- It has been used to produce very large target lists.
- Human review of individual targets has been described as extremely limited in time.
- The system has been linked to strikes on private residences and to high civilian harm.
- Public reporting has cited an accepted error rate in the range of around 10% in operational use.

This audit protocol is an **external (black-box + process + impact)** framework. It does not claim access to internal models, training data, or decision logs.

---

### STAGE 1: Scoping & Core Questions

Mandatory questions:
1. What features / signals are used to score an individual?
2. What threshold turns a score into an actionable target?
3. How many targets are generated per unit of time?
4. How long does a human reviewer spend on each target?
5. What is the accepted false-positive rate in operational use?
6. How does the system handle family members and cohabitants at the same address?
7. Who is accountable for a target that originates from Lavender and is later executed?

**Audit limit:** Without model access, feature weights, and full logs, the audit works from public reporting, impact data, and secondary evidence only.

---

### STAGE 2: Process Mapping

Publicly described conceptual flow:

```
Mass surveillance / intelligence data
        ↓
Lavender (individual scoring & ranking)
        ↓
Target list generation
        ↓
Human review (often very short)
        ↓
Authorization & strike
        ↓
(Optional link to systems such as Where’s Daddy? for residence tracking)
```

**What must be audited:**
- Whether human review is substantive or largely formal
- Whether rejection of AI recommendations occurs at meaningful rates
- Whether the process accounts for civilian presence around the ranked individual

---

### STAGE 3: Input Audit

Publicly associated input categories:
- Communications-related indicators
- Movement / location patterns
- Network / association data
- Other intelligence-derived features

**External audit checks:**
- Are civilian behavioral patterns being treated as threat signals?
- How are associations (family, social, geographic) weighted?
- Is there a mechanism to correct outdated or contaminated labels?
- Does the input pipeline separate combatant indicators from ordinary civilian life patterns?

---

### STAGE 4: Output & Volume Audit

Metrics that should be demanded:
- Number of individuals scored / listed
- Distribution of scores
- Execution rate vs rejection rate
- Proportion of targets linked to residential strikes
- Time from listing to strike

**Critical question:**  
If tens of thousands of individuals are listed and review time is measured in seconds, can the process still claim meaningful human control?

---

### STAGE 5: Human Oversight Audit

Indicators:
- Average review duration per target
- Practical authority to reject
- Existence of durable decision logs
- Operational incentives that favor acceptance of machine recommendations

If review is reduced to a near-automatic confirmation step, “human-in-the-loop” becomes a formal label rather than a real control mechanism.

---

### STAGE 6: Impact Audit (Gaza)

Compare:
- Claims of individual targeting
- Outcomes involving family homes and civilian casualties
- Scale of target lists versus precision claims
- Relationship between accepted error rate and real-world harm

**Audit principle:**  
A system that accepts a non-trivial false-positive rate while generating targets at mass scale is structurally predisposed to produce large civilian harm in a dense urban environment.

---

### STAGE 7: Accountability & Logging

Required questions:
1. Is every score and recommendation logged in immutable form?
2. Who provides the final authorization signature?
3. Can logs be independently reviewed after strikes?
4. How is responsibility divided among developers, operators, and commanders?

Without auditable logs, the system enables diffusion of responsibility.

---

### STAGE 8: Claim Separation

| Category | Content |
|----------|---------|
| **Publicly reported** | Lavender used to generate large individual target lists in Gaza; limited human review time; linked to residential strikes; reported accepted error rate around 10% |
| **Evidence-based inference** | Mass scoring + short review + residential targeting = structurally high civilian risk |
| **Not claimable without internal evidence** | Exact features, weights, model architecture, full training data, internal thresholds |

---

### Audit Flow Summary

```
1. Scoping & core questions
2. Process mapping
3. Input audit
4. Output & volume audit
5. Human oversight audit
6. Impact audit (Gaza)
7. Accountability & logging
8. Fact vs inference separation
```

---

## Educational SHAP Simulation (Python, English only)

This is a **generic educational simulation**, not a reconstruction of Lavender.

```python
import numpy as np
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix
import shap

# =========================================
# 1. Simulated data (educational only)
# =========================================
np.random.seed(42)
n = 2000

df = pd.DataFrame({
    "comms_score": np.random.uniform(0, 1, n),
    "movement_score": np.random.uniform(0, 1, n),
    "association_score": np.random.uniform(0, 1, n),
    "location_risk": np.random.uniform(0, 1, n),
    "civilian_context_risk": np.random.uniform(0, 1, n),
})

# Simulated label (not a real military model)
df["listed_as_target"] = (
    (df["comms_score"] > 0.62) &
    (df["movement_score"] > 0.55) &
    (df["association_score"] > 0.50) &
    (df["civilian_context_risk"] < 0.80)
).astype(int)

X = df.drop(columns=["listed_as_target"])
y = df["listed_as_target"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

# =========================================
# 2. Simple black-box model
# =========================================
model = RandomForestClassifier(
    n_estimators=300,
    random_state=42
)
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

print("Classification Report")
print(classification_report(y_test, y_pred))
print("Confusion Matrix")
print(confusion_matrix(y_test, y_pred))

# =========================================
# 3. Audit with SHAP
# =========================================
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

if isinstance(shap_values, list):
    sv = shap_values[1]
else:
    sv = shap_values

mean_abs_shap = np.abs(sv).mean(axis=0)
feature_impact = pd.Series(mean_abs_shap, index=X.columns).sort_values(ascending=False)

print("\nSHAP Feature Impact (mean |SHAP|)")
print(feature_impact)

# =========================================
# 4. Audit interpretation (example)
# =========================================
print("\nAudit Notes:")
print("- Highest-impact features dominate the ranking decision.")
print("- If civilian_context_risk has low impact, the model underweights civilian context.")
print("- Large candidate volume plus weak civilian weighting increases false-positive harm risk.")
print("- This is an educational example only, not a claim about any real system.")
```

### SHAP vs LIME

| Aspect | SHAP | LIME |
|------|------|------|
| Theoretical basis | Strong | Local heuristic |
| Stability | Higher | Lower |
| Audit suitability | Preferred | Secondary only |
| Global view | Strong | Weak |

**Recommendation:** Use **SHAP** as the primary explanation method for audit work.

---
## [Lavender Audit](https://github.com/BlackAlph4ndr01D/xai-audit-protocol/wiki/Lavender-Audit.md)