# Parametric Curve Fitting with `scipy.optimize.minimize`

This repository contains a Python script that fits a parametric curve to 2D data (`x`, `y`) by minimizing the average Euclidean distance between the data points and a parametric model using `scipy.optimize.minimize` (L-BFGS-B).

---

## 📘 Table of Contents

- [What it does](#what-it-does)
- [Model / Parametric curve](#model--parametric-curve)
- [Files expected](#files-expected)
- [Requirements](#requirements)
- [How to run](#how-to-run)
- [Output / Results](#output--results)
- [Tuning & Notes](#tuning--notes)
- [Troubleshooting](#troubleshooting)
- [Extending / Visualizing](#extending--visualizing)
- [License & Contact](#license--contact)

---

## ⚙️ What it does

The script:

1. Loads 2D point data from `xy_data.csv`.
2. Defines a parametric curve `parametric_curve(t, theta, M, X)` that maps parameter `t` to `(x, y)` using three parameters:
   - `theta` — rotation/angle parameter  
   - `M` — exponential growth/scaling factor in the radial perturbation  
   - `X` — x-axis translation offset
3. Uses `scipy.optimize.minimize` (L-BFGS-B) to find parameters that minimize the average Euclidean distance between the observed points and the curve evaluated at a set of `t` values (`np.linspace(6, 60, n_points)`).
4. Prints optimized parameters and average fitting error.

---

## 📈 Model / Parametric Curve

The parametric curve is defined as:

```python
def parametric_curve(t, theta, M, X):
    x = t * np.cos(theta) - np.exp(M * np.abs(t)) * np.sin(0.3 * t) * np.sin(theta) + X
    y = 42 + t * np.sin(theta) + np.exp(M * np.abs(t)) * np.sin(0.3 * t) * np.cos(theta)
    return x, y
```

Objective function minimized:

\[
\text{Mean Distance} = \frac{1}{N} \sum_{i=1}^{N} \sqrt{(x_i - x_{\text{pred},i})^2 + (y_i - y_{\text{pred},i})^2}
\]

Optimization setup:

```python
bounds = [(0.7, 0.9), (0.06, 0.09), (15, 25)]
initial_guess = [0.8, 0.075, 20]
method = 'L-BFGS-B'
```

---

## 📄 Files Expected

**Required:**
- `xy_data.csv` — CSV file with columns `x` and `y`.

Example format:

```csv
x,y
12.34,56.78
13.21,57.04
...
```

**Script:**
- `fit_curve.py` — the main script (the one provided).

---

## 🧩 Requirements

Install dependencies:

```bash
pip install numpy pandas scipy
```

Optional (for plotting):

```bash
pip install matplotlib
```

Recommended versions:
- numpy ≥ 1.20  
- pandas ≥ 1.2  
- scipy ≥ 1.6  
- matplotlib ≥ 3.3 (optional)

---

## ▶️ How to Run

1. Place `xy_data.csv` in the same folder as `fit_curve.py`.
2. Run the script:

```bash
python fit_curve.py
```

💡 On Windows, the script automatically fixes `charmap` encoding issues:
```python
if sys.platform == 'win32':
    sys.stdout.reconfigure(encoding='utf-8')
    sys.stderr.reconfigure(encoding='utf-8')
```

---

## 📊 Output / Results

After running, the console prints:

- Data range (`x` and `y`)
- Optimized parameters (`θ`, `M`, `X`)
- Average fitting error
- Optimization success flag

Example output:

```
Data range: x=[10.0, 55.0], y=[20.0, 60.0]
Optimized parameters: θ=0.8123, M=0.0756, X=19.8765
Average error: 0.0234

Results summary:
  optimized_theta: 0.8123
  optimized_M: 0.0756
  optimized_X: 19.8765
  average_error: 0.0234
  optimization_success: True
```

---

## 🧠 Tuning & Notes

- **Bounds / Initial Guess:** Adjust if the optimization converges to poor results.
- **t-values:** Script assumes `t ∈ [6, 60]`. Modify if your dataset was generated with a different range.
- **Objective:** Uses mean Euclidean distance — for robustness, you may use median or squared error.
- **Optimization:** Try `scipy.optimize.differential_evolution` for global search if local minima are suspected.

---

## 🧰 Troubleshooting

| Issue | Possible Fix |
|--------|---------------|
| `FileNotFoundError` | Ensure `xy_data.csv` is in the same directory. |
| `KeyError: 'x' or 'y'` | Check that CSV headers are exactly `x` and `y`. |
| `optimization_success: False` | Try a different initial guess or expand parameter bounds. |
| Large average error | Check if your data matches the expected parametric form. |
| Encoding errors on Windows | Run `chcp 65001` or in PowerShell (UTF-8 default). |

---

## 🧭 Extending / Visualizing

### Plot results

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(8,6))
plt.scatter(x_data, y_data, label='Data', s=20)
plt.plot(x_fit, y_fit, label='Fitted Curve', linewidth=2)
plt.legend()
plt.xlabel('x')
plt.ylabel('y')
plt.title('Data vs Fitted Parametric Curve')
plt.axis('equal')
plt.show()
```

### Save Fitted Curve

```python
fit_df = pd.DataFrame({'t': t_vals_fine, 'x_fit': x_fit, 'y_fit': y_fit})
fit_df.to_csv('fitted_curve.csv', index=False)
```

### Save Results to JSON

```python
import json
with open('fit_results.json', 'w') as f:
    json.dump(results_dict, f, indent=2)
```

---

## 💡 Suggested Enhancements

- Use **global optimization** (`differential_evolution`) followed by local refinement.
- Add a **visualization module** for automatic plotting.
- Implement **error bars or uncertainty quantification**.
- Add CLI argument parsing (e.g., specify CSV file path and bounds as arguments).

---

## 📜 License & Contact

This project is open for educational and research use.  
You are free to reuse or modify it with credit.

**Author:** THANNERU VENKATESH 
**Institution:** Amrita Vishwa Vidyapeetham, Amaravati  

---
