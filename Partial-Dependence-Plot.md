**✅ Partial Dependence Plot (PDP)**

**Partial Dependence Plot (PDP)** is one of the most intuitive and widely used techniques in Explainable AI. It shows the **relationship between one (or two) features and the model's prediction**, while averaging out the effects of all other features.

### **How PDP Works**

1. Fix all other features at their average values.
2. Vary the target feature across its range.
3. Observe how the model's average prediction changes.

**Advantages**:
- Easy to interpret visually.
- Shows global behavior of the model.
- Good for detecting bias.

**Disadvantages**:
- Assumes feature independence (can be misleading if features are correlated).
- Only works well for 1 or 2 features at a time.

---

### **Python Code Example (Partial Dependence Plot)**

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.inspection import PartialDependenceDisplay
import xgboost as xgb

# Simulated Lavender dataset (Threat Scoring System)
data = pd.DataFrame({
    'location_hotspot': np.random.randint(0, 2, 500),
    'night_communication': np.random.randint(0, 2, 500),
    'age': np.random.randint(15, 60, 500),
    'male': np.random.randint(0, 2, 500),
    'target': np.random.randint(0, 2, 500)  # 1 = High Threat
})

X = data.drop('target', axis=1)
y = data['target']

# Train model
model = xgb.XGBClassifier(random_state=42)
model.fit(X, y)

# Create Partial Dependence Plot
features = ['age', 'location_hotspot']

fig, ax = plt.subplots(figsize=(12, 6))
PartialDependenceDisplay.from_estimator(
    model, 
    X, 
    features,
    grid_resolution=50,
    kind='average',          # average effect
    ax=ax
)

plt.suptitle('Partial Dependence Plot - Lavender Threat Scoring System')
plt.tight_layout()
plt.show()

# Two-feature PDP (Interaction)
fig, ax = plt.subplots(figsize=(10, 8))
PartialDependenceDisplay.from_estimator(
    model,
    X,
    [('age', 'location_hotspot')],
    grid_resolution=20,
    kind='average',
    ax=ax
)
plt.title('2D Partial Dependence: Age vs Location Hotspot')
plt.show()
```

### **Example Interpretation (in context of Israeli Military AI)**

- **Age PDP**: If the line goes up sharply after age 18–35, it shows the model heavily penalizes young males — a clear sign of bias.
- **Location Hotspot PDP**: Higher values in Gaza or West Bank areas significantly increase the threat score, proving geographic bias.
- **Interaction Plot**: Shows how age and location together create extremely high threat scores for young men in certain areas.

### **Relevance to Palestine**

PDP is very effective for proving **systemic bias** in systems like Lavender and Wolf Pack:
- It can visually demonstrate that features like “being in Gaza”, “young male”, or “night communication” are the strongest predictors for being targeted.
- This becomes strong evidence for algorithmic discrimination and war crimes.
 

## [[Integrated Gradients]]