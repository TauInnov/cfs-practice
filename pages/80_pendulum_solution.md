---
orphan: true
---

# פתרון: 1. מטוטלת במעבדה

<p><a href="../board.html?round=pendulum">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">&#8288;$g \approx 9.79$</span> m/s².

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

pi = 3.141592653589793
L = np.array([0.2, 0.4, 0.6, 0.8, 1.0])      # length of the string (m)

# the stopwatch time of 10 full swings (s): one row per length, one column per student
T10 = [[8.93, 9.1, 9.03, 8.9, 9.06, 8.15],
       [12.77, 12.63, 12.77, 12.75, 12.61, 11.27],
       [15.59, 15.47, 15.79, 15.65, 15.41, 14.04],
       [18.0, 17.99, 17.87, 18.1, 17.97, 16.02],
       [20.03, 20.06, 19.89, 19.98, 19.86, 18.05]]
```

## שלב אחר שלב

**1. מה כל ציר.** הצורה היא <span dir="ltr">`(5, 6)`</span>: ציר 0 הוא האורך, וציר 1 הוא הסטודנט. <span dir="ltr">`T10_arr[2]`</span> הוא כל המדידות באורך 0.6 מטר, ו-<span dir="ltr">`T10_arr[:, 2]`</span> הוא כל המדידות של הסטודנט השלישי. <span dir="ltr">`T10_arr.mean()`</span> מערבב את כל האורכים ואת כל הסטודנטים, ואין לו משמעות פיזיקלית. הממוצע של הסטודנט השישי נמוך בכ-10% משל האחרים: הוא כנראה ספר 9 תנודות במקום 10.

```python
T = T10_arr / 10                 # the period of one swing (s)
print(T.mean(axis=0))            # [1.506 1.505 1.507 1.508 1.498 1.351]: student 6 is short
T_clean = T[:, :5]
```

**2. מלולאה לשורה אחת.**

```python
N = T_clean.shape[1]
T_mean = T_clean.mean(axis=1)
sem = T_clean.std(axis=1, ddof=1) / np.sqrt(N)
print(np.all(abs(T_mean - np.array(mean_list)) < 1e-12))   # True
print(np.all(abs(sem - np.array(sem_list)) < 1e-12))       # True
print(L[sem.argmax()])                                     # 0.6
```

**3. מנוסחה לפונקציה.** ערכי <span dir="ltr">&#8288;$g$</span> בחמשת האורכים קרובים זה לזה, בין 9.74 ל-9.91. עם סטודנט אחד, <span dir="ltr">&#8288;$N - 1 = 0$</span>: `std` עם <span dir="ltr">`ddof=1`</span> מחלק באפס, ומחזיר `nan` עם אזהרה. מדידה אחת לא מספיקה כדי להעריך פיזור.

```python
def g_pendulum(L_m, T_s):
    return 4 * pi**2 * L_m / T_s**2

print(abs(g_pendulum(0.994, 2.0) - 9.81) < 0.01)   # True
g_vals = g_pendulum(L, T_mean)
print(g_vals)                                      # [9.739 9.781 9.756 9.763 9.905]

one = T_clean[:, :1]
print(one.std(axis=1, ddof=1) / np.sqrt(one.shape[1]))   # [nan nan nan nan nan]
```

**4. תיקון קוד.** אחרי הסרת הסטודנט השישי, הצורה של `T_clean` היא <span dir="ltr">`(5, 5)`</span>. לכן <span dir="ltr">`axis=0`</span>, ממוצע של כל סטודנט על פני האורכים, נותן מערך באותה צורה כמו הממוצע הנכון, ואין שגיאה. בגרף <span dir="ltr">&#8288;$g$</span> עולה עם האורך, מכ-3.5 ועד כ-17. הטעות השנייה: `std` בלי <span dir="ltr">`ddof=1`</span> מחלק ב-<span dir="ltr">&#8288;$N$</span>, וקווי השגיאה קטנים מדי.

```python
N = T_clean.shape[1]
T_mean = T_clean.mean(axis=1)
sem = T_clean.std(axis=1, ddof=1) / np.sqrt(N)
g_vals = g_pendulum(L, T_mean)
g_err = 2 * g_vals * sem / T_mean

fig, ax = plt.subplots()
ax.errorbar(L, g_vals, yerr=g_err, fmt="o", capsize=4, label="measured")
ax.axhline(g_vals.mean(), color="gray", linestyle="--", label="mean")
ax.set_xlabel("L (m)")
ax.set_ylabel("g (m/s^2)")
ax.legend()
plt.show()
print(f"g = {g_vals.mean():.2f} m/s^2")      # g = 9.79 m/s^2
```

## תשובות שגויות נפוצות

- **10.13:** הסטודנט השישי נשאר בנתונים.
- **10.47:** <span dir="ltr">`axis=0`</span> לא תוקן.
- **0.10:** הזמן של 10 תנודות לא חולק ב-10.

## למי שסיים

**(א)**

```python
T10_new = [21.93, 21.85, 21.93, 21.85, 22.03]
T_new = np.array(T10_new) / 10
T_more = np.concatenate([T_clean, T_new[None, :]])   # shape (6, 5)
L_more = np.concatenate([L, np.array([1.2])])
print(g_pendulum(L_more, T_more.mean(axis=1)).mean())   # about 9.80
```

**(ב)** `reshape` לא מחליף צירים: על מערך בצורה <span dir="ltr">`(5, 5)`</span> הוא לא משנה כלום, ולכן <span dir="ltr">`by_student[0]`</span> הוא עדיין האורך הראשון, ולא הסטודנט הראשון. מחליפים צירים עם <span dir="ltr">`T_clean.T`</span>, ואז <span dir="ltr">`by_student[0]`</span> שווה ל-<span dir="ltr">`T_clean[:, 0]`</span>.

<p><a href="../board.html?round=pendulum">→ חזרה ללוח התשובות</a></p>
