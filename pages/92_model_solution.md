---
orphan: true
---

# פתרון: 3. מודל של ריצה

<p><a href="../board.html?round=model">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`7.5`</span> שניות.

## הנתונים

```python
import numpy as np
```

## סעיף אחר סעיף

**א.** התאוצה קטנה פי 2 בכל צעד, והמהירות מתקרבת ל-8 מטר לשנייה, שם הדחיפה וההתנגדות מתאזנות.

```python
#  n     v[n]      a      v[n+1]
#  0      0        8        4
#  1      4        4        6
#  2      6        2        7
#  3      7        1        7.5
```

**ב.** הערך הראשון ששונה הוא <span dir="ltr">`v[2]`</span>: 8 במקום 6. השגיאה בשורה 4: ההתנגדות מחושבת מ-<span dir="ltr">`v[n + 1]`</span>, התא שהסיבוב הזה ממלא, ובזמן החישוב הוא עדיין 0. לכן ההתנגדות תמיד 0, והמהירות עולה ב-4 בכל צעד. <span dir="ltr">`v[1]`</span> יוצא נכון במקרה, כי גם <span dir="ltr">`v[0]`</span> הוא 0. התיקון: המהירות הנוכחית, <span dir="ltr">`v[n]`</span>.

```python
push, k, dt, n_steps = 8.0, 1.0, 0.5, 5
v = np.zeros(n_steps)
for n in range(n_steps - 1):
    v[n + 1] = v[n] + (push - k * v[n]) * dt     # line 4, fixed: v[n], not v[n + 1]
print(v)                                         # [0.  4.  6.  7.  7.5]
```

**ג.** המיקום הבא הוא המיקום הנוכחי ועוד מהירות כפול `dt`. בצעד הראשון הרץ עוד לא זז, כי <span dir="ltr">`v[0]`</span> הוא 0. ב-(B), המסכה מסמנת את הצעדים שבהם הרץ כבר הגיע ל-5 מטר, ו-<span dir="ltr">`[0]`</span> בוחר את הראשון.

```python
x = np.zeros(n_steps)
for n in range(n_steps - 1):
    v[n + 1] = v[n] + (push - k * v[n]) * dt
    x[n + 1] = x[n] + v[n] * dt                  # (A)
t = np.arange(n_steps) * dt
print(x)                                         # [0.  0.  2.  5.  8.5]
print(t[x >= 5][0])                              # (B) 1.5
```

**ד.** <span dir="ltr">`range(n_steps - 1)`</span> הוא <span dir="ltr">`range(20)`</span>, ולכן הלולאה רצה 20 פעמים, וממלאת את <span dir="ltr">`v[1]`</span> עד <span dir="ltr">`v[20]`</span>. <span dir="ltr">`t`</span> הוא <span dir="ltr">`np.arange(21) * 0.5`</span>, כלומר 0, ‏0.5, ‏1.0 וכן הלאה, ולכן <span dir="ltr">`t[-1]`</span> הוא 10.0: הזמן בצעד 20. מספר הצעד אינו הזמן.

```python
# 20 rounds: range(20) gives n = 0, 1, ..., 19
# t[-1] = 20 * 0.5 = 10.0
```

**50 מטר.**

```python
push, k, dt, n_steps = 8.0, 1.0, 0.5, 21
v = np.zeros(n_steps)
x = np.zeros(n_steps)
for n in range(n_steps - 1):
    v[n + 1] = v[n] + (push - k * v[n]) * dt
    x[n + 1] = x[n] + v[n] * dt
t = np.arange(n_steps) * dt
print(t[x >= 50][0])                             # 7.5
```

**למי שסיים.** עם דחיפה של 6 הרץ מגיע ל-50 מטר אחרי 9.5 שניות.

```python
def run_time(push, k, dt, d):
    n_steps = 100                                # enough steps to reach d
    v = np.zeros(n_steps)
    x = np.zeros(n_steps)
    for n in range(n_steps - 1):
        v[n + 1] = v[n] + (push - k * v[n]) * dt
        x[n + 1] = x[n] + v[n] * dt
    t = np.arange(n_steps) * dt
    return t[x >= d][0]

print(run_time(8.0, 1.0, 0.5, 5))                # 1.5
print(run_time(6.0, 1.0, 0.5, 50))               # 9.5
```

## תשובות שגויות נפוצות

- **4.5:** בשורה של המיקום חסר `dt`: <span dir="ltr">`x[n] + v[n]`</span>.
- **7:** המיקום עודכן עם המהירות החדשה, <span dir="ltr">`v[n + 1]`</span>, ולא עם <span dir="ltr">`v[n]`</span> כמו בנוסחה.
- **15:** מספר הצעד, ולא הזמן.

<p><a href="../board.html?round=model">→ חזרה ללוח התשובות</a></p>
