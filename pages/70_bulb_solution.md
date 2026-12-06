---
orphan: true
---

# פתרון: 1. נורת להט

<p><a href="../board.html?round=bulb">→ חזרה ללוח התשובות</a></p>

**התשובה:** 4.8 וולט.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

R_cold = 20.0       # resistance of the cold filament (ohm)
I_err = 2.0         # error of every current reading (mA)

V = np.linspace(0, 12, 11)              # voltage on the bulb (V)
I_mA = np.array([0.0, 59.6, 120.7, 178.9, 234.5, 281.0,
                 318.2, 349.6, 376.8, 401.5, 423.9])    # measured current (mA)

# 30 repeated readings of the current at 6 V (mA), for section 4
I_6V = np.array([281.0, 281.4, 280.6, 279.7, 280.3, 279.5, 281.1, 283.0, 280.3, 280.1,
                 281.7, 281.5, 281.2, 279.6, 281.0, 282.0, 279.0, 280.3, 278.1, 279.1,
                 278.2, 280.6, 279.1, 281.4, 281.2, 280.7, 277.2, 280.2, 280.9, 281.2])
```

## שלב אחר שלב

**1. קו מול נקודות.** המודל צויר כנקודות והמדידות כקו, ההפך מהנדרש. `V / R_cold` נותן אמפר, והציר במיליאמפר, ולכן המודל צמוד לאפס. חסרים יחידה בציר האופקי ומקרא.

```python
I_model = V / R_cold * 1000        # mA

fig, ax = plt.subplots()
ax.plot(V, I_model, color="gray", label="Ohm's law")
ax.scatter(V, I_mA, label="bulb")
ax.set_xlabel("V (V)")
ax.set_ylabel("I (mA)")
ax.legend()
plt.show()
```

**2. קווי שגיאה.**

```python
gap = I_mA - I_model
off = (gap > I_err) | (gap < -I_err)

fig, ax = plt.subplots()
ax.plot(V, I_model, color="gray", label="Ohm's law")
ax.errorbar(V, I_mA, yerr=I_err, fmt="o", capsize=4, label="bulb")
ax.scatter(V[off], I_mA[off], color="tab:red", s=100, label="off Ohm's law")
ax.set_xlabel("V (V)")
ax.set_ylabel("I (mA)")
ax.legend()
plt.show()

print(f"the bulb leaves Ohm's law at {V[off][0]:.1f} V")   # 4.8 V
```

**3. שני פאנלים.** אחרי `plt.subplots(2, 1)`, הפקודה `plt.scatter` מציירת על הציר הפעיל, שהוא הציר שנוצר אחרון, התחתון. לכן שני הגדלים מופיעים בפאנל התחתון, והעליון ריק. ב-0 וולט <span dir="ltr">&#8288;$R = 0/0$</span>, ולכן `R_bulb[0]` הוא `nan`, עם אזהרה. Matplotlib פשוט לא מצייר נקודה כזאת, בלי הודעה.

```python
fig, axs = plt.subplots(2, 1, sharex=True)
axs[0].scatter(V, I_mA)
axs[1].scatter(V, R_bulb)
axs[1].axhline(R_cold, color="gray", linestyle="--", label="cold filament")
axs[0].set_ylabel("I (mA)")
axs[1].set_ylabel("R (ohm)")
axs[1].set_xlabel("V (V)")
axs[1].legend()
plt.show()
```

**4. היסטוגרמה.** בלי `density=True` הגבהים הם מספרי קריאות, ולא צפיפות.

```python
fig, ax = plt.subplots()
counts, edges, bars = ax.hist(I_6V, bins=6, edgecolor="white")
m = I_6V.mean()
ax.plot([m, m], [0, max(counts)], color="tab:red", label="mean of the readings")
ax.plot([I_mA[5], I_mA[5]], [0, max(counts)], color="black", linestyle="--", label="the reading at 6 V")
ax.set_xlabel("I (mA)")
ax.set_ylabel("Number of readings")
ax.legend()
print(counts.sum() == 30)          # True
fig.savefig("bulb_6V.png", dpi=300, bbox_inches="tight")
plt.show()
```

## תשובות שגויות נפוצות

- **1.2:** המודל נשאר באמפר, ולכן כל המדידות נראות רחוקות ממנו.
- **4:** הוגש האינדקס במערך, ולא המתח.

## למי שסיים

**(א)**

```python
for R in [20, 25, 30]:
    ax.plot(V, V / R * 1000, label=f"R = {R} ohm")
```

**(ב)** `ax.legend()` נקרא לפני שיש עקומות עם תוויות, ולכן המקרא ריק, ומופיעה אזהרה. מעבירים אותו לאחר שתי הקריאות ל-`plot`.

<p><a href="../board.html?round=bulb">→ חזרה ללוח התשובות</a></p>
