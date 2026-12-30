---
orphan: true
---

# פתרון: 2. התפשטות היקום

<p><a href="../board.html?round=hubble">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`2.0`</span> מיליארד שנה, עבור <span dir="ltr">&#8288;$H = 500$</span>.

## הנתונים

```python
import numpy as np
import pandas as pd

log = pd.DataFrame({
    "distance": [2.0, 0.5, 1.0, 0.5, 2.0, 1.0],
    "velocity": [1000, 250, 400, 350, 1100, 500],
})
means = log.groupby("distance")["velocity"].mean()
v_mean = means.to_numpy()
dv = 50
H_values = np.array([400, 500, 600, 700])


def chi2(y, y_fit, dy):
    """Chi-squared of the model y_fit against y, with errors dy."""
    return (((y - y_fit) / dy)**2).sum()
```

## סעיף אחר סעיף

**א.** הקבוצות ב-<span dir="ltr">`means`</span> ממוינות לפי המרחק, מהקטן לגדול, ולא לפי סדר השורות בטבלה. הקבוצה הראשונה היא המרחק 0.5, והממוצע של 250 ו-350 הוא 300.

```python
print(v_mean[0])                         # 300.0
print(v_mean)                            # [ 300.  450. 1050.]
```

**ב.** השגיאה בשורה 1. <span dir="ltr">`unique()`</span> מחזיר את המרחקים לפי סדר השורות בטבלה: 2.0, ‏0.5, ‏1.0. הממוצעים מסודרים לפי 0.5, ‏1.0, ‏2.0, ולכן כל מהירות הושוותה למרחק אחר. את המרחקים לוקחים מה-<span dir="ltr">`index`</span> של אותה תוצאה.

```python
d = means.index.to_numpy()               # line 1, fixed
chi2_values = np.array([chi2(v_mean, H * d, dv) for H in H_values])
print(d)                                 # [0.5 1.  2. ]
print(chi2_values)                       # [30.  3. 18. 75.]
```

לדוגמה, עבור <span dir="ltr">&#8288;$H = 500$</span> המודל נותן 250, 500 ו-1000. השארים הם 50, מינוס 50 ו-50, כל אחד מהם שגיאת מדידה אחת, ולכן χ² הוא 3.

**ג.** B ו-D. <span dir="ltr">`argmin()`</span> לבדו מחזיר את המיקום של הערך הקטן ביותר, ו-<span dir="ltr">`H_values`</span> באותו מיקום הוא ה-H עצמו. בחירה במסכה נותנת מערך, גם כשיש בו איבר אחד, ולכן C מדפיסה סוגריים מרובעים. <span dir="ltr">`[0]`</span> שולף ממנו את המספר.

```python
print(chi2_values.argmin())                               # (A)  1
print(H_values[chi2_values.argmin()])                     # (B)  500
print(H_values[chi2_values == chi2_values.min()])         # (C)  [500]
print(H_values[chi2_values == chi2_values.min()][0])      # (D)  500
```

**ד.** מחלקים כל שארית בשגיאת המדידה, ולוקחים ערך מוחלט. ההשוואה נותנת מערך של <span dir="ltr">`True`</span> ו-<span dir="ltr">`False`</span>, והסכום שלו הוא מספר ערכי <span dir="ltr">`True`</span>. עבור <span dir="ltr">&#8288;$H = 700$</span> כל המדידות נמוכות מהמודל, במרחקים של 1, 5 ו-7 שגיאות. בלי הערך המוחלט הפונקציה מחזירה 0.

```python
def count_far(y, y_fit, dy, limit):
    """Number of measurements more than limit errors from y_fit."""
    return (np.abs((y - y_fit) / dy) > limit).sum()


print(count_far(v_mean, 700 * d, dv, 3))      # 2
print(count_far(v_mean, 500 * d, dv, 3))      # 0
```

**הגשה.**

```python
H_best = H_values[chi2_values.argmin()]
age = 1000 / H_best
print(age)                                    # 2.0
```

כדור הארץ בן 4.5 מיליארד שנה, כלומר יותר מגיל היקום שהתקבל. המרחקים שמדד האבל היו קטנים מדי. לפי המדידות של היום H הוא כ-70, והיקום בן כ-13.8 מיליארד שנה.

## תשובות שגויות נפוצות

- **2.5:** ה-H שמתקבל מהקוד השגוי של סעיף ב, 400.
- **500:** ערך הקבוע, ולא גיל היקום.
- **1000:** חלוקה ב-<span dir="ltr">`argmin()`</span>, כלומר במיקום 1, במקום ב-H עצמו.

<p><a href="../board.html?round=hubble">→ חזרה ללוח התשובות</a></p>
