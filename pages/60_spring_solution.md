---
orphan: true
---

# פתרון: 1. קפיץ במעבדה

<p><a href="../board.html?round=spring">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">&#8288;$k \approx 19.72$</span> N/m, מחמש המדידות שבתחום האלסטי.

## הנתונים

```python
import numpy as np

g = 9.81            # gravitational acceleration (m/s^2)
L0_cm = 20.0        # length of the spring with no weight on it (cm)
x_max_cm = 13.0     # the spring is elastic up to this extension (cm)

# the hanging mass (g) and the length of the spring (cm); the first measurement has no weight
masses_g = [0, 50, 100, 150, 200, 250, 300, 350]
lengths_cm = [20.0, 22.4, 25.1, 27.4, 30.0, 32.6, 36.9, 42.5]
```

## שלב אחר שלב

**1. רשימה מול מערך.** כפל רשימה במספר שלם חוזר על הרשימה, וכפל מערך פועל על כל איבר. אי אפשר לחסר מספר מרשימה (`TypeError`), אבל ממערך אפשר. `m_arr` נוצר משלמים, ולכן 50.5 נשמר כ-50, בלי אזהרה:

```python
m_arr = np.array(masses_g, dtype=float)
m_arr[1] = 50.5        # now it stays 50.5
```

**2. מלולאה לשורה אחת.**

```python
x = (np.array(lengths_cm) - L0_cm) / 100      # m
F = np.array(masses_g) / 1000 * g             # N
print(np.all(np.abs(x - np.array(x_list)) < 1e-12))   # True
print(np.all(np.abs(F - np.array(F_list)) < 1e-12))   # True
print((x > x_max_cm / 100).sum())             # 2
```

**3. מנוסחה לפונקציה, ומקרי קצה.** במדידה הראשונה אין משקולת, ולכן <span dir="ltr">&#8288;$0/0$</span>. ברשימה זה היה `ZeroDivisionError`. ב-NumPy מתקבל `nan` עם אזהרה בלבד, והריצה ממשיכה. `nan > 0` הוא `False`, ולכן הבדיקה על כל `k_full` נכשלת, והבדיקה אחרי המסכה עוברת:

```python
def spring_constant(m_kg, x_m, g=g):
    return m_kg * g / x_m

print(spring_constant(0.1, 0.05))             # 19.62
k_full = spring_constant(np.array(masses_g) / 1000, x)   # k_full[0] is nan
elastic = (x > 0) & (x <= x_max_cm / 100)
print(np.all(k_full[elastic] > 0))            # True
print(np.all(k_full > 0))                     # False
```

**4. תיקון קוד.** השגיאה הראשונה: `and` על מערכים עוצר ב-`ValueError`. השגיאה השנייה שקטה: `m_g` נוצר משלמים, ולכן 149.5 נשמר כ-149.

```python
m_g = np.array(masses_g, dtype=float)
m_g[3] = 149.5
L_cm = np.array(lengths_cm)

x_cm = L_cm - L0_cm
k = spring_constant(m_g / 1000, x_cm / 100)
elastic = (x_cm > 0) & (x_cm <= x_max_cm)
k_mean = k[elastic].mean()
print(f"k = {k_mean:.2f} N/m")              # k = 19.72 N/m
```

## תשובות שגויות נפוצות

- **19.70:** `m_g` נשאר מערך של שלמים, והמסה נשמרה כ-149.
- **18.75:** בממוצע גם שתי המדידות שמעבר לתחום האלסטי.
- **nan:** המדידה בלי משקולת נכנסה לממוצע.
- **0.20:** ההתארכות נשארה בסנטימטרים.

## למי שסיים

**(א)**

```python
def mean_elastic_k(masses_g, lengths_cm, L0_cm=L0_cm, x_max_cm=x_max_cm):
    m_g = np.array(masses_g, dtype=float)
    x_cm = np.array(lengths_cm, dtype=float) - L0_cm
    k = spring_constant(m_g / 1000, x_cm / 100)
    elastic = (x_cm > 0) & (x_cm <= x_max_cm)
    return k[elastic].mean(), elastic.sum()
```

**(ב)** מודפס <span dir="ltr">`[0.    0.024 0.051 7.4  ]`</span>: הפריסה היא תצוגה (view) של `x_cm`, ולכן החילוק משנה גם אותו. מתקנים עם <span dir="ltr">`x_cm[1:3].copy()`</span>.

<p><a href="../board.html?round=spring">→ חזרה ללוח התשובות</a></p>
