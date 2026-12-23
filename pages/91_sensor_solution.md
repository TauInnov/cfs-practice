---
orphan: true
---

# פתרון: 2. מד מהירות

<p><a href="../board.html?round=sensor">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`8.5`</span> שניות. בהגשה באמצע: <span dir="ltr">`41.62`</span> מטר.

## הנתונים

```python
import numpy as np
from scipy import integrate

t = np.arange(27) * 0.5          # the time of every reading, from the start (s)
# Omer's speed at every reading (m/s)
v = np.array([0.0, 2.79, 4.68, 5.97, 6.92, 7.51, 8.01, 8.38, 8.47,
              8.59, 8.74, 8.78, 8.80, 8.75, 8.80, 8.84, 8.71, 8.75,
              8.64, 8.66, 8.61, 8.69, 8.60, 8.67, 8.65, 8.60, 8.44])
```

## סעיף אחר סעיף

**א.** שורה (2), עם 26 ערכים: 27 מדידות תוחמות 26 מרווחים, והמרחק בכל מרווח הוא המהירות הממוצעת בו כפול 0.5 שניות. שורה (1) נותנת 27 ערכים, פרוסה לכל מדידה, ולכן מאריכה את הריצה בחצי שנייה. שורה (3) היא השינוי במהירות, ולא מרחק. שורה (4) צוברת את המדידות, ולא נותנת ערך לכל מרווח.

```python
d_step = (v[:-1] + v[1:]) / 2 * 0.5     # line (2): the mean speed of every interval, times 0.5 s
print(len(d_step))                       # 26
```

**ב.** <span dir="ltr">`np.cumsum(d_step)`</span> נותן את המרחק בסוף כל מרווח: 26 ערכים. <span dir="ltr">`np.concatenate`</span> מוסיף בהתחלה את 0, המרחק ברגע הזינוק, ולכן `d[12]` הוא המרחק ב-`t[12]`, אחרי 6 שניות. הצבירה עד הרגע האחרון שווה ל-`trapezoid`, כי זה אותו סכום של טרפזים, כמו בתבנית 6.

```python
d = np.concatenate([[0.0], np.cumsum(d_step)])    # the distance at every reading (m)
print(len(d) == len(t))                           # True
print(d[-1], integrate.trapezoid(v, t))           # 102.41500000000002 102.415
print(f"{d[12]:.2f}")                             # 41.62
```

**ג.** המסכה <span dir="ltr">`d >= d_goal`</span> מסמנת את כל המדידות מהרגע שבו המרחק הגיע ליעד, ו-<span dir="ltr">`[0]`</span> בוחר את הראשונה, כמו בתבנית 4. כשהיעד לא הושג, המסכה כולה `False`, ולכן בודקים קודם עם <span dir="ltr">`np.any`</span>. עומר עבר 60 מטר בין המדידה של 8.0 שניות (<span dir="ltr">`d[16]`</span>, כ-59.2 מטר) למדידה של 8.5 שניות. החיישן מודד רק כל חצי שנייה, ולכן הוא נותן את רגע המדידה הראשון אחרי שעומר עבר את הסימון, ולא את הרגע עצמו. 8.06 שניות של המצלמה נמצאות באותה חצי שנייה.

```python
def time_to(t, d, d_goal):
    reached = d >= d_goal          # True at every reading from the goal on
    if not np.any(reached):
        return None
    return t[reached][0]

print(time_to(t_ex, d_ex, 5.0))    # 2.0
print(time_to(t_ex, d_ex, 4.0))    # 2.0
print(time_to(t_ex, d_ex, 10.0))   # None
print(time_to(t, d, 60))           # 8.5
```

## תשובות שגויות נפוצות

**בהגשה באמצע:**

- **46.01:** בלי <span dir="ltr">`np.concatenate`</span>: <span dir="ltr">`np.cumsum(d_step)[12]`</span> הוא המרחק בסוף המרווח ה-13, אחרי 6.5 שניות.
- **43.82:** <span dir="ltr">`np.cumsum(v * 0.5)`</span>: פרוסה לכל מדידה, בלי ממוצע ובלי 0 בהתחלה.
- **39.42:** <span dir="ltr">`v[:-1] * 0.5`</span>: רק המהירות בתחילת כל מרווח, ולא הממוצע.

**בהגשה בסוף:**

- **17:** האינדקס של רגע המדידה, ולא הזמן.
- **8.0:** המרחק חושב עם <span dir="ltr">`np.cumsum(v * 0.5)`</span>, ולכן הוא גדול מדי בכל רגע.

אם `d` חושב בלי <span dir="ltr">`np.concatenate`</span>, יש בו 26 ערכים, ו-<span dir="ltr">`t[d >= 60]`</span> נעצר עם <span dir="ltr">`IndexError: boolean index did not match indexed array along axis 0; size of axis is 27 but size of corresponding boolean axis is 26`</span>.

<p><a href="../board.html?round=sensor">→ חזרה ללוח התשובות</a></p>
