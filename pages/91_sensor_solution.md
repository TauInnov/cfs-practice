---
orphan: true
---

# פתרון: 2. מד מהירות

<p><a href="../board.html?round=sensor">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`6.0`</span> שניות. בהגשה באמצע: <span dir="ltr">`14.0`</span> מטר.

## הנתונים

```python
import numpy as np
from scipy import integrate

t = np.array([0.0, 2.0, 4.0, 6.0, 8.0])      # the time of every reading (s)
v = np.array([0.0, 4.0, 6.0, 8.0, 8.0])      # Omer's speed at every reading (m/s)
dt = 2.0                                     # the time between two readings (s)
```

## סעיף אחר סעיף

**א.** בטבלה: המהירויות הממוצעות הן 2, 5, 7 ו-8, והמרחקים 4, 10, 14 ו-16. חמש מדידות תוחמות ארבעה מרווחים.

```python
d_step = (v[:-1] + v[1:]) / 2 * dt           # (A)
print(d_step)                                # [ 4. 10. 14. 16.]
```

**ב.** <span dir="ltr">`np.cumsum`</span> נותן את המרחק בסוף כל מרווח, ו-<span dir="ltr">`np.concatenate`</span> מוסיף בהתחלה את ה-0 של הזינוק. עכשיו יש ערך לכל מדידה, והמרחק אחרי 4 שניות הוא <span dir="ltr">`d[2]`</span>, כלומר 14. הערך האחרון שווה ל-`trapezoid`, כי זה אותו סכום של טרפזים.

```python
d = np.concatenate([[0.0], np.cumsum(d_step)])    # (A)
print(d)                                          # [ 0.  4. 14. 28. 44.]
print(d[-1], integrate.trapezoid(v, t))           # 44.0 44.0
print(d[2])                                       # 14.0
```

**ג.** המסכה מסמנת את המדידות מהיעד והלאה, ו-<span dir="ltr">`[0]`</span> בוחר את הראשונה. אחרי 4 שניות עומר עבר 14 מטר, ואחרי 6 שניות 28, ולכן התשובה היא 6.

```python
def time_to(t, d, d_goal):
    reached = d >= d_goal                         # (A)
    if not np.any(reached):
        return None
    return t[reached][0]                          # (B)

print(time_to(t, d, 10))                          # 4.0
print(time_to(t, d, 50))                          # None
print(time_to(t, d, 20))                          # 6.0
```

**למי שסיים.** החיישן מודד רק כל 2 שניות. עומר עבר 20 מטר בין 4 ל-6 שניות, והפונקציה מחזירה את המדידה הראשונה שאחרי זה. עם מדידות צפופות יותר, הערך יהיה קרוב יותר לרגע האמיתי.

## תשובות שגויות נפוצות

**בהגשה באמצע:**

- **28:** בלי ה-0 בהתחלה: <span dir="ltr">`np.cumsum(d_step)[2]`</span> הוא המרחק אחרי 6 שניות.
- **20:** <span dir="ltr">`np.cumsum(v * dt)`</span>: פרוסה לכל מדידה, בלי ממוצע.
- **8:** <span dir="ltr">`v[:-1] * dt`</span>: רק המהירות בתחילת כל מרווח, ולא הממוצע.

**בהגשה בסוף:**

- **3:** האינדקס של המדידה, ולא הזמן.
- **4:** המרחק חושב עם <span dir="ltr">`np.cumsum(v * dt)`</span>, ולכן הוא גדול מדי.

<p><a href="../board.html?round=sensor">→ חזרה ללוח התשובות</a></p>
