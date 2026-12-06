---
orphan: true
---

# פתרון: 2. חוק קפלר השלישי

<p><a href="../board.html?round=kepler">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">&#8288;$M \approx 1.23$</span> מסות שמש.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt

# the solar system: one row per planet, columns: a (AU), T (years)
names = ["Mercury", "Venus", "Earth", "Mars", "Jupiter", "Saturn"]
planets = np.array([[0.387, 0.241],
                    [0.723, 0.615],
                    [1.000, 1.000],
                    [1.524, 1.881],
                    [5.203, 11.862],
                    [9.537, 29.457]])

# star X: one row per planet, columns: a (AU), T (years). T = 0 means: not measured yet
star_x = np.array([[0.31, 0.157],
                   [0.58, 0.394],
                   [1.12, 1.071],
                   [2.05, 0.0],
                   [3.40, 5.643]])
```

## שלב אחר שלב

**1. שורות ועמודות.** הצורה היא <span dir="ltr">`(6, 2)`</span>: שורה לכל כוכב לכת, ועמודה ל-<span dir="ltr">&#8288;$a$</span> ול-<span dir="ltr">&#8288;$T$</span>. <span dir="ltr">`planets[2]`</span> הוא כדור הארץ, <span dir="ltr">`[1.0, 1.0]`</span>, ו-<span dir="ltr">`planets[:, 1]`</span> הוא זמני ההקפה של כל כוכבי הלכת. `ratio` לקח את **השורות** 0 ו-1, כלומר את חמה ואת נוגה, וחילק ביניהן איבר-איבר: יוצאים שני מספרים, כ-9 וכ-27, ולא שישה מספרים ליד 1.

```python
a = planets[:, 0]
T = planets[:, 1]
ratio = T**2 / a**3
print(ratio)          # all close to 1
```

**2. מלולאה לשורה אחת.**

```python
ok = np.all(abs(ratio - 1) < 0.01)        # True
worst_name = names[abs(ratio - 1).argmax()]   # Mercury
```

**3. מנוסחה לפונקציה.** בכוכב הלכת הרביעי <span dir="ltr">&#8288;$T = 0$</span>, ולכן מחלקים באפס: מתקבל `inf` עם אזהרה, והממוצע של כל המערך הוא `inf`. כוכב לכת בלי מדידה לא יכול להשתתף בחישוב.

```python
def star_mass(a_AU, T_yr):
    return a_AU**3 / T_yr**2

print(star_mass(1.0, 1.0))         # 1.0

a_x = star_x[:, 0]
T_x = star_x[:, 1]
print(star_mass(a_x, T_x))         # the fourth value is inf

measured = T_x > 0
M_x = star_mass(a_x[measured], T_x[measured]).mean()
print(f"M = {M_x:.2f} solar masses")    # M = 1.23 solar masses
```

**4. תיקון קוד.** הצורה היא <span dir="ltr">`(3, 6)`</span>: שורה לכל כוכב, עמודה לכל כוכב לכת. הטעות הראשונה: השורש נלקח רק מ-<span dir="ltr">&#8288;$a^3$</span>, ולכן המסה מחלקת את <span dir="ltr">&#8288;$T$</span> ולא את <span dir="ltr">&#8288;$T^2$</span>. בשורה של <span dir="ltr">&#8288;$M = 1$</span> זה לא משנה כלום, אבל <span dir="ltr">`T_table[2] / T_table[1]`</span> נותן 0.5 במקום 0.71. הטעות השנייה: <span dir="ltr">`axis=0`</span> מעלים את ציר הכוכבים, ומחזיר שישה מספרים, אחד לכל כוכב לכת.

```python
T_table = np.sqrt(a**3 / M_stars[:, None])
print(T_table[2] / T_table[1])            # 0.707 for every planet
...
fast = (T_table < 1).sum(axis=1)
print(fast)                               # [2 2 3]
```

## תשובות שגויות נפוצות

- **inf או nan:** כוכב הלכת הרביעי, עם <span dir="ltr">&#8288;$T = 0$</span>, נשאר בחישוב.
- **0.81:** החישוב היה <span dir="ltr">&#8288;$T^2 / a^3$</span>, ההפך מהמסה.
- **2.24:** <span dir="ltr">&#8288;$T$</span> לא הועלה בריבוע.

## למי שסיים

**(א)**

```python
star_x[3, 1] = np.sqrt(star_x[3, 0]**3 / M_x)
print(star_x[3, 1])                  # about 2.65 years
print(np.all(star_x[:, 1] > 0))      # True
```

**(ב)**

```python
new = np.array([5.0, np.sqrt(5.0**3 / M_x)])
star_x = np.concatenate([star_x, new[None, :]])
print(star_x.shape)                  # (6, 2)
```

<p><a href="../board.html?round=kepler">→ חזרה ללוח התשובות</a></p>
