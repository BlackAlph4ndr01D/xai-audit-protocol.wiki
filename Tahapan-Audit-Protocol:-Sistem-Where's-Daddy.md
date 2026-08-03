**Audit Protocol: “Where’s Daddy?”**  
**Use in Palestine (Gaza focus)**  
*Based on publicly reported findings. No technical speculation beyond what has been disclosed.*

---

### 0. Object Definition

**Where’s Daddy?** is a tracking/support system reported to have been used by the Israeli military to locate individuals (often after they have been flagged by other systems) and identify when they are present at a family residence.  

According to public investigative reporting (+972 Magazine and related sources):
- It is used to track target individuals to private homes.
- It supports strike timing based on presence at a residence.
- It operates within a broader targeting chain that can include other AI-assisted systems.
- The practice raises serious concerns because family homes are civilian objects under international humanitarian law, and presence-based targeting in dense residential areas carries high civilian risk.

This audit protocol is an **external (black-box + process + impact)** framework. It does not claim access to internal models or logs.

---

### STAGE 1: Scoping & Core Questions

Mandatory questions:
1. What inputs feed Where’s Daddy? (location signals, comms metadata, prior target lists, etc.)
2. What constitutes a “presence” decision at a residence?
3. How is the individual linked to a specific family home?
4. What human review occurs before a strike is authorized based on presence?
5. What civilian-risk threshold is accepted when striking a home?
6. Who is accountable in the chain of command for presence-based home strikes?

**Audit limit:** Without internal logs, model access, and raw sensor data, the audit can only work from public reporting, impact data, and secondary evidence.

---

### STAGE 2: Process Mapping

Publicly described conceptual flow:

```
Prior target designation (e.g. from other systems)
        ↓
Where’s Daddy? (track individual → residence)
        ↓
Presence detection at family home
        ↓
Human review / authorization
        ↓
Strike execution
```

**What must be audited:**
- Whether presence detection is treated as sufficient grounds for striking a home
- Whether the system distinguishes between the target and other civilians in the same residence
- Whether human review is substantive or merely formal

---

### STAGE 3: Input Audit

Reported/associated input categories (public level):
- Location-related signals
- Communications-related indicators
- Prior target identification
- Residential mapping / address linkage

**External audit checks:**
- How is a person linked to a specific home?
- How current is that linkage?
- What happens when multiple people share the same residence?
- Is there any correction mechanism for outdated or wrong associations?

---

### STAGE 4: Output & Decision Audit

Metrics that should be demanded:
- Number of presence-based home recommendations
- Rate of execution vs rejection
- Time between presence detection and strike
- Proportion of strikes on residences involving multiple civilians

**Critical question:**  
If the system’s core function is to find a person at home, how does the process account for the civilian character of that location?

---

### STAGE 5: Human Oversight Audit

Indicators:
- Average review time before authorization
- Authority and practical ability to reject a recommendation
- Existence of auditable decision logs
- Operational pressure to act quickly on presence alerts

If review is extremely short, the claim of meaningful human control weakens substantially.

---

### STAGE 6: Impact Audit (Gaza)

Compare:
- Claims of targeted, individual-focused action
- Outcomes involving family homes and civilian casualties
- Pattern of residential strikes linked to presence-based logic

**Audit principle:**  
A system that operationalizes “hit them when they are home” must be judged by the civilian harm that follows in dense residential environments.

---

### STAGE 7: Accountability & Logging

Required questions:
1. Is every presence decision logged in a durable, reviewable form?
2. Who signs the final authorization?
3. Can logs be independently reviewed after the fact?
4. Where does responsibility sit: system designers, operators, or commanders?

Without auditable logs, responsibility becomes diffuse.

---

### STAGE 8: Claim Separation

| Category | Content |
|----------|---------|
| **Publicly reported** | System used to track individuals to family homes and support strike timing based on presence |
| **Evidence-based inference** | Presence-based home targeting in dense civilian areas carries structurally high civilian risk |
| **Not claimable without internal evidence** | Exact model parameters, full sensor stack, internal confidence thresholds |

---

### Audit Flow Summary

```
1. Scoping & core questions
2. Process mapping
3. Input audit
4. Output & decision audit
5. Human oversight audit
6. Impact audit (Gaza)
7. Accountability & logging
8. Fact vs inference separation
```

---

## Educational SHAP Simulation (Python, English only)

This is a **generic educational simulation**, not a reconstruction of Where’s Daddy?.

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
n = 1000

df = pd.DataFrame({
    "location_confidence": np.random.uniform(0, 1, n),
    "home_linkage_score": np.random.uniform(0, 1, n),
    "recent_presence_signal": np.random.uniform(0, 1, n),
    "civilian_occupancy_risk": np.random.uniform(0, 1, n),
    "prior_target_flag": np.random.randint(0, 2, n),
})

# Simulated label (not a real military model)
df["strike_recommended"] = (
    (df["location_confidence"] > 0.70) &
    (df["home_linkage_score"] > 0.65) &
    (df["recent_presence_signal"] > 0.60) &
    (df["civilian_occupancy_risk"] < 0.75)
).astype(int)

X = df.drop(columns=["strike_recommended"])
y = df["strike_recommended"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, random_state=42
)

# =========================================
# 2. Simple black-box model
# =========================================
model = RandomForestClassifier(
    n_estimators=200,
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
print("- Highest-impact features drive the model's recommendation most strongly.")
print("- If civilian_occupancy_risk has low impact, the model underweights civilian presence in the home.")
print("- This is an educational example of reading audit output, not a claim about any real system.")
```

### SHAP vs LIME (for this audit use-case)

| Aspect | SHAP | LIME |
|------|------|------|
| Theoretical basis | Strong | Local heuristic |
| Stability | Higher | Lower |
| Audit suitability | Preferred | Secondary only |
| Global view | Strong | Weak |

**Recommendation:** Use **SHAP** as the primary audit explanation method.

---
 
## [[Tahapan Audit Protocol: Sistem Lavender]]