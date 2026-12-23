---
orphan: true
---

# פתרון: 1. ריצת 100 מטר

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`8.02`</span> מטר לשנייה.

## הנתונים

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import integrate

names = ["Noa", "Ido", "Maya", "Omer", "Shira"]
x = np.array([0, 20, 40, 60, 80, 100])      # position of each mark on the track (m)

# the time each runner crossed each mark (s): one row per runner, one column per mark
t = np.array([[0.0, 3.49, 6.16, 8.88, 11.73, 14.77],
              [0.0, 3.56, 5.99, 8.38, 10.85, 13.39],
              [0.0, 3.85, 6.66, 9.58, 12.76, 16.11],
              [0.0, 3.46, 5.82, 8.06, 10.35, 12.67],
              [0.0, 3.97, 6.54, 8.98, 11.47, 14.06]])
```

## סעיף אחר סעיף

**א.** שורה (2). שורה (1) הפוכה: מה שיוצא הוא שניות למטר, בערך 0.15. שורה (3) נעצרת עם <span dir="ltr">`ValueError: operands could not be broadcast together with shapes (5,) (4,6)`</span>, כי <span dir="ltr">`axis=0`</span> מחסר בין רצים ולא בין סימונים. שורה (4) רצה בלי שגיאה, אבל היא נותנת את המהירות הממוצעת מהזינוק ועד כל סימון, ולא את המהירות בכל מקטע.

```python
v = np.diff(x) / np.diff(t, axis=1)          # line (2): runner, segment (m/s)
print(v.shape)                                # (5, 5)
```

**ב.** מודפסים <span dir="ltr">`(5, 5)`</span> ו-<span dir="ltr">`1.73`</span>. לכל רץ יש 5 מקטעים, ולכל מקטע זמן אמצע אחד. <span dir="ltr">`t_mid[3, 0]`</span> הוא אמצע המקטע הראשון של עומר: <span dir="ltr">&#8288;$(0 + 3.46) / 2 = 1.73$</span>.

```python
# (5, 5)
# 1.73
```

**ג.** שורה 3: הנקודות מצוירות מול <span dir="ltr">`t[i, :-1]`</span>, הזמן בתחילת כל מקטע. האורכים מתאימים ואין שגיאה, אבל כל נקודה זזה חצי מקטע אחורה, ולכן הנקודה הראשונה נופלת על 0 שניות. המהירות של מקטע שייכת לאמצע שלו, <span dir="ltr">`t_mid[i]`</span>. שורה 8: `v` בצורה <span dir="ltr">`(5, 5)`</span>, ולכן <span dir="ltr">`axis=0`</span> רץ בלי שגיאה. הוא נותן את המהירות המרבית בכל **מקטע**, <span dir="ltr">`[5.78 8.47 8.93 8.73 8.62]`</span>, ולא של כל רץ. לאורך המקטעים זה <span dir="ltr">`axis=1`</span>.

```python
fig, ax = plt.subplots()
for i in range(len(names)):
    ax.plot(t_mid[i], v[i], "o-", label=names[i])          # line 3: the middle of every segment
ax.set_xlabel("t (s)")
ax.set_ylabel("v (m/s)")
ax.legend()
plt.show()
v_top = v.max(axis=1)     # line 8: along the segments, one value per runner
print(v_top[0])                                             # 7.490636704119851
print(f"mean top speed = {v_top.mean():.2f} m/s")           # mean top speed = 8.02 m/s
```

**ד.** המסכה <span dir="ltr">`t_a < t_b`</span> מסמנת את הסימונים שבהם a חצה ראשון, ו-<span dir="ltr">`[0]`</span> בוחר את הראשון מביניהם, כמו בתבנית 4. כשאין אף סימון כזה, <span dir="ltr">`x[ahead]`</span> ריק, ו-<span dir="ltr">`[0]`</span> היה נעצר עם <span dir="ltr">`IndexError`</span>. לכן בודקים קודם עם <span dir="ltr">`np.any`</span>. שירה מזנקת לאט, ועוקפת את נועה רק בסימון של 80 מטר. מאיה אף פעם לא לפני נועה.

```python
def first_ahead(t_a, t_b, x):
    ahead = t_a < t_b                 # True at every mark where runner a crossed first
    if not np.any(ahead):
        return None
    return x[ahead][0]

print(first_ahead(t_a, t_b, x_ex))    # 40
print(first_ahead(t_b, t_a, x_ex))    # 20
print(first_ahead(t_a, t_a, x_ex))    # None
print(first_ahead(t[4], t[0], x))     # 80: Shira is ahead of Noa from 80 m
print(first_ahead(t[2], t[0], x))     # None: Maya is never ahead of Noa
```

## תשובות שגויות נפוצות

- **8.11:** שורה 8 לא תוקנה: הממוצע של המהירות המרבית בכל מקטע.
- **8.93:** <span dir="ltr">`v.max()`</span> בלי `axis`: המהירות של הרץ המהיר ביותר, ולא הממוצע.
- **7.24:** <span dir="ltr">`v.mean()`</span>: הממוצע של כל המהירויות בכל המקטעים, ולא של המרביות.
- **7.09:** המהירות הממוצעת על כל המרוץ, <span dir="ltr">`100 / t[:, -1]`</span>, ולא המרבית.

<p><a href="../board.html?round=sprint">→ חזרה ללוח התשובות</a></p>
