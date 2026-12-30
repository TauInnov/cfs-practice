---
orphan: true
---

# פתרון: 3. עוצמת האור והמרחק

<p><a href="../board.html?round=lamp">→ חזרה ללוח התשובות</a></p>

**התשובה:** <span dir="ltr">`2010`</span> לוקס, יותר מכפול מהערך הגדול ביותר שהחיישן מציג.

## הנתונים

```python
import numpy as np
import pandas as pd

log = pd.DataFrame({
    "lamp_on":  [False, True, True, True, True, True, False],
    "distance": [1.0, 1.0, 0.5, 0.25, 0.2, 0.1, 1.0],
    "light":    [9, 32, 89, 327, 512, 1000, 11],
})


def linear_fit(x, y):
    """Least-squares line y = a0 + a1*x. Returns a0, a1."""
    x_dev = x - x.mean()
    y_dev = y - y.mean()
    a1 = (x_dev * y_dev).sum() / (x_dev**2).sum()
    a0 = y.mean() - a1 * x.mean()
    return a0, a1
```

## סעיף אחר סעיף

**א.** הערכים בעמודה <span dir="ltr">`lamp_on`</span> הם <span dir="ltr">`True`</span> ו-<span dir="ltr">`False`</span>, ולכן יש שתי קבוצות. הקבוצות ממוינות, ו-<span dir="ltr">`False`</span> בא לפני <span dir="ltr">`True`</span>: שתי מדידות עם מנורה כבויה, ואחריהן חמש עם מנורה דולקת.

```python
print(log.groupby("lamp_on")["light"].count())
# lamp_on
# False    2
# True     5
# Name: light, dtype: int64
```

**ב.** השגיאה בשורה 6. בטבלה המדידה הרוויה, במרחק 0.1, היא האחרונה מבין המדידות עם מנורה דולקת. אחרי <span dir="ltr">`groupby`</span> המרחקים ממוינים מהקטן לגדול, והיא הראשונה. לכן <span dir="ltr">`[:4]`</span> כולל אותה, ומשמיט את המרחק 1.0. התיקון: <span dir="ltr">`[1:]`</span>.

```python
on = log[log["lamp_on"]]
means = on.groupby("distance")["light"].mean()
d = means.index.to_numpy()           # [0.1  0.2  0.25 0.5  1.  ]
I = means.to_numpy()                 # [1000.  512.  327.   89.   32.]
w = 1 / d**2                         # 100, 25, 16, 4, 1
a0, a1 = linear_fit(w[1:], I[1:])    # line 6, fixed
print(round(a0, 1), round(a1, 1))    # 10.0 20.0
```

גם מסכה מתאימה, והיא אינה תלויה בסדר. המסכה מופעלת על שני המערכים:

```python
far = d >= 0.2
a0, a1 = linear_fit(w[far], I[far])
print(round(a0, 1), round(a1, 1))    # 10.0 20.0
```

החיתוך הוא אור הרקע. הממוצע של שתי המדידות עם מנורה כבויה, 9 ו-11, הוא גם 10.

**ג.** רק במדידה הראשונה המרחק מהקו גדול מ-3 שגיאות. המסכה מופעלת על <span dir="ltr">`d`</span>, ולכן מודפס המרחק שלה ולא העוצמה. בחירה במסכה נותנת מערך, גם כשיש בו איבר אחד, ולכן מודפסים סוגריים מרובעים.

```python
a0, a1 = 10.0, 20.0
dI = np.array([10, 2, 3, 1, 2])
I_fit = a0 + a1 * w
pull = (I - I_fit) / dI
print(np.round(pull))                # [-101.    1.   -1.   -1.    1.]
print(d[np.abs(pull) > 3])           # [0.1]
```

**ד.** מבודדים קודם את <span dir="ltr">&#8288;$w$</span> מתוך <span dir="ltr">&#8288;$I = a_0 + a_1 w$</span>, ואחר כך את המרחק מתוך <span dir="ltr">&#8288;$w = 1/d^2$</span>. לדוגמה, עבור 90 לוקס <span dir="ltr">&#8288;$w = (90 - 10)/20 = 4$</span>, ולכן <span dir="ltr">&#8288;$d = 1/2$</span>.

```python
def distance_for(light, a0, a1):
    """Distance (m) where the sensor reads light, or -1."""
    if light <= a0:
        return -1
    w = (light - a0) / a1
    return 1 / np.sqrt(w)


print(round(distance_for(90, 10.0, 20.0), 2))      # 0.5
print(distance_for(5, 10.0, 20.0))                 # -1
```

**הגשה.** במרחק 0.1 מטר <span dir="ltr">&#8288;$w = 100$</span>, ולכן העוצמה לפי הקו היא <span dir="ltr">&#8288;$10 + 20 \cdot 100 = 2010$</span>.

```python
light_01 = a0 + a1 / 0.1**2
print(round(light_01))                   # 2010
```

## תשובות שגויות נפוצות

- **1045:** הקו הותאם לכל חמש המדידות, כולל המדידה הרוויה.
- **2000:** אור המנורה בלבד, בלי אור הרקע.
- **1000:** הערך שהחיישן הציג, כלומר הערך הרווי.
- **12:** הצבה של המרחק 0.1 במקום <span dir="ltr">&#8288;$w = 100$</span>.

<p><a href="../board.html?round=lamp">→ חזרה ללוח התשובות</a></p>
