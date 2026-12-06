---
orphan: true
---

# פתרון: 2. טעינת קבל

<p><a href="../board.html?round=capacitor">→ חזרה ללוח התשובות</a></p>

**התשובה:** B, קבל של 220 μF (<span dir="ltr">&#8288;$\tau = 0.22$</span> שנייה).

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

V0 = 9.0          # voltage of the battery (V)
R = 1000.0        # resistance (ohm)

# the capacitors in the kit (microfarad)
kit = {"A": 100, "B": 220, "C": 470, "D": 1000}

# circuit X has one of the capacitors from the kit: time (s) and voltage on the capacitor (V)
t_X = np.linspace(0, 1, 21)
V_X = np.array([0.0, 1.83, 3.22, 4.21, 5.13, 5.85, 6.53, 6.97, 7.42, 7.53, 8.05,
                8.13, 8.35, 8.42, 8.51, 8.67, 8.77, 8.74, 8.79, 8.9, 8.8])
t_err = 0.02      # error of every time reading (s)
V_err = 0.1       # error of every voltage reading (V)
```

## שלב אחר שלב

**1. כמה עקומות.** כל העקומות באותו צבע, ולכן אי אפשר לדעת איזו שייכת לאיזה קבל, גם כשיש מקרא. שש נקודות זמן מחוברות בקווים ישרים, ולכן העקומות שבורות. מודל מציירים על רשת צפופה:

```python
t = np.linspace(0, 1, 200)
fig, ax = plt.subplots()
for name, C in kit.items():
    tau = R * C * 1e-6
    ax.plot(t, V0 * (1 - np.exp(-t / tau)), label=f"{name}: tau = {tau:.2f} s")
ax.errorbar(t_X, V_X, xerr=t_err, yerr=V_err, fmt="o", color="black", capsize=3, label="X")
ax.set_xlabel("t (s)")
ax.set_ylabel("V (V)")
```

**2. סימונים.** הקוד ממשיך את התא של סעיף 1, לפני ה-`legend` וה-`show`:

```python
ax.axhline(0.63 * V0, color="gray", linestyle="--")
ax.text(0.02, 0.63 * V0 + 0.2, "63%")
i = np.where(V_X >= 0.63 * V0)[0][0]
ax.annotate("tau of X", xy=(t_X[i], V_X[i]), xytext=(t_X[i] + 0.15, V_X[i] - 2),
            arrowprops={"arrowstyle": "->"})
ax.set_xticks([R * C * 1e-6 for C in kit.values()])
ax.set_xlim(0, 1)
ax.legend()
plt.show()
```

**3. פאנל לכל קבל.** `axs` הוא מערך דו-ממדי בגודל <span dir="ltr">`(2, 2)`</span>, ולכן `axs[0]` הוא שורה של שני צירים, ולא ציר. למערך אין `plot`, ולכן `AttributeError`.

```python
fig, axs = plt.subplots(2, 2, figsize=(9, 7), sharex=True, sharey=True)
names = list(kit.keys())
deviation = {}
for i in range(len(names)):
    tau = R * kit[names[i]] * 1e-6
    ax = axs[i // 2, i % 2]
    ax.plot(t, V0 * (1 - np.exp(-t / tau)), color="gray")
    ax.scatter(t_X, V_X, s=15)
    diff = V0 * (1 - np.exp(-t_X / tau)) - V_X
    deviation[names[i]] = max(max(diff), max(-diff))
    ax.set_title(f"{names[i]}: max deviation {deviation[names[i]]:.2f} V")
fig.savefig("capacitors.png", dpi=300, bbox_inches="tight")
plt.show()

best = names[0]
for name in names:
    if deviation[name] < deviation[best]:
        best = name
print(best)          # B
```

## תשובות שגויות נפוצות

- **A:** הקיבול נשאר במיקרופאראד, בלי `1e-6`. כל המודלים צמודים לאפס, הסטייה זהה בכולם, והלולאה נשארת עם הראשון.

## למי שסיים

**(א)** עם `1` במקום `1e-6`, <span dir="ltr">&#8288;$\tau$</span> גדול פי מיליון, והקבל כמעט לא נטען בשנייה אחת: כל המודלים קו שטוח באפס. הסטייה בכל הפאנלים זהה, 8.9, ו-`<` לא מחליף את הראשון. לכן נבחר A.

**(ב)** 

```python
tau_B = R * kit["B"] * 1e-6
ax.plot([tau_B, tau_B], [0, V0], color="gray")
```

הקו בזמן 0.22, בין שתי המדידות שהחץ נמצא ביניהן.

<p><a href="../board.html?round=capacitor">→ חזרה ללוח התשובות</a></p>
